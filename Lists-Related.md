## Available Lists
TMDb Helper provides a number of lists that are based upon another item. See lookup parameters link for alternative methods of retrieving TMDb ID when the ListItem does not have ListItem.UniqueID(tmdb)

| Additional Supported Parameters | [Lookup](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Additional-Params#lookup-parameters) | [Filter](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Additional-Params#optional-exclusion-and-filter-parameters) | [Widget](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Additional-Params#additional-widget-parameters) |
| :--- | :--- | :--- | :--- |

| Name | Path | Types | Note |
| :--- | :--- | :--- | :--- |
| Recommend | `plugin://plugin.video.themoviedb.helper?info=recommendations&amp;tmdb_type=movie&amp;tmdb_id=348` | `movie` `tv` ||
| Similar | `plugin://plugin.video.themoviedb.helper?info=similar&amp;tmdb_type=movie&amp;tmdb_id=348` | `movie` `tv` ||
| Cast | `plugin://plugin.video.themoviedb.helper?info=cast&amp;tmdb_type=movie&amp;tmdb_id=348` | `movie` `tv` | By default returns main cast from latest season for tv. Use `&amp;aggregate=true` to return full cast for tv show.  |
| Crew | `plugin://plugin.video.themoviedb.helper?info=crew&amp;tmdb_type=movie&amp;tmdb_id=348` | `movie` `tv` | By default returns main cast from latest season for tv. Use `&amp;aggregate=true` to return full cast for tv show. |
| Keywords | `plugin://plugin.video.themoviedb.helper?info=movie_keywords&amp;tmdb_type=movie&amp;tmdb_id=348` | `movie` ||
| Reviews | `plugin://plugin.video.themoviedb.helper?info=reviews&amp;tmdb_type=movie&amp;tmdb_id=348` | `movie` `tv` ||
| Posters | `plugin://plugin.video.themoviedb.helper?info=posters&amp;tmdb_type=movie&amp;tmdb_id=348` | `movie` `tv` ||
| Fanart | `plugin://plugin.video.themoviedb.helper?info=fanart&amp;tmdb_type=movie&amp;tmdb_id=348` | `movie` `tv` ||
| Videos | `plugin://plugin.video.themoviedb.helper?info=videos&amp;tmdb_type=movie&amp;tmdb_id=348` | `movie` `tv` ||
| Seasons | `plugin://plugin.video.themoviedb.helper?info=seasons&amp;tmdb_type=tv&amp;tmdb_id=48891` | `tv` ||
| Episodes in Season | `plugin://plugin.video.themoviedb.helper?info=episodes&amp;tmdb_type=tv&amp;tmdb_id=48891&amp;season=2` | `tv` ||
| Episode Cast | `plugin://plugin.video.themoviedb.helper?info=cast&amp;tmdb_type=tv&amp;tmdb_id=48891&amp;season=2&amp;episode=1` | `tv` ||
| Episode Thumbs | `plugin://plugin.video.themoviedb.helper?info=episode_thumbs&amp;tmdb_type=tv&amp;tmdb_id=48891&amp;season=2&amp;episode=1` | `tv` ||
| Movies an Actor is Cast in | `plugin://plugin.video.themoviedb.helper?info=stars_in_movies&amp;type=person&amp;query=$INFO[ListItem.Label]` | `person` ||
| TvShows an Actor is Cast in | `plugin://plugin.video.themoviedb.helper?info=stars_in_tvshows&amp;type=person&amp;query=$INFO[ListItem.Label]` | `person` ||
| Movies a Person is a Crew Member on | `plugin://plugin.video.themoviedb.helper?info=crew_in_movies&amp;type=person&amp;query=$INFO[ListItem.Label]` | `person` ||
| TvShows a Person is a Crew Member on | `plugin://plugin.video.themoviedb.helper?info=crew_in_tvshows&amp;type=person&amp;query=$INFO[ListItem.Label]` | `person` ||
| Images of a Person | `plugin://plugin.video.themoviedb.helper?info=images&amp;type=person&amp;query=$INFO[ListItem.Label]` | `person` ||
| All Movies in a Collection (aka Set) | `plugin://plugin.video.themoviedb.helper?info=collection&amp;type=collection&amp;query=$INFO[ListItem.Set]` | `collection` ||
| Recommendation for Next Item to Watch. | `plugin://plugin.video.themoviedb.helper?info=next_recommendation&amp;type=tv&amp;tmdb_id=48891&amp;season=2&amp;episode=4` | `tv` `movie` | Displays next episode for tvshow or next movie for collection. If there is no next item it displays the first item from info=recommendations. |
| Search | `plugin://plugin.video.themoviedb.helper?info=search&amp;type=movie&amp;query=$INFO[ListItem.Label]` <br><br>`&amp;year=`<br>`&amp;first_air_date_year=`<br>`&amp;primary_release_year=` | `movie` `tv` `person` `both` `collection` `company` `keyword` |
