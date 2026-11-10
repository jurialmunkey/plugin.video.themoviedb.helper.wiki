## Your Next Movies

`sync_nextmovies` recommends the next movie in each collection the user has
started. It uses the History provider selected in TMDbHelper's sync settings.
The list is available in the Movies menu under the same group as Your Next
Episodes and In-Progress.

```text
plugin://plugin.video.themoviedb.helper?info=sync_nextmovies&tmdb_type=movie
```

Collections are ordered by their most recent synced watch activity. Each
collection contributes at most one movie, and duplicate movie recommendations
are combined. `page` starts at 1 and uses the normal sync-list page size.

Movie [Currently Watching](Lists-Sync-Currently-Watching) combines these
recommendations with in-progress movies. Its `tmdb_type=both` version keeps the
existing TV and paused-movie behavior without collection recommendations.

### Viewing order and resets

Movies are ordered by TMDb release date, with movie ID breaking equal-date ties.
Only movies released by today's local date are eligible. Undated movies remain
in the index for refresh but cannot establish a viewing position.

Progress continues after the furthest movie watched, skipping earlier gaps. For
example, watching only The Empire Strikes Back still recommends Return of the
Jedi rather than A New Hope.

An earlier movie establishes an inferred reset when its latest watched date is
strictly later than the latest watched dates of every later released movie,
and all of those later movies have been watched. The next recommendation then
continues after the furthest movie watched in that inferred run.

Comparisons use local calendar days. Watching earlier movies later on the same
day does not establish a reset. Reset inference uses the current synced latest
watch timestamps; it does not reconstruct a full chronological watch log or
change the provider's watched status. Changes to watch history or collection
membership can therefore change the inferred reset.

### Dropping a collection

Choose **Drop collection** from a recommended movie's context menu to hide its
collection and refresh the list. TMDbHelper saves the drop timestamp locally for
the current Kodi profile. It survives restarts and bundled collection updates.

When the list next reads synced history, a watch of any indexed movie in that
collection strictly after the drop timestamp removes its drop status. The
collection can then recommend its next movie again. This also clears the status
if the watch completes the collection. Drop comparisons use full UTC timestamps,
so a later watch on the same day can restore a collection; an equal or earlier
timestamp cannot. This differs from the calendar-day comparison used for inferred
resets. Dropping does not change watched status at the history provider.

### Collection data and background updates

Movie membership is obtained from a shared SQLite baseline bundled with the
addon. The intended baseline release schedule is monthly. Clients merge each
new bundled baseline while retaining more recent locally fetched collection
details and their daily request counters.

After the list is first used, background maintenance checks TMDb's collection-ID
export daily and adds new IDs to a persistent local queue. Newly discovered
collections take priority, followed by the longest overdue existing collections.
Each successful collection-detail response supplies all its movie relationships.
Opening the list reads membership locally; normal item-detail enrichment still
supplies titles, artwork and playback metadata for the displayed movies.

The default limit is 25 collection-detail attempts per local calendar day,
including failed attempts and retries. Each ten-minute maintenance poll makes
at most five detail attempts, paced at one per second. Progress, retry dates and
daily usage survive addon and Kodi restarts. Unused budget does not accumulate.
Daily export downloads are separate from the detail-request budget.

Settings under Lists > Next movies control background updates and the daily
request limit (Advanced level). Refresh intervals are one month for a latest release under
four years old, three months for four to under eight years, six months for eight
to under sixteen years, and twelve months thereafter. Collections with upcoming
or undated movies, or no members, use the monthly interval. Unavailable IDs are
retained with retry dates. Failed requests preserve previously fetched details.

### List item properties

| Property | Meaning |
| :--- | :--- |
| `collection_id` | TMDb collection ID used for this recommendation. |
| `collection_position` | One-based position of the recommended movie among released, dated members. |
| `collection_total` | Number of released, dated members used for progress. |
| `collection_reset_at` | Watch timestamp that established the inferred reset, converted to local ISO date/time with a UTC offset; absent when no reset is inferred. |
| `collection_reset_date` | Reset's local date using `Skin.String(TMDbHelper.Date.Format)`, with `%d %b %Y` as fallback. |
| `collection_reset_date_long` | Reset's local date using Kodi's regional long-date format. |
