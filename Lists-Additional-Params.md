## Optional Exclusion and Filter Parameters

Several lists support filtering and excluding items based upon item properties.

| Param | Description |
| :--- | :--- |
| `filter_key=KEY&amp;filter_value=VALUE` | Only include items where the specified key matches the specified value. |
| `exclude_key=KEY&amp;exclude_value=VALUE` | Exclude all items that have the specified key that matches the specified value. |

#### Advanced Usage Examples

| Examples | Description |
| :--- | :--- |
| `filter_key=genre&amp;filter_value=Action / Adventure` | Checking for multiple values is possible by using a `/`. For instance, this filter will include items that have Action or Adventure as a genre |
| `exclude_key=providers&amp;exclude_value=is_empty` | The `is_empty` value can be used to check for empty keys. For instance, this exclusion will exclude items that without a provider. |
| `exclude_key=year&amp;exclude_value=2000&amp;exclude_operator=lt` | By default the standard comparison uses the IN operator to check if the specified VALUE is IN the KEY. The operator can be changed to any [standard python operator](https://docs.python.org/3/library/operator.html). For instance, this exclusion will exclude items where the year is LESS THAN (lt) 2000.  |
| `filter_key=premiered&amp;filter_value=$DAYS[-120]&amp;filter_operator=lt` | As of 5.1.37 the `$DAYS[X]` can be used to generate a date X days from today - e.g. `$DAYS[-120]` will generate the date which was 120 days ago. The example filter here will only include items which premiered at least 120 days ago.  |


## Lookup Parameters 

| Params | Required | Possible Values | Details |
| :--- | :--- | :--- | :--- |
| `tmdb_type=` | Required | `movie` `tv` `person` | Type of item | 
| `imdb_id=` | Optional | `ListItem.IMDbNumber` `ListItem.Property(imdb_id)` | IMDb ID of item |
| `tmdb_id=` | Optional | `ListItem.Property(tmdb_id)` | TMDb ID of item |
| `query=` | Optional | `ListItem.Title` `ListItem.TvShowTitle` | Title of item |
| `year=` | Optional | `ListItem.Year` |  Used in conjunction with query= to match item to exact year |
| `episode_year=` | Optional | `ListItem.Year` |  Used in conjunction with query= to match fuzzily to year because the episode year doesn't match tvshow year. Will find the most recent show in the search with a first aired date on or before the year specified |


## Additional Widget Parameters
| Param | Description |
| :--- | :--- |
| `nextpage=true` | Displays the "Next Page" item at the end of lists with a next page. Set to `false` to override any user settings and force the nextpage item to be hidden. |
| `nextepisodes=true` | Replaces TV shows with the user's next episode from the same source as Your Next Episodes. Shows without a next episode use S01E01. Defaults to `false`. List order and pagination are preserved; other item types are unchanged. |
| `fanarttv=true` | ~Gets additional artwork from FanartTV. Used if you required additional artwork for a widget in video info dialog. Set to `false` to override user's settings and prevent unneeded additional artwork lookups~ Depreciated. This param no longer has any effect. |
| `cacheonly=true` | Reuse cached item details without retrieving or refreshing missing details. `cacheonly=false` allows retrieval. The default belongs to the concrete list class: common directories default to `false`, while cache-only views default to `true`. `detailed=true` controls extended output separately. The former `TMDbHelper.DisableDefaultCacheOnly` skin setting is no longer read. |
| `widget=true` | This param is automatically appended if the widget was added via skinshortcuts dialog in skin settings. Applies any "widget" based TMDbHelper user settings |
| `detailed=true` | For performance purposes, default indexed properties (e.g. Cast.X.Name) are not set on lists even if details are available. If you are using a widget which requires these properties set the detailed param to true (v4.10.30+) |

## Detail and presentation controls

These parameters apply to directories using the normal item-finalisation pipeline. Concrete list classes can fix or override a value; they are not universal switches for every endpoint.

| Parameter | Default | Contract |
| :--- | :--- | :--- |
| `translated=true` | `false` | Request TMDb translation metadata when details are retrieved. Use `detailed=true` as well to expose the translated item properties. `cacheonly=true` does not fetch missing translations; use `cacheonly=false` for a lookup. See [translation output](Detailed-Item#translation-properties). |
| `labelformatting=false` | `true` | Disable the normal unaired-item colour/italic label formatting. Does not itself hide items, alter the title infolabel, or disable unaired filtering. |
| `hide_unaired=true` | `false` in the common container | Hide items identified as unaired. Season directories and episode directories can override this from their own settings. |
| `only_unaired=true` | `false` | Keep only unaired items. Combining with `hide_unaired=true` removes both aired and unaired ordinary entries. |
| `localonly=true` | `false` | On standard TMDb and Discover result lists, retain matches found in the Kodi library. The list may scan up to eight upstream pages to find up to 20 matches; the next-page callback advances the upstream position. This is not a general filter implemented by every directory. |

Unaired filtering is bypassed for special-season entries and for routes that suppress unaired handling, including `details`, `trakt_calendar`, `library_nextaired`, `videos`, `sync_watchlist_anticipated`, its legacy alias, and `trakt_anticipated`. Setting `labelformatting=false` does not change this routing rule. Filtering can leave a page with fewer entries; it does not promise to backfill the page.

```text
plugin://plugin.video.themoviedb.helper/?info=popular&tmdb_type=movie&translated=true&detailed=true&cacheonly=false
plugin://plugin.video.themoviedb.helper/?info=popular&tmdb_type=tv&hide_unaired=true&labelformatting=false
```

## Pagination and inherited defaults

`page` starts at `1`. `length` is a page multiplier for lists based on the standard list-properties implementation: its usual item limit is 20 times the effective multiplier. It is capped at eight in cache-only mode, or at the list's configured page multiplier when fetching details. Other lists may use an explicit `limit`, fixed page size, or no pagination; see the [endpoint reference](List-Endpoints).

`nextpage=false` always suppresses the next-page entry. `nextpage=true` permits it but does not override a disabled Widget next page setting when `widget=true`.

`detailed=true` enables indexed metadata mapping; it does not imply `translated=true`. `cacheonly=true` permits reuse of cached details without refreshing them. `cacheonly=false` permits retrieval, with the detail level determined by the list and `detailed`. The `details` endpoint fixes detailed output on and cache-only mode off. These controls do not guarantee that a particular field exists in the source data.
