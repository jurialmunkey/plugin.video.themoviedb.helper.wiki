## History Stats

TMDbHelper provides a stats list with one item per day or calendar month. These items are useful for displaying watched counts in a widget or a Custom Skin Window, including charts using the count and percentage properties.

The list uses synced watched data from the History source selected in TMDbHelper's Sync settings. Configure the selected provider before using the list. The legacy `trakt_history_stats` URL remains an alias for `sync_history_stats` and uses the same selected source.

| Examples | Path |
| :--- | :--- |
| Movies watched over the last 30 days | `plugin://plugin.video.themoviedb.helper?info=sync_history_stats&amp;tmdb_type=movie` |
| Episodes watched over the last 7 days | `plugin://plugin.video.themoviedb.helper?info=sync_history_stats&amp;tmdb_type=tv&amp;days=7` |
| Movies and episodes watched over the last 30 days | `plugin://plugin.video.themoviedb.helper?info=sync_history_stats&amp;tmdb_type=both&amp;days=30` |
| Movies and episodes watched per month over the last 12 months | `plugin://plugin.video.themoviedb.helper?info=sync_history_stats&amp;tmdb_type=both&amp;period=month&amp;months=12` |
| Episodes watched per month over the last 6 months, oldest first | `plugin://plugin.video.themoviedb.helper?info=sync_history_stats&amp;tmdb_type=tv&amp;period=month&amp;months=6&amp;sort_how=asc` |

## Available Parameters

| Param | Description |
| :--- | :--- |
| `&amp;tmdb_type=` | Type of item. Required! Use `movie` for movies, `tv` for episodes, or `both` to combine movies and episodes. TV show and season counts are not added to episode counts. |
| `&amp;period=` | Use `day` for daily counts (default) or `month` for monthly counts. |
| `&amp;days=` | Number of days to include for `period=day`, including today. Default is `30`. Use a positive integer e.g. `days=7` includes today and the previous six days. Ignored for monthly lists. |
| `&amp;months=` | Number of calendar months to include for `period=month`, including the current month. Default is `12`. Use a positive integer e.g. `months=3` includes the current month and the previous two months. Ignored for daily lists. |
| `&amp;sort_how=` | Date order. Use `desc` for newest first (default) or `asc` for oldest first. |

Dates are grouped using the local timezone. Monthly lists use calendar months, with the current month counted up to today. Periods with no watched items are included with a count of `0`.

The list has no pagination and uses container content `files`. Each item represents a period and is not a playable movie, episode, or folder.

NOTE: Each movie or episode is counted once, using its latest synced watch date. Previous plays of the same item are not counted separately.

## Special ListItem.Infolabels for History Stats

| Infolabel | Description |
| :--- | :--- |
| `ListItem.Label` | Date in `YYYY-MM-DD` format for daily lists e.g. `2026-10-10`. Month in `YYYY-MM` format for monthly lists e.g. `2026-10`. |
| `ListItem.Title` | Same as `ListItem.Label`. |
| `ListItem.Label2` | Watched count for this period as a string e.g. `5`. |
| `ListItem.Property(count)` | Watched count for this day or month. |
| `ListItem.Property(watched_count)` | Same as `ListItem.Property(count)`. |
| `ListItem.Property(total)` | Sum of watched counts across all requested periods. Same value on every item. |
| `ListItem.Property(percent)` | This period's share of the total, calculated as `count * 100 // total`. Returns `0` when the total is zero. |
| `ListItem.Property(lowest)` | Lowest count across all requested periods, including zero-count periods. Same value on every item. |
| `ListItem.Property(highest)` | Highest count across all requested periods. Same value on every item. |
| `ListItem.Property(rank)` | Rank by count, lowest first, starting at `1`. Ties share a rank and leave gaps e.g. counts `0, 2, 2, 6` have ranks `1, 2, 2, 4`. Independent of date order. |
| `ListItem.Property(percentile)` | Count as a percentage of the highest count, calculated as `count * 100 // highest`. Returns `0` when the highest count is zero. Useful for scaling bars so the highest count is `100`. |
| `ListItem.Property(week_count)` | Daily lists only. Sum of counts in this item's seven-day block within the month, restricted to days in the requested range. See `week_number` below. |
| `ListItem.Property(month_count)` | Daily lists only. Sum of counts in this item's calendar month, restricted to days in the requested range. |

Percentages are whole numbers rounded down. Numeric properties remain available when their value is `0`.

The list supports [exclusion and filter parameters](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Additional-Params#optional-exclusion-and-filter-parameters). Totals, ranks, and percentages are calculated across the requested periods before filtering, so hiding an item does not change these values.

## Date Properties

Monthly items use the first day of the month for all date properties. For example, the October 2026 item uses `2026-10-01`, even when the current date is later in October.

| Infolabel | Description |
| :--- | :--- |
| `ListItem.Property(long)` | Formatted date using "Long date format" in Kodi Settings > Interface > Region. |
| `ListItem.Property(short)` | Formatted date using `%d %b` e.g. `10 Oct`. |
| `ListItem.Property(day)` | Day name using `%A` e.g. `Saturday`. |
| `ListItem.Property(day_short)` | Short day name using `%a` e.g. `Sat`. |
| `ListItem.Property(day_letter)` | First letter of the short day name e.g. `S`. |
| `ListItem.Property(year)` | Year using `%Y` e.g. `2026`. |
| `ListItem.Property(custom)` | Formatted date using `Skin.String(TMDbHelper.Date.Format)`, or `%d %b %Y` if the skin string is empty. |
| `ListItem.Property(month)` | Month name using `%B` e.g. `October`. |
| `ListItem.Property(month_short)` | Short month name using `%b` e.g. `Oct`. |
| `ListItem.Property(month_number)` | Month number from `1` to `12`. |
| `ListItem.Property(day_number)` | Day of the month from `1` to `31`. Always `1` for monthly items. |
| `ListItem.Property(week_number)` | Seven-day block within the month: days 1-7 are week `1`, 8-14 are week `2`, 15-21 are week `3`, 22-28 are week `4`, and 29-31 are week `5`. Always `1` for monthly items. |

## Count and Percentage Example

For four requested periods with counts `0, 2, 2, 6`, every item has `total=10`, `lowest=0`, and `highest=6`.

| count | percent | percentile | rank |
| :--- | :--- | :--- | :--- |
| `0` | `0` | `0` | `1` |
| `2` | `20` | `33` | `2` |
| `2` | `20` | `33` | `2` |
| `6` | `60` | `100` | `4` |

If every period has a count of `0`, then `total`, `lowest`, `highest`, `percent`, and `percentile` are all `0`, and every item has `rank=1`.
