## Available Lists
TMDb Helper provides a number of lists that are based upon another item.

| Additional Supported Parameters | [Lookup](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Additional-Params#lookup-parameters) | [Filter](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Additional-Params#optional-exclusion-and-filter-parameters) | [Widget](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Additional-Params#additional-widget-parameters) |
| :--- | :--- | :--- | :--- |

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
| Search | `plugin://plugin.video.themoviedb.helper?info=search&amp;type=movie&amp;query=$INFO[ListItem.Label]` <br><br>Optional<br>`&amp;year=`<br>`&amp;first_air_date_year=`<br>`&amp;primary_release_year=` | `movie` `tv` `person` `both` `collection` `company` `keyword` |
