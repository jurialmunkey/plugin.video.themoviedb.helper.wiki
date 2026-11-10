## Watched On

`sync_watchedon` lists items whose latest synced watched date matches the supplied calendar components. It uses the History source selected in TMDbHelper's sync settings, with the same item enrichment, pagination, filters, and exclusions as the other sync lists.

Dates are matched in the local timezone. Supply at least one of `day`, `month`, or `year`. Supplied components are combined with AND; omitted components are unrestricted unless selected by a relative value's resulting date.

| Parameter | Description |
| :--- | :--- |
| `tmdb_type` | Required. Use `movie` for movies, `tv` for TV shows, or `both` for movies and TV shows. |
| `year` | Four-digit year from `1000` to `9999`, e.g. `2026`. Use `0` for the current year, `-1` for last year, etc. |
| `month` | Number from `1` to `12`, three-letter English abbreviation, or full English month name, e.g. `10`, `Oct`, or `October`. Names are case insensitive. Use `0` for the current month, `-1` for last month, etc. Relative months also select the resulting year. |
| `day` | Number from `1` to `31` for day-of-month, or a three-letter/full English weekday name, e.g. `28`, `Wed`, or `Wednesday`. Names are case insensitive. Numeric `3` means the third day of the month, not Wednesday. Use `0` for today, `-1` for yesterday, etc. Relative days also select the resulting month and year. |
| `sort_by` | Uses existing sync sort keys. Default `watched` sorts by latest watched date. Other keys include `title`, `year`, `released` (premiered date), `plays`, `runtime`, `votes`, and `random`. |
| `sort_how` | `desc` (default) or `asc`. |
| `page` | Page number, starting at `1`. |

| Selection | Path |
| :--- | :--- |
| TV shows watched in 2026 | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;tmdb_type=tv&amp;year=2026` |
| TV shows watched in any October | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;tmdb_type=tv&amp;month=Oct` |
| TV shows watched in October 2026 | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;tmdb_type=tv&amp;month=Oct&amp;year=2026` |
| TV shows watched on any Wednesday | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;tmdb_type=tv&amp;day=Wed` |
| TV shows watched on Wednesdays in any October | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;tmdb_type=tv&amp;month=Oct&amp;day=Wed` |
| TV shows watched on Wednesdays in October 2026 | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;tmdb_type=tv&amp;month=Oct&amp;day=Wed&amp;year=2026` |
| Movies watched on October 28, 2026, sorted by title | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;tmdb_type=movie&amp;day=28&amp;month=10&amp;year=2026&amp;sort_by=title&amp;sort_how=asc` |
| TV shows watched this month | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;tmdb_type=tv&amp;month=0` |
| TV shows watched last month | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;tmdb_type=tv&amp;month=-1` |
| Movies watched yesterday | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;tmdb_type=movie&amp;day=-1` |

Relative values use one snapshot of today's local date and carry into other components. For example, on January 1, 2026, `month=-1` selects December 2025 and `day=-1` selects December 31, 2025. `month=Oct` alone continues to select Octobers across all years.

Components are resolved in year, month, then day order. An explicit year or month replaces that component of the reference date; a relative value shifts it. On January 1, 2026, `year=-1&amp;month=-1` selects December 2024, and `year=0&amp;month=0&amp;day=-1` selects December 31, 2025. Calendar year/month shifts clamp the reference day to the last day of the target month before applying a relative day, so on March 31, 2026, `month=-1&amp;day=0` selects February 28, 2026. Positive numeric days remain literal filters, so `month=Feb&amp;day=31` returns no matches.

The standard [filter and exclude parameters](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Additional-Params#optional-exclusion-and-filter-parameters) apply to the resulting item details. For example, append `&amp;filter_key=genre&amp;filter_value=Drama` to keep Drama items.

Invalid or missing date parameters raise an error. Valid components that cannot match a date, such as `month=Feb&amp;day=31`, return an empty list.

## ListItem Properties

Each movie or TV show exposes the following properties when the corresponding component is selected. Components resolved by relative-date carry are included too; for example, `day=-1` sets all three properties, while `month=-1` sets `month` and `year`.

| Property | Description |
| :--- | :--- |
| `ListItem.Property(month)` | Full watched month name when a month is selected, e.g. `October`. |
| `ListItem.Property(day)` | Full watched weekday name when a day-of-month or weekday is selected, e.g. `Wednesday`. Numeric day filters use each item's actual watched weekday, so `day=28` can produce different weekday names across months and years. |
| `ListItem.Property(year)` | Watched year when a year is selected, e.g. `2026`. This property is separate from the item's release-year infolabel. |

Names follow the existing date-formatting helpers. Unselected components have no property. For example, `month=Oct` sets only `month`, and `month=Oct&amp;day=Wed&amp;year=2026` sets `month=October`, `day=Wednesday`, and `year=2026`.

Only the latest synced watched date of each item is available. TV shows are matched using the show's latest watched date; this list does not match individual episodes and group them into shows. For example, a show last watched in October will stop matching an October query if watched again in November. Results do not measure play counts within the selected period; `sort_by=plays` uses overall synced play counts.
