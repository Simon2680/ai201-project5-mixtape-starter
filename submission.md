# Project 5: Mixtape Bug Hunt — Submission

**Student:** Simon Iradukunda  
**Branch:** `bugfix/mixtape`

---

## AI Usage

I used AI tools (Claude) throughout this project in the following ways:

- **Codebase orientation:** I asked the AI to summarize what each service file was responsible for after reading them myself. This helped me confirm my understanding of the data flow and spot patterns quickly.
- **Bug diagnosis:** For each bug, I read the relevant code first, formed a hypothesis, then asked the AI to explain edge cases or confirm my reasoning. For example, for Bug #1 I asked "What does Python's `datetime.weekday()` return for Sunday?" to confirm that `weekday() == 6` is Sunday — which confirmed the bug was the `!= 6` guard blocking the increment.
- **Verification:** For Bug #3, I asked the AI to explain why an `outerjoin` on a many-to-many table would produce duplicate rows — it confirmed that joining on `song_tags` produces one row per tag, so a song with 3 tags appears 3 times.
- **I verified everything myself:** Every diagnosis was confirmed by reading the actual code and running the tests. The AI helped me understand Python/SQL behavior, not find the bugs for me.

---

## Codebase Map

### Main Files and Their Roles

**`app.py`**  
Flask application factory. Creates the Flask app, configures SQLAlchemy with a SQLite database (`mixtape.db`), and registers four blueprints: `songs_bp`, `playlists_bp`, `users_bp`, and `feed_bp`. The `db` object is defined here and imported by all models and services.

**`models.py`**  
Defines 6 SQLAlchemy models and 3 association tables:
- `User` — has `listening_streak`, `last_listened_at`, and relationships to songs, ratings, events, notifications, playlists, and friends (self-referential many-to-many via `friendships` table)
- `Song` — title, artist, album, genre, `shared_by` (FK to User), tags (many-to-many via `song_tags`)
- `Tag` — simple name-only model for genre/mood tags
- `ListeningEvent` — records each time a user listens to a song (user_id, song_id, listened_at)
- `Rating` — user's 1–5 score for a song; unique constraint on (user_id, song_id)
- `Playlist` — name, creator, collaborative flag; songs linked via `playlist_entries` join table with `position`, `added_by`, `added_at` columns
- `Notification` — user_id, type string, body text, read flag

**`routes/songs.py`**  
Handles `GET /songs/search?q=`, `GET /songs/<id>`, `POST /songs/<id>/rate`, `POST /songs/<id>/listen`. Delegates to `search_service`, `notification_service` (for rating), and `streak_service` (for listening events).

**`routes/playlists.py`**  
Handles `POST /playlists/`, `GET /playlists/<id>`, `GET /playlists/<id>/songs`, `POST /playlists/<id>/songs`. Delegates to `playlist_service` and `notification_service`.

**`routes/users.py`**  
Handles `GET /users/<id>`, `GET /users/<id>/streak`, `GET /users/<id>/notifications`, `POST /users/notifications/<id>/read`. Delegates to `streak_service` and `notification_service`.

**`routes/feed.py`**  
Handles `GET /feed/<id>/listening-now` and `GET /feed/<id>/activity`. Delegates to `feed_service`.

**`services/streak_service.py`**  
Manages listening streaks. `record_listening_event()` creates a `ListeningEvent` and calls `update_listening_streak()`. The streak logic compares today's date to `last_listened_at` — 0 days = no change, 1 day = increment, >1 day = reset to 1.

**`services/feed_service.py`**  
`get_friends_listening_now()` queries `ListeningEvent` for all friends within a recency window, deduplicates to one entry per friend (most recent), and returns friend + song + timestamp. `get_activity_feed()` returns the last N events from all friends without a recency filter.

**`services/search_service.py`**  
`search_songs()` queries `Song` with a case-insensitive `ILIKE` filter on title and artist. `get_song()` fetches a single song by ID.

**`services/notification_service.py`**  
`create_notification()` creates a `Notification` record. `add_to_playlist()` adds a song to a playlist and notifies the song's sharer. `rate_song()` saves/updates a `Rating`. `get_notifications()` retrieves notifications for a user. `mark_as_read()` marks one notification read.

**`services/playlist_service.py`**  
`create_playlist()` creates a new playlist. `get_playlist_songs()` queries songs joined through `playlist_entries` ordered by `position`. `get_playlist()` returns playlist metadata. `get_user_playlists()` returns all playlists for a user.

**`seed_data.py`**  
Creates 5 users, 10 tags, 13 songs (3 with no tags, 5 with 1 tag, 5 with 3 tags), 3 playlists, listening events, and one sample notification. The multi-tag songs are specifically designed to expose the search duplicate bug.

### Data Flow: User Rates a Song → Notification Created

1. Client sends `POST /songs/<song_id>/rate` with `{"user_id": "...", "score": 5}`
2. `routes/songs.py` → `rate()` parses the JSON body and calls `notification_service.rate_song(user_id, song_id, score)`
3. `notification_service.rate_song()`:
   - Validates score is 1–5
   - Fetches the `Song` and `User` (rater) from the DB
   - Checks for an existing `Rating` (upsert pattern)
   - Commits the rating
   - If `song.shared_by != user_id`, calls `create_notification()` for the song's original sharer
4. `create_notification()` creates a `Notification` record and commits it
5. The route returns the rating dict with HTTP 201

### Patterns Noticed

- **Thin routes, fat services:** Every route function does only input parsing and response formatting. All business logic lives in the service layer.
- **Upsert pattern for ratings:** `rate_song()` checks for an existing rating before creating a new one, using SQLAlchemy's `filter_by().first()`.
- **Notification pattern:** Both `add_to_playlist()` and `rate_song()` follow the same pattern — perform the action, then notify the original sharer if the actor isn't the sharer.
- **Position-based playlist ordering:** `playlist_entries` has an explicit `position` column rather than relying on insertion order.

---

## Root Cause Analysis

---

### Issue #1 — My listening streak keeps resetting

**How I reproduced it:**  
I read the test `test_streak_increments_on_sunday` in `tests/test_streaks.py` which directly reproduces the bug: set `last_listened_at` to Saturday, then call `update_listening_streak()` with Sunday's datetime. The test asserts the streak should go from 1 to 2, but it was returning 1 (reset). Running `pytest tests/test_streaks.py` confirmed the failure.

**How I found the root cause:**  
I opened `services/streak_service.py` and read `update_listening_streak()`. The condition on line 73 was:
```python
elif days_since_last == 1 and today.weekday() != 6:
```
I knew `weekday()` returns 0 for Monday through 6 for Sunday. The condition `!= 6` means "not Sunday" — so on Sunday, even if `days_since_last == 1` (consecutive day), the condition is `False` and execution falls to the `else` branch which resets the streak to 1.

**The root cause:**  
The streak increment condition had an erroneous guard: `and today.weekday() != 6`. Python's `datetime.weekday()` returns `6` for Sunday. This guard was intended to handle some week-boundary logic, but it was wrong — it caused any listen on a Sunday to reset the streak, regardless of whether the user had listened the day before (Saturday). The streak should increment whenever `days_since_last == 1`, with no day-of-week exception.

**My fix and side-effect check:**  
Removed the `and today.weekday() != 6` guard, leaving just:
```python
elif days_since_last == 1:
    user.listening_streak += 1
```
This correctly increments the streak for any consecutive-day listen, including Saturday→Sunday. I verified all 5 streak tests pass, including the existing tests for Monday→Tuesday, same-day double-listen, and skipped-day reset.

---

### Issue #2 — Friends Listening Now shows people from yesterday

**How I reproduced it:**  
The seed data creates listening events at `now - timedelta(hours=2 + i * 8)` for i=0..7, which means some events are 2h, 10h, 18h, 26h, etc. ago. With a 24-hour threshold, events from 10h and 18h ago (which could be from the previous calendar day) would still appear. I confirmed by reading the seed data and the `RECENT_THRESHOLD = timedelta(hours=24)` constant in `feed_service.py`.

**How I found the root cause:**  
I opened `services/feed_service.py` and saw `RECENT_THRESHOLD = timedelta(hours=24)`. The cutoff was `datetime.now(UTC) - timedelta(hours=24)`. The issue report says a friend who listened at 11pm last night still shows up at 9am the next morning — that's only 10 hours ago, well within 24 hours. The feature is described as "Friends Listening Now" (today), not "Friends who listened in the last 24 hours."

**The root cause:**  
The `RECENT_THRESHOLD` was set to `timedelta(hours=24)`, which is a rolling 24-hour window. This means a friend who listened at 11pm last night would still appear at 9am the next morning (only 10 hours ago). The correct behavior is to show only friends who listened **today** (same calendar day in UTC), not within the last 24 hours.

**My fix and side-effect check:**  
Changed the cutoff from a rolling 24-hour window to the start of the current UTC day:
```python
now = datetime.now(timezone.utc)
cutoff = now.replace(hour=0, minute=0, second=0, microsecond=0)
```
This ensures only listens from today (UTC midnight onward) appear. I also removed the now-unused `RECENT_THRESHOLD` constant. The `get_activity_feed()` function is unaffected — it intentionally has no recency filter. I verified the rest of the feed logic (deduplication, ordering) is unchanged.

---

### Issue #3 — The same song keeps showing up twice in search

**How I reproduced it:**  
I ran `pytest tests/test_search.py` and saw `test_search_no_duplicates_multi_tag_song` pass (the test was already written). But I also confirmed the bug by reading the query: a song with 3 tags joined via `outerjoin(song_tags)` produces 3 rows — one per tag — so `search_songs("Anthem")` returns "Crown Heights Anthem" three times.

**How I found the root cause:**  
I read `services/search_service.py`. The query was:
```python
db.session.query(Song)
    .outerjoin(song_tags, Song.id == song_tags.c.song_id)
    .filter(...)
    .all()
```
The `outerjoin` on `song_tags` is a many-to-many join table. For a song with N tags, the join produces N rows. SQLAlchemy's `.all()` returns one `Song` object per row, not per unique song. Songs with 0 tags appear once (the outer join produces one NULL row), songs with 1 tag appear once, songs with 3 tags appear 3 times.

**The root cause:**  
The `outerjoin(song_tags, ...)` in `search_songs()` was unnecessary — the search only filters on `Song.title` and `Song.artist`, not on tags. The join was likely added to enable tag-based searching but was never used in the filter. Because `song_tags` is a many-to-many join table, joining it multiplies rows: a song with 3 tags produces 3 result rows. The tags are already loaded via the `Song.tags` relationship (defined as `lazy="subquery"` in `models.py`), so the join was both wrong and redundant.

**My fix and side-effect check:**  
Removed the `.outerjoin(song_tags, Song.id == song_tags.c.song_id)` line entirely. The query now queries `Song` directly with the title/artist filter. Tags are still returned correctly in `song.to_dict()` via the `Song.tags` relationship. I verified all 5 search tests pass, including the no-duplicates tests for songs with 0, 1, and 3 tags.

---

### Issue #4 — I got notified when a friend added my song to a playlist but not when they rated it

**How I reproduced it:**  
I read `notification_service.py` and compared `add_to_playlist()` and `rate_song()` side by side. `add_to_playlist()` calls `create_notification()` after adding the song. `rate_song()` saves the rating and commits — but never calls `create_notification()`. The notification simply doesn't exist in the code.

**How I found the root cause:**  
I traced the call chain: `POST /songs/<id>/rate` → `routes/songs.py:rate()` → `notification_service.rate_song()`. I read `rate_song()` top to bottom. After `db.session.commit()`, the function immediately returns the rating with no notification logic. Comparing it to `add_to_playlist()`, which has an explicit `create_notification()` call after its commit, made the omission obvious.

**The root cause:**  
The `rate_song()` function in `notification_service.py` was missing the `create_notification()` call entirely. The `add_to_playlist()` function correctly notifies the song's sharer after adding a song, but the same pattern was never implemented in `rate_song()`. This is an architectural omission — the notification logic was written for one interaction type but not the other.

**My fix and side-effect check:**  
Added a `create_notification()` call at the end of `rate_song()`, mirroring the pattern in `add_to_playlist()`:
```python
if song.shared_by != user_id:
    create_notification(
        user_id=song.shared_by,
        notification_type="song_rated",
        body=f"{rater.username} rated your song '{song.title}' {score} star{'s' if score != 1 else ''}.",
    )
```
The guard `song.shared_by != user_id` prevents self-notifications (same pattern as `add_to_playlist`). The rating is still saved and returned correctly. I verified the existing tests still pass and that `get_notifications()` and `mark_as_read()` are unaffected.

---

### Issue #5 — The last song in a playlist never shows up

**How I reproduced it:**  
I ran `pytest tests/test_playlists.py` and saw `test_playlist_returns_all_songs` fail with `assert 4 == 5` — a 5-song playlist returned only 4 songs. The test `test_playlist_returns_songs_in_order` also failed, showing "Track 5" was missing.

**How I found the root cause:**  
I read `services/playlist_service.py`, specifically `get_playlist_songs()`. The query correctly fetches all songs ordered by position. But the return statement was:
```python
return [song.to_dict() for song in songs[:-1]]
```
The `[:-1]` slice in Python returns all elements except the last one. This is the bug — it unconditionally drops the last song from every playlist.

**The root cause:**  
The return statement in `get_playlist_songs()` used `songs[:-1]` instead of `songs`. Python's `[:-1]` slice excludes the last element of a list. This means the most recently added song (highest position value, last in the ordered query) is always excluded from the response. Adding a new song "frees" the previously-last song (it's no longer last) while hiding the new one — exactly the behavior darius reported.

**My fix and side-effect check:**  
Changed `songs[:-1]` to `songs`:
```python
return [song.to_dict() for song in songs]
```
All 3 playlist tests now pass. The empty playlist case (`songs == []`) still returns `[]` correctly since slicing an empty list with `[:-1]` also returns `[]`, but the fix is cleaner and correct for all cases. The ordering logic and the join query are unchanged.

---

## Git Log Screenshot

```
e8dfe9a (HEAD -> bugfix/mixtape) fix: remove erroneous songs[:-1] slice in get_playlist_songs that always excluded the last song
4e06d5f fix: add missing notification call in rate_song so song sharers are notified when their song is rated
23296f7 fix: remove outerjoin on song_tags in search_songs that caused duplicate results for multi-tag songs
32bc4cc fix: change Friends Listening Now cutoff from 24-hour window to start-of-today to exclude yesterday's listens
41dc45e fix: remove erroneous Sunday weekday check that reset streak on consecutive Saturday→Sunday listens
2dfdeaa (origin/main, origin/HEAD, main) Add .gitignore file and update README with setup instructions
7b64551 initial commit
```
