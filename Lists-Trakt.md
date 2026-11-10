## Trakt and Sync Lists

The `sync_*` lists use the providers selected in TMDbHelper's Sync settings for History, Watchlist, and Collection. Configure the required sources before using these lists. The corresponding legacy `trakt_*` sync URLs remain compatibility aliases; they do not force Trakt as the source.

The remaining `trakt_*` lists browse Trakt through the installed and enabled `script.module.tmdbhelper.sync.trakt` module. Some require an authenticated Trakt account.

Where a Trakt list entry supplies `ListItem.Property(listed_at)`, the property
contains the local ISO timestamp with a UTC offset.

| Additional Supported Parameters | [Filter](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Additional-Params#optional-exclusion-and-filter-parameters) | [Widget](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Additional-Params#additional-widget-parameters) |
| :--- | :--- | :--- |

| Name | Path | Types |
| :--- | :--- | :--- |
| Watchlist  | `plugin://plugin.video.themoviedb.helper?info=sync_watchlist&amp;tmdb_type=movie` | `movie` `tv`  |
| In-Progress (Unfinished Shows / Movies) | `plugin://plugin.video.themoviedb.helper?info=sync_inprogress&amp;tmdb_type=tv` | `movie` `tv`  |
| On Deck (Unfinished Episodes)  | `plugin://plugin.video.themoviedb.helper?info=sync_ondeck&amp;tmdb_type=tv` | `tv`  |
| Still to Watch (Watchlist + In-Progress) | `plugin://plugin.video.themoviedb.helper?info=sync_towatch&amp;tmdb_type=movie` | `movie` `tv`  |
| Next Episodes | `plugin://plugin.video.themoviedb.helper?info=sync_nextepisodes&amp;tmdb_type=tv` | `tv`  |
| [Your Next Movies](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Sync-Next-Movies) | `plugin://plugin.video.themoviedb.helper?info=sync_nextmovies&amp;tmdb_type=movie` | `movie` |
| Recommended Because You Recently Watched | `plugin://plugin.video.themoviedb.helper?info=sync_becauseyouwatched&amp;tmdb_type=tv` | `movie` `tv`  |
| Recommended Because You Most Watched | `plugin://plugin.video.themoviedb.helper?info=sync_becausemostwatched&amp;tmdb_type=tv` | `movie` `tv`  |
| History | `plugin://plugin.video.themoviedb.helper?info=sync_history&amp;tmdb_type=movie` | `movie` `tv`  |
| [Watched On](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Sync-Watched-On) | `plugin://plugin.video.themoviedb.helper?info=sync_watchedon&amp;tmdb_type=tv&amp;month=Oct&amp;year=2026` | `movie` `tv` `both` |
| [History Stats](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Trakt-History-Stats) | `plugin://plugin.video.themoviedb.helper?info=sync_history_stats&amp;tmdb_type=movie` | `movie` `tv` `both` |
| Most Watched| `plugin://plugin.video.themoviedb.helper?info=sync_mostwatched&amp;tmdb_type=movie` | `movie` `tv`  |
| Recommend | `plugin://plugin.video.themoviedb.helper?info=trakt_recommendations&amp;tmdb_type=movie` | `movie` `tv`  |
| Your Shows Airing This Week  | `plugin://plugin.video.themoviedb.helper?info=trakt_myairing&amp;tmdb_type=tv` | `tv`  |
| Trending  | `plugin://plugin.video.themoviedb.helper?info=trakt_trending&amp;tmdb_type=movie` | `movie` `tv`  |
| Popular (Across all Users)  | `plugin://plugin.video.themoviedb.helper?info=trakt_popular&amp;tmdb_type=movie` | `movie` `tv`  |
| Most Played (Across all Users)  | `plugin://plugin.video.themoviedb.helper?info=trakt_mostplayed&amp;tmdb_type=movie` | `movie` `tv`  |
| Anticipated  | `plugin://plugin.video.themoviedb.helper?info=trakt_anticipated&amp;tmdb_type=movie` | `movie` `tv`  |
| Top 10 Box Office This Week  | `plugin://plugin.video.themoviedb.helper?info=trakt_boxoffice&amp;tmdb_type=movie` | `movie` |
| Trending Lists  | `plugin://plugin.video.themoviedb.helper?info=trakt_trendinglists&amp;tmdb_type=both` | `both`  |
| Popular Lists  | `plugin://plugin.video.themoviedb.helper?info=trakt_popularlists&amp;tmdb_type=both` | `both`  |
| Liked Lists  | `plugin://plugin.video.themoviedb.helper?info=trakt_likedlists&amp;tmdb_type=both` | `both`  |
| Your Lists  | `plugin://plugin.video.themoviedb.helper?info=trakt_mylists&amp;tmdb_type=both` | `both`  |
| Specific List by a User  | `plugin://plugin.video.themoviedb.helper?info=trakt_userlist&amp;tmdb_type=both&amp;list_slug=get-to-the-choppa&amp;user_slug=justin` | `both`  |
