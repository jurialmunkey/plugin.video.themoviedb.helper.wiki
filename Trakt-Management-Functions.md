## Trakt Management Functions

#### Watchlist Add
`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=watchlist_add&amp;tmdb_id=$INFO[ListItem.Property(tmdb_id)]&amp;type=movie)`

`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=watchlist_add&amp;tmdb_id=$INFO[ListItem.Property(tmdb_id)]&amp;type=tv)`

`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=watchlist_add&amp;tmdb_id=$INFO[ListItem.Property(tvshow.tmdb_id)]&amp;type=episode&amp;season=$INFO[ListItem.Season]&amp;episode=$INFO[ListItem.Episode])`


#### Watchlist Remove
`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=watchlist_remove&amp;tmdb_id=$INFO[ListItem.Property(tmdb_id)]&amp;type=movie)`

`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=watchlist_remove&amp;tmdb_id=$INFO[ListItem.Property(tmdb_id)]&amp;type=tv)`

`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=watchlist_remove&amp;tmdb_id=$INFO[ListItem.Property(tvshow.tmdb_id)]&amp;type=episode&amp;season=$INFO[ListItem.Season]&amp;episode=$INFO[ListItem.Episode])`


#### Collection Add
`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=collection_add&amp;tmdb_id=$INFO[ListItem.Property(tmdb_id)]&amp;type=movie)`

`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=collection_add&amp;tmdb_id=$INFO[ListItem.Property(tmdb_id)]&amp;type=tv)`

`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=collection_add&amp;tmdb_id=$INFO[ListItem.Property(tvshow.tmdb_id)]&amp;type=episode&amp;season=$INFO[ListItem.Season]&amp;episode=$INFO[ListItem.Episode])`


#### Collection Remove
`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=collection_remove&amp;tmdb_id=$INFO[ListItem.Property(tmdb_id)]&amp;type=movie)`

`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=collection_remove&amp;tmdb_id=$INFO[ListItem.Property(tmdb_id)]&amp;type=tv)`

`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=collection_remove&amp;tmdb_id=$INFO[ListItem.Property(tvshow.tmdb_id)]&amp;type=episode&amp;season=$INFO[ListItem.Season]&amp;episode=$INFO[ListItem.Episode])`


#### Watched History Add
`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=history_add&amp;tmdb_id=$INFO[ListItem.Property(tmdb_id)]&amp;type=movie)`

`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=history_add&amp;tmdb_id=$INFO[ListItem.Property(tmdb_id)]&amp;type=tv)`

`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=history_add&amp;tmdb_id=$INFO[ListItem.Property(tvshow.tmdb_id)]&amp;type=episode&amp;season=$INFO[ListItem.Season]&amp;episode=$INFO[ListItem.Episode])`


#### Watched History Remove
`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=history_remove&amp;tmdb_id=$INFO[ListItem.Property(tmdb_id)]&amp;type=movie)`

`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=history_remove&amp;tmdb_id=$INFO[ListItem.Property(tmdb_id)]&amp;type=tv)`

`RunPlugin(plugin://plugin.video.themoviedb.helper?info=details&amp;trakt=history_remove&amp;tmdb_id=$INFO[ListItem.Property(tvshow.tmdb_id)]&amp;type=episode&amp;season=$INFO[ListItem.Season]&amp;episode=$INFO[ListItem.Episode])`