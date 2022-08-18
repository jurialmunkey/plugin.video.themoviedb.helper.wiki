## Available Lists
TMDb Helper provides a number of lists that are based upon another item.

| Name | Path | Types |
| :--- | :--- | :--- |
| Recommend | `plugin://plugin.video.themoviedb.helper?info=recommendations&amp;type=movie&amp;imdb_id=$INFO[ListItem.IMDBNumber]` | `movie` `tv` |
| Similar | `plugin://plugin.video.themoviedb.helper?info=similar&amp;type=movie&amp;imdb_id=$INFO[ListItem.IMDBNumber]` | `movie` `tv` |
| Cast | `plugin://plugin.video.themoviedb.helper?info=cast&amp;type=movie&amp;imdb_id=$INFO[ListItem.IMDBNumber]` | `movie` `tv` |
| Crew | `plugin://plugin.video.themoviedb.helper?info=crew&amp;type=movie&amp;imdb_id=$INFO[ListItem.IMDBNumber]` | `movie` `tv` |
| Keywords | `plugin://plugin.video.themoviedb.helper?info=movie_keywords&amp;type=movie&amp;imdb_id=$INFO[ListItem.IMDBNumber]` | `movie` |
| Reviews | `plugin://plugin.video.themoviedb.helper?info=reviews&amp;type=movie&amp;imdb_id=$INFO[ListItem.IMDBNumber]` | `movie` `tv` |
| Posters | `plugin://plugin.video.themoviedb.helper?info=posters&amp;type=movie&amp;imdb_id=$INFO[ListItem.IMDBNumber]` | `movie` `tv` |
| Fanart | `plugin://plugin.video.themoviedb.helper?info=fanart&amp;type=movie&amp;imdb_id=$INFO[ListItem.IMDBNumber]` | `movie` `tv` |
| Videos | `plugin://plugin.video.themoviedb.helper?info=videos&amp;type=movie&amp;imdb_id=$INFO[ListItem.IMDBNumber]` | `movie` `tv` |
| Seasons | `plugin://plugin.video.themoviedb.helper?info=seasons&amp;type=tv&amp;query=$INFO[ListItem.TvShowTitle]` | `tv` |
| Episodes in Season | `plugin://plugin.video.themoviedb.helper?info=episodes&amp;type=tv&amp;query=$INFO[ListItem.TvShowTitle]&amp;season=2` | `tv` |
| Episode Cast | `plugin://plugin.video.themoviedb.helper?info=cast&amp;type=tv&amp;query=$INFO[ListItem.TvShowTitle]&amp;episode_year=$INFO[ListItem.Year]&amp;season=2&amp;episode=1` | `tv` |
| Episode Thumbs | `plugin://plugin.video.themoviedb.helper?info=episode_thumbs&amp;type=tv&amp;query=$INFO[ListItem.TvShowTitle]&amp;season=2&amp;episode=1` | `tv` |
| Movies an Actor is Cast in | `plugin://plugin.video.themoviedb.helper?info=stars_in_movies&amp;type=person&amp;query=$INFO[ListItem.Label]` | `person` |
| TvShows an Actor is Cast in | `plugin://plugin.video.themoviedb.helper?info=stars_in_tvshows&amp;type=person&amp;query=$INFO[ListItem.Label]` | `person` |
| Movies a Person is a Crew Member on | `plugin://plugin.video.themoviedb.helper?info=crew_in_movies&amp;type=person&amp;query=$INFO[ListItem.Label]` | `person` |
| TvShows a Person is a Crew Member on | `plugin://plugin.video.themoviedb.helper?info=crew_in_tvshows&amp;type=person&amp;query=$INFO[ListItem.Label]` | `person` |
| Images of a Person | `plugin://plugin.video.themoviedb.helper?info=images&amp;type=person&amp;query=$INFO[ListItem.Label]` | `person` |
| All Movies in a Collection (aka Set) | `plugin://plugin.video.themoviedb.helper?info=collection&amp;type=movie&amp;query=$INFO[ListItem.Set]` | `movie` |
| Search | `plugin://plugin.video.themoviedb.helper?info=search&amp;type=movie&amp;query=$INFO[ListItem.Label]` | `movie` `tv` `person` |

## Lookup Parameters 
| Params | Required | Possible Values | Details |
| :--- | :--- | :--- | :--- |
| `&amp;type=` | Required | `movie` `tv` `person` | Type of item | 
| `&amp;imdb_id` | Optional | `ListItem.IMDbNumber` `ListItem.Property(imdb_id)` | IMDb ID of item |
| `&amp;tmdb_id=` | Optional | `ListItem.Property(tmdb_id)` | TMDb ID of item |
| `&amp;query=` | Optional | `ListItem.Title` `ListItem.TvShowTitle` | Title of item |
| `&amp;year=` | Optional | `ListItem.Year` |  Used in conjunction with query= to match item to exact year |
| `&amp;episode_year=` | Optional | `ListItem.Year` |  Used in conjunction with query= to match fuzzily to year because the episode year doesn't match tvshow year. Will find the most recent show in the search with a first aired date on or before the year specified |

Must specify either query, imdb_id, or tmdb_id. Use year param with query for more precise results.

## Optional Exclusion and Filter Parameters
| Param | Description |
| :--- | :--- |
| `&amp;filter_key=KEY&amp;filter_value=VALUE` | Only include items that have the specified key that matches the specified value. |
| `&amp;exclude_key=KEY&amp;exclude_value=VALUE` | Exclude all items that have the specified key that matches the specified value. |


## Additional Widget Parameters
| Param | Description |
| :--- | :--- |
| `&amp;nextpage=true` | Displays the "Next Page" item at the end of lists with a next page. Set to `false` to override any user settings and force the nextpage item to be hidden. |
| `&amp;fanarttv=true` | Gets additional artwork from FanartTV. Used if you required additional artwork for a widget in video info dialog. Set to `false` to override user's settings and prevent unneeded additional artwork lookups |
| `&amp;cacheonly=true` | Prevents additional TMDb details and FanartTV artwork lookups for items unless cached. Recommended to use for speed on widgets where only basic info is needed (i.e. poster, fanart, title, year). (v4.4.57+) |
| `&amp;widget=true` | Overrides the user's TMDbHelper default onclick setting if "browse" and forces it to be "play". This param is automatically appended if the widget was added via skinshortcuts dialog in skin settings. Applies any "widget" based TMDbHelper user settings |
| `&amp;detailed=true` | For performance purposes, default indexed properties (e.g. Cast.X.Name) are not set on lists even if details are available. If you are using a widget which requires these properties set the detailed param to true (v4.10.30+) |
