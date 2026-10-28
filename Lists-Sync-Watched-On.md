## Watched On

`sync_watchedon` lists items whose latest synced watched date matches the supplied calendar components. It uses the History source selected in TMDbHelper's sync settings, with the same item enrichment, pagination, filters, and exclusions as the other sync lists.

Dates are matched in the local timezone. Supply at least one of `day`, `month`, or `year`. Supplied components are combined with AND; omitted components are unrestricted.

| Parameter | Description |
| :--- | :--- |
| `type` | Required. Use `movie` for movies, `tv` for TV shows, or `both` for movies and TV shows. |
| `year` | Four-digit year from `1000` to `9999`, e.g. `2026`. |
| `month` | Number from `1` to `12`, three-letter English abbreviation, or full English month name, e.g. `10`, `Oct`, or `October`. Names are case insensitive. |
| `day` | Number from `1` to `31` for day-of-month, or a three-letter/full English weekday name, e.g. `28`, `Wed`, or `Wednesday`. Names are case insensitive. Numeric `3` means the third day of the month, not Wednesday. |
| `sort_by` | Uses existing sync sort keys. Default `watched` sorts by latest watched date. Other keys include `title`, `year`, `released` (premiered date), `plays`, `runtime`, `votes`, and `random`. |
| `sort_how` | `desc` (default) or `asc`. |
| `page` | Page number, starting at `1`. |

| Selection | Path |
| :--- | :--- |
| TV shows watched in 2026 | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;type=tv&amp;year=2026` |
| TV shows watched in any October | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;type=tv&amp;month=Oct` |
| TV shows watched in October 2026 | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;type=tv&amp;month=Oct&amp;year=2026` |
| TV shows watched on any Wednesday | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;type=tv&amp;day=Wed` |
| TV shows watched on Wednesdays in any October | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;type=tv&amp;month=Oct&amp;day=Wed` |
| TV shows watched on Wednesdays in October 2026 | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;type=tv&amp;month=Oct&amp;day=Wed&amp;year=2026` |
| Movies watched on October 28, 2026, sorted by title | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;type=movie&amp;day=28&amp;month=10&amp;year=2026&amp;sort_by=title&amp;sort_how=asc` |

The standard [filter and exclude parameters](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Additional-Params#optional-exclusion-and-filter-parameters) apply to the resulting item details. For example, append `&amp;filter_key=genre&amp;filter_value=Drama` to keep Drama items.

Invalid or missing date parameters raise an error. Valid components that cannot match a date, such as `month=Feb&amp;day=31`, return an empty list.

Only the latest synced watched date of each item is available. TV shows are matched using the show's latest watched date; this list does not match individual episodes and group them into shows. For example, a show last watched in October will stop matching an October query if watched again in November. Results do not measure play counts within the selected period; `sort_by=plays` uses overall synced play counts.
