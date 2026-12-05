# plex-dcr: daily deletion-candidate rating

Scores every movie and show 0-100 (DCR, higher means a better candidate to delete) and keeps
Plex Janitor (Maintainerr) **Leaving soon** collections, one per Plex library (`LEAVING_SOON_COLLECTIONS`),
filled with every title scoring `MIN_DCR` (64) or more. `TARGET_TB` can cap the list size; 0 (the default) means no cap. A size target would refill the list after every approved deletion, so the default is a fixed score bar. Users see those collections in Plex.
A title drops out on the next run once someone plays it or adds it to a watchlist.

**It never deletes anything itself.** Scoring runs daily (Nate, 2026-12-05; it was Mondays only, which left the queue empty for days), so new titles enter Leaving soon every day. `state.json` keeps each title's first-seen date while it stays listed, so each still gets its full grace period. The Pushbullet summary goes out on Mondays only (`PUSH_DAILY=1` for every run); failures always push.
With `AUTO_APPROVE=1` (Nate, 2026-11-16: "I don't think I need to approve each and every deletion")
every title that has sat in Leaving soon for `GRACE_DAYS` (5; Nate, 2026-11-29: no more than 5 days) is added to the Plex collection
**Approved for Deletion** in its library. A daily `--approve-only` pass (09:45 UTC, just before the 10:00 UTC delete)
does this from the last scoring run's `report.json`, so a title that entered at 14:00 UTC on day 0 is approved and deleted on the morning of day 5. It only adds titles there and never removes any, so titles
Nate adds by hand stay put. The n8n workflow "Plex | Delete Approved Media" then deletes up to 25 titles
(and at most 3 TB) per daily run, taking only titles that are in both collections. A title someone watches
drops out of Leaving soon and so can't be deleted. See n8io/nzb `docs/media-delete.md`.
With `AUTO_APPROVE=0`, ready titles are only listed in the push and Nate approves them by hand.

Install / update: `./addons/plex-dcr.sh` (scoring daily 14:00 UTC = 9 AM ET, after the delete; approve pass daily 09:45 UTC, via `/etc/cron.d/plex-dcr`).
Config: `/etc/plex-dcr.env` (see `plex-dcr.env.example`). It starts with `DRY_RUN=1`.
Log: `/var/log/plex-dcr.log`. Output: `/var/lib/plex-dcr/report.json` (every scored title).

## Score (100 points)

| Part | Points | How |
| --- | --- | --- |
| Audience | 35 | Distinct Plex accounts that ever played it: 0 = 35, 1 = 28, 2 = 18, 3 = 10, 4-5 = 5, 6+ = 0 |
| Time since last play | 20 | 0 if played in the last 90 days, rising to 20 at 3 years. Never played: counted from the add date |
| Unpopularity | 25 | IMDb votes (15) and rating (10) as a percentile within the library, movies and shows separately |
| Depth | 10 | Movies by total plays (0 = 10, 1 = 7, 2 = 4, 3-4 = 2, 5+ = 0). Shows by share of episodes ever played (0% = 10, 0 at 50%) |
| Size | 10 | Percentile of size among all titles |

Never listed (Nate, 2026-11-18): titles on anyone's watchlist (`EXCLUDE_WATCHLISTED=1`), and
**still-airing shows someone played in the last `AIRING_WATCHED_DAYS` (730 = 2 years)**. "Still airing"
means Sonarr's series status (`SONARR_URL`/`SONARR_API_KEY`, matched by TVDB id) is anything but `ended`.
A show Sonarr doesn't know counts as airing, and so does every watched show if Sonarr can't be reached,
so a Sonarr outage can only keep things, never delete them. The Monday push says how many shows this kept.
Before this guard, 16 watched still-airing shows were deleted in the Nov 15-18 batches.

Not scored: `EXCLUDE_SECTIONS` (Workouts by default), anything added in the last 90 days, items with no files (0 bytes) and orphaned items outside any library.

## Data

- Plex DB: a `Plex SQLite .backup` copy under `/var/lib/plex-dcr`, read and then deleted.
  `metadata_item_views` holds every play by every account (back to Jan 2022 on this server).
- IMDb: `datasets.imdbws.com/title.ratings.tsv.gz`, cached for 6 days.
- Show status: Sonarr `GET /api/v3/series` (`status`: continuing, ended, upcoming, deleted).
- Watchlists: Seerr `GET /api/v1/user/{id}/watchlist` for every Seerr user (admin API key).
  Users whose Plex sign-in in Seerr went stale come back empty.

## Plex Janitor

Maintainerr's API has no auth of its own; the basic auth on plex-janitor.n8io.com is the only
gate. The collections must be manual-only rule groups with **Do nothing** (`arrAction` 4)
and names that do **not** start with "Movies" or "TV Shows", so the n8n
"Plex | Delete Unwatched Media" workflow (paused 2026-11-15) can never pick them up.
Titles are added with `POST /api/collections/add` (`manual: true`) and removed with
`POST /api/collections/remove`.

Created 2026-11-15: rule groups / collections 6 "Leaving Soon: Movies" (library 2),
7 "Leaving Soon: TV Shows" (1), 8 "Leaving Soon: Kid Shows" (4), 9 "Leaving Soon: Prerelease" (7),
all `useRules: false`, `arrAction` 4, no delete timer. The old "Haven't Watched In Forever" groups
4 and 5 were deactivated. Gotcha: `PUT /api/rules` resets `collection.arrAction` to 0 (Delete)
unless you send it back in the body, so always send the full collection block.
