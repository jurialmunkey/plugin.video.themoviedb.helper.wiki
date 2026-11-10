## Sync Options

TMDbHelper provides a Sync Options menu for item actions. History, Watchlist, and Collection actions use the providers selected for those features in TMDbHelper's Sync settings. Available actions depend on the configured providers and the item. Service-specific actions, such as custom-list actions, show their service name.

Open the menu with the following script commands. The legacy `sync_trakt` command remains an alias for `sync_options`; it does not restrict the menu to Trakt.

```
RunScript(plugin.video.themoviedb.helper,sync_options,tmdb_type=movie,tmdb_id=ID)
RunScript(plugin.video.themoviedb.helper,sync_options,tmdb_type=tv,tmdb_id=ID)
RunScript(plugin.video.themoviedb.helper,sync_options,tmdb_type=tv,tmdb_id=ID,season=SEASON,episode=EPISODE)
```
Replace ID|SEASON|EPISODE with the appropriate $INFO[]  
Note that ID for episodes should be the TVSHOW's ID (not the episode's).

If you do not have TMDb IDs for the items, you can do a lookup using a combination of query|imdb_id|tvdb_id|year instead


```
RunScript(plugin.video.themoviedb.helper,sync_options,tmdb_type=movie,imdb_id=$INFO[ListItem.IMDbNumber],query=$INFO[ListItem.Title],year=$INFO[ListItem.Year])
RunScript(plugin.video.themoviedb.helper,sync_options,tmdb_type=tv,query=$INFO[ListItem.Title],tvdb_id=$INFO[ListItem.Property(tvdb_id)],year=$INFO[ListItem.Year])
RunScript(plugin.video.themoviedb.helper,sync_options,tmdb_type=tv,query=$INFO[ListItem.TVShowTitle],tvdb_id=$INFO[ListItem.Property(tvshow.tvdb_id)],year=$INFO[ListItem.Year],season=$INFO[ListItem.Season],episode=$INFO[ListItem.Episode])
```