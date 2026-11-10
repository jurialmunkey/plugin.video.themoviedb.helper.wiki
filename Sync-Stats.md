## Sync statistics window properties

TMDbHelper publishes aggregate watched and collected counts to Home-window properties. These are current synced item counts, not a history of individual plays or counts for a date range. For dated charts, use [History Stats](Lists-Trakt-History-Stats).

```xml
<label>$INFO[Window(Home).Property(TMDbHelper.SyncStats.movies.watched)]</label>
<label>$INFO[Window(Home).Property(TMDbHelper.SyncStats.episodes.collected)]</label>
```

## Property names and counts

All values are strings containing non-negative integers. A successful empty result publishes `0`; an unavailable property is empty. Test for an empty property separately from a zero count.

| Home-window property | Meaning |
| :--- | :--- |
| `TMDbHelper.SyncStats.movies.watched` | Movie rows with a latest watched timestamp. Each movie counts once regardless of playcount. |
| `TMDbHelper.SyncStats.shows.watched` | Shows with more than zero aired episodes whose synced watched-episode count is at least their aired-episode count. A partially watched show does not count. |
| `TMDbHelper.SyncStats.episodes.watched` | Episode rows with a latest watched timestamp. Each episode counts once. |
| `TMDbHelper.SyncStats.total.watched` | Watched movies plus watched episodes. Show and season rows are excluded from this total. |
| `TMDbHelper.SyncStats.movies.collected` | Movie rows with a collected timestamp. |
| `TMDbHelper.SyncStats.shows.collected` | Distinct TV show IDs with a collected timestamp. This does not require a complete series collection. |
| `TMDbHelper.SyncStats.episodes.collected` | Episode rows with a collected timestamp. |
| `TMDbHelper.SyncStats.total.collected` | Collected movies plus collected episodes. Show and season rows are excluded from this total. |

Watched counts use the selected History source; collected counts use the selected Collection source. A source's available episode counts determine whether a show is fully watched. These are not remote account lifetime statistics, and repeated watches do not increase an item's contribution.

## Publication and lifetime

The add-on service updates these properties at startup and during its maintenance poll, normally every ten minutes. Successful item sync actions and explicit resync operations also update the affected statistics. Skins read the properties; no skin ListItem-monitor setting is required to enable them.

Each watched or collected set is published only after all its movie, show, and episode prerequisites succeed. A failed or incomplete sync retains the previously published set. On an update, disabling or removing the selected source clears its properties; a temporarily unloadable selected source retains them. Clearing synced data also clears the affected properties until they are republished.

Values are published individually, so consumers should not assume an atomic snapshot across multiple property reads. An empty property after startup means no value has been published yet, rather than a confirmed zero.
