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

## Available Parameters 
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
