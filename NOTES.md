# Spotify monthly playlists: spec

A Python CLI that sorts every song in the Spotify playlist **General** into twelve playlists, **January** to **December**, by the month the song was originally released. A song is removed from General only after it has been confirmed in its month playlist.

Status: **spec, waiting for approval.** No code yet.

## Requirements

### Setup
- [ ] Development Mode app on developer.spotify.com; redirect URI `http://127.0.0.1:8888/callback` (Spotify rejects `localhost`)
- [ ] Authorization Code with PKCE; scopes `playlist-read-private playlist-read-collaborative playlist-modify-private playlist-modify-public`
- [ ] Client ID and tokens in `.env` (gitignored); secrets never printed or logged
- [ ] Direct HTTP calls with `requests` against the 2026 endpoints (no spotipy)

### Reading and dating
- [ ] Read every item in General, following pagination (`limit` max 50)
- [ ] Skip local files, podcast episodes and unavailable items (null `item`); list them in the report
- [ ] Spotify date from `album.release_date` + `album.release_date_precision`
- [ ] ISRC (`external_ids.isrc`) → MusicBrainz `GET /ws/2/isrc/{isrc}?inc=releases&fmt=json`; earliest release date that includes a month
- [ ] MusicBrainz: descriptive User-Agent, ≤ 1 request/second, results cached in a local JSON file
- [ ] Date choice: MusicBrainz if it has a month and is earlier than Spotify's; else Spotify if it has a month; else **unknown**
- [ ] Unknown-month songs stay in General and are listed in the report

### Dry run (default)
- [ ] Changes nothing on Spotify
- [ ] Writes `report.csv`: track, artist, Spotify album date, MusicBrainz date, chosen date, month, date source, notes
- [ ] Prints songs per month, plus skipped and unknown counts

### Apply (`--apply`)
- [ ] Before any change, back up General's full item list, in order, to `backup_general_<timestamp>.json`
- [ ] Find month playlists I own by exact name; create missing ones as private
- [ ] Never add a song a month playlist already has
- [ ] Add in batches of ≤ 100
- [ ] Verify by re-reading each month playlist
- [ ] Remove only verified songs from General, in batches of ≤ 100, passing `snapshot_id`
- [ ] Safe to rerun after an interruption: picks up where it stopped, no duplicates
- [ ] `--restore <backup.json>` puts General back from a backup

### Errors
- [ ] 429: wait for `Retry-After`, then retry
- [ ] 403 on a write: stop, explain the likely causes (Development Mode limits, missing scope, owner without Premium); no retry loop

## Spotify Web API facts (checked against developer.spotify.com, 7 Dec 2026)

The February 2026 Development Mode migration removed the old `/tracks` and `/users/{id}/...` playlist endpoints. What this tool will call:

| Purpose | Call | Notes |
|---|---|---|
| Current user id | `GET /v1/me` | `id` to match playlist owners |
| My playlists | `GET /v1/me/playlists?limit=50` | paged; `owner.id`, `name`, `snapshot_id` |
| Read playlist | `GET /v1/playlists/{id}/items?limit=50&additional_types=track,episode` | each entry has `item` (the old `track` key is deprecated; read `item`, fall back to `track`), `is_local` |
| Add | `POST /v1/playlists/{id}/items` body `{"uris": [...]}` | ≤ 100 URIs; returns `snapshot_id` |
| Remove | `DELETE /v1/playlists/{id}/items` body `{"items": [{"uri": ...}], "snapshot_id": ...}` | ≤ 100; body key renamed from `tracks` to `items` |
| Create | `POST /v1/me/playlists` body `{"name", "public": false, "description"}` | |
| Token | `POST https://accounts.spotify.com/api/token` | PKCE: `client_id` + `code_verifier`, no secret; store a rotated `refresh_token` if one is returned |

- `external_ids` was removed for Development Mode apps in February 2026 and restored in March 2026. If a track has no ISRC, it is dated from Spotify alone and the note says so.
- Development Mode: the app owner must have Premium; at most 5 allowlisted users. Other users get 403.
- Refresh tokens last 6 months from authorisation. `invalid_grant` means log in again.

## Assumptions
- I own General and the month playlists. Playlists that share a name but belong to someone else are ignored.
- A song is identified by its track URI. Duplicates of a URI inside General count as one song. Spotify's remove call deletes every occurrence of the URI, which is right here because they all go to the same month.
- Reads don't pass `market`, so Spotify doesn't relink tracks to a different URI. Otherwise the URI we add might not match the URI we verify.
- MusicBrainz dates come as `YYYY`, `YYYY-MM` or `YYYY-MM-DD`. Only `YYYY-MM` or longer counts as having a month.
- Episodes and local files are left in General, untouched.

## Proposed design

Python 3.14, standard library first, run with `uv`.

```
spotify_monthly/
  cli.py          argparse entry point: dry run (default), --apply, --restore, --playlist, --month-prefix, login
  auth.py         PKCE login: local callback server on 127.0.0.1:8888, token exchange and refresh
  envfile.py      tiny .env reader/writer (keeps comments; writes tokens back)
  spotify.py      SpotifyClient: requests session, paging, 429/401/403 handling, the six calls above
  musicbrainz.py  ISRC lookup, 1 req/s throttle, JSON cache
  dating.py       pure: parse dates, choose date and month, with a reason
  planner.py      pure: playlist items → classified rows (to-month / skipped / unknown)
  apply.py        ensure playlists → add missing → verify → remove verified
  backup.py       write and restore backups
  report.py       report.csv + summary
tests/            pytest, one file per module
```

- **No local progress file.** Each run works out its state from Spotify: what's still in General, and what's already in each month playlist. If a run stops after adding but before removing, the next run sees the songs already in their month playlists. It skips the add, verifies, then removes them. A rerun can't duplicate songs, and there's no state file to go stale.
- **Apply order per run:** back up → ensure the 12 playlists exist → read each month playlist → add the URIs it doesn't have, in batches of 100 → re-read and verify → remove the verified URIs from General, in batches of 100, chaining the `snapshot_id` from each response → print what failed verification (those stay in General).
- **HTTP errors:**
  - 429: sleep for `Retry-After`, through an injected `sleep`, so tests don't actually wait.
  - 401: refresh the token once, then retry.
  - 403 on a write: raise `WriteForbidden` with the explanation; the CLI prints it and exits non-zero.
  - Other 4xx/5xx: raise straight away.
  - Every request has a timeout.
- **MusicBrainz:**
  - User-Agent `SpotifyMonthlyPlaylists/0.1 ( https://github.com/OkkioXavier/SpotifyMonthlyPlaylists )`. The public repo URL is the contact.
  - At least 1 second between calls, using an injected clock.
  - Cache file `musicbrainz_cache.json` maps ISRC → earliest dated release, or "not found" for a 404.
  - A 503 is retried with backoff.
  - First run: about 1 second per uncached track, so a 1,000-song General takes ~17 minutes. Reruns use the cache.
- **Date choice** is a pure function returning `(date, month, source, note)`. Unit tests cover every branch in the table below.
- **`--restore backup.json`** re-adds any backed-up track URIs that are missing from General, in backup order. It doesn't touch the month playlists. It asks for confirmation, and `--yes` skips the prompt.
- **`--month-prefix "TEST "`** for the test run: it uses `TEST January` … `TEST December`, so a test doesn't touch the real month playlists.
- **Secrets:**
  - `.env` holds `SPOTIFY_CLIENT_ID`, `SPOTIFY_REFRESH_TOKEN` and `SPOTIFY_ACCESS_TOKEN`. `.env.example` is committed without values.
  - Tokens are never printed. HTTP errors are reported with method, path and status only, never headers.
- **Tests:**
  - pytest with a hand-written fake HTTP session: no network, no mocking library.
  - Coverage includes error paths: 429, 401 refresh, 403 write, MusicBrainz 404/503, interrupted apply.
- **CI:** GitHub Actions runs `uv run ruff check`, `uv run ruff format --check` and `uv run pytest --cov`.

### Date choice table
| Spotify | MusicBrainz | Result |
|---|---|---|
| 2011-03-14 (day) | 1975-11-21 | MusicBrainz, November |
| 1975-11-21 | 1975-11 | Spotify, November (MB not earlier at month precision) |
| 1999 (year only) | 1975-11 | MusicBrainz, November |
| 1999 (year only) | none / year only | unknown |
| 1975-06 | none (no ISRC / not found) | Spotify, June |

## Packages to approve
- Runtime: `requests`
- Dev: `pytest`, `pytest-cov`, `ruff`
- `python-dotenv` is **not** needed: the `.env` reader/writer is ~30 lines, and we have to write tokens back anyway.

## Open questions (proposed answers)
1. **How to compare dates of different precision.** Compare at the coarser of the two precisions. MusicBrainz wins only if it's strictly earlier there. If Spotify has only a year, MusicBrainz is used when its year is the same or earlier, because Spotify then has no month at all. *Proposed: as above.*
2. **What the test run uses for month playlists.** *Proposed: `--month-prefix "TEST "`, so the test creates `TEST January` and so on, which you can delete afterwards.*
3. **What restore does.** *Proposed: re-add missing URIs to General, in backup order. It doesn't remove anything from the month playlists or reorder existing items.*
4. **Two playlists I own with the same month name.** *Proposed: stop before making changes and list them.*
5. **When the backup is written.** *Proposed: on every run, dry runs included. It's cheap and gitignored.*

## Decisions
- Python, not the default C#: the brief asks for a Python tool with `requests`.
- Raw `requests` over spotipy: the brief asks for direct calls, and older libraries target the removed `/tracks` endpoints.
- State comes from Spotify, not a local progress file: reruns are idempotent by construction.

## Trade-offs / With more time
- MusicBrainz ISRC data is incomplete or wrong for some tracks. A fallback search by artist and title is out of scope.
- No reordering of month playlists by date; songs are appended.
