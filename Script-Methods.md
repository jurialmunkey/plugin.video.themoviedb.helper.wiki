## Script methods

Call commands from skin actions or other add-ons with Kodi's `RunScript` built-in:

```text
RunScript(plugin.video.themoviedb.helper,COMMAND,parameter=value)
```

A command can be a bare flag or a key with a value, as shown below. Pass one primary command per call. Ordinary values are parsed as strings; a bare argument becomes `True`, while an empty `key=` becomes `None`. Do not assume every command converts the string `false` to a Boolean. Optional flags documented below should be omitted when off.

Use `tmdb_type`, not the deprecated `type`. Item commands use the TV show's TMDb ID plus `season`/`episode` for TV episodes, not the episode's own TMDb ID. Only commands explicitly supporting lookup parameters resolve a missing ID. A `RunScript` invocation has no direct return value: output appears through Kodi windows, properties, playback, or persisted changes.

`$WINPROP[key]` in an argument is replaced with `Window(Home).Property(TMDbHelper.WinProp.key)` before dispatch. This is a script argument substitution, distinct from Kodi's `$INFO[...]` expansion.

## Playback and browsing

| Command | Parameters | Behavior |
| :--- | :--- | :--- |
| `play=movie` or `play=tv` | `tmdb_id` or lookup fields; TV `season`, `episode`; optional `ignore_default=true`, `allow_playlist=false` | Resolve and play an item. `ignore_default` forces player selection. See [Player Function](Player-Function#calling-players-via-runscript). |
| `play_using=FILENAME.json` | `tmdb_type`, `tmdb_id`/`imdb_id`/`query`, optional `year`, TV coordinates, `mode=search` | Use a specific player definition, defaulting to play mode. Omitting `tmdb_type` uses focused-item details. See [Player Function](Player-Function). |
| `play_random=ENCODED_URL` | Percent-encoded TMDbHelper folder URL | Traverse randomly ordered branches until a playable movie or episode is found. Selects from the current page at each level, skips next-page and special-season entries, and does not enumerate all pages. Starts playback, or shows a notification when no playable entry is found. |
| `related_lists` | `tmdb_type`, `tmdb_id` or lookup fields; optional TV coordinates | Show the item's available related-list choices. |
| `sort_list` | `info` identifying the list, plus that list's URL parameters | Display the list's supported sort choices, then navigate using the selected sort parameters. |
| `drop_collection` | Positive integer `collection_id` | Save a local collection-drop timestamp and refresh the container. This affects collection recommendations, not remote watched history. See [Your Next Movies](Lists-Sync-Next-Movies#dropping-a-collection). |

```text
RunScript(plugin.video.themoviedb.helper,play_random=plugin%3A%2F%2Fplugin.video.themoviedb.helper%2F%3Finfo%3Dpopular%26tmdb_type%3Dmovie)
RunScript(plugin.video.themoviedb.helper,sort_list,info=sync_watchlist,tmdb_type=movie)
```

Encode the whole folder URL supplied to `play_random`, including any commas, so they remain part of that argument. The URL must target TMDbHelper with its trailing `/`; arbitrary plugin URLs and menu-action routes are not random-play targets.

## Item and account actions

| Command | Parameters | Behavior |
| :--- | :--- | :--- |
| `sync_options` | `tmdb_type`, `tmdb_id` or lookup fields; optional `season`, `episode`, `sync_type` | Open the item action menu, or select the named action. See [Sync Options](Trakt-Management-Functions). |
| `sync_trakt` | Same as `sync_options` | Compatibility alias for the same menu. |
| `sync_tmdb` | Same item parameters; optional `sync_type=rating`, `favorite`, or `userlist` | Compatibility entry point selecting the corresponding TMDb account action. Without a selector, opens Sync Options. |
| `authenticate_tmdb`, `revoke_tmdb` | Optional bare `return_settings` | Start TMDb authentication or revoke saved login; optionally reopen settings afterwards. |
| `authenticate_trakt`, `revoke_trakt` | None | Delegate sign-in or sign-out to the Trakt module. |
| `like_list=LIST_ID` | Optional `user_slug` (default `me`); bare `delete` to unlike | Like or unlike a Trakt list. |
| `delete_list=LIST_ID` | None | Run the Trakt list deletion action. |
| `rename_list=LIST_ID` | None | Run the interactive Trakt list rename action. |
| `modify_identifier` | Optional `tmdb_type=movie`, `tv`, `person`, or `reset`; optional `tmdb_id` | Override or reset identification for the focused service-monitor item. Missing type/ID values are selected interactively. This operates on the current monitor identity, not an arbitrary remote item record. |
| `modify_artwork` | `tmdb_type`, `tmdb_id` or lookup fields; optional TV coordinates, `aspect`, `url` | Choose or store custom artwork. Aspects are `poster`, `fanart`, `landscape`, `clearlogo`, `thumb`. Omit aspect/URL for the relevant dialogs. Successful changes refresh the container and service monitor. |
| `refresh_details` | Explicit `tmdb_type`, `tmdb_id`; optional TV coordinates | Force a details/translation refresh and clear custom artwork for the refreshed item. An episode refresh also refreshes its season and show; a season refresh also refreshes its show. Displays completion and refreshes the container. |

## Nodes and player configuration

| Command | Parameters | Behavior |
| :--- | :--- | :--- |
| `make_node` | Optional `name`, `icon`, `path`, `file` | Add a shortcut to a node file. Omitted item fields use the focused list item; omitted `file` opens node selection. Writes under the profile's TMDbHelper `nodes/` directory. |
| `remove_node` | `file`, plus `name` or focused item name; optional `icon`, `path` | Remove matching named entries from that node file. An emptied file is deleted. |
| `set_defaultplayer=movie` or `set_defaultplayer=tv` | None | Open player selection and store the chosen default for that type. |
| `set_chosenplayer` | `tmdb_type`, `tmdb_id`; optional `season`, `episode` | Select and persist an item-specific player preference at the addressed movie/show/season/episode scope. |
| `customise_players` | None | Open the player-definition customisation menu. |
| `update_players` | None | Run the configured player-definition update workflow. |

Node structure is documented in [Node Customisation](Node-Customisation). Player definitions, fallback rules, and numbering are documented in [Player Function](Player-Function).

## Library commands

These commands can write STRM/NFO files and trigger Kodi library work. Their paths and scheduling follow the add-on's saved library configuration.

| Command | Parameters | Behavior |
| :--- | :--- | :--- |
| `add_to_library` | `tmdb_type=movie` or `tv`, `tmdb_id` or lookup fields; optional bare `force` | Export the movie or show to the configured library folder. |
| `user_list=LIST_REFERENCE` | Optional `user_slug` (default `me`), bare `force` | Export a monitored-list source. Source-reference formats are service-specific; preserve references supplied by the list-monitor interface. |
| `monitor_userlist` | None | Open the source-list multiselection dialog used by library updates. |
| `library_autoupdate` | Optional `force=true`, `force=false` (default), or `force=select` | Run library update processing; `select` prompts for the forced-update choice. |
| `recache_kodidb` | None | Refresh cached Kodi library details and show completion. |

## Image and Kodi utility output

| Command | Parameters | Output |
| :--- | :--- | :--- |
| `split_value=VALUE` | Optional `separator` (default ` / `), `property` (default `TMDbHelper.Split`) | Write zero-based Home properties `PROPERTY.0`, `PROPERTY.1`, etc. The supplied property is used as the full prefix. Old higher indexes are not cleared when a later result is shorter. |
| `kodi_setting=SETTING_ID` | Optional `property` (default `KodiSetting`) | Read Kodi's setting and write `Window(Home).Property(TMDbHelper.PROPERTY)`. Do not include `TMDbHelper.` in this command's `property` value unless an extra prefix is intended. |
| `blur_image=IMAGE_URL` | Optional `prefix` (default `ListItem`) | Start asynchronous blur processing. See [Service Monitor](Service-Monitor#blur-monitor) for image output. |
| `image_colors=IMAGE_URL` | Optional `prefix` (default `ListItem`) | Start asynchronous colour extraction. See [Service Monitor](Service-Monitor#color-monitor). |
| `genre_fanart` | None | Populate Home properties `TMDbHelper.genre.movie.ID.fanart` and `TMDbHelper.genre.tv.ID.fanart` from generated genre artwork. |
| `wikipedia=QUERY` | Optional `tmdb_type` | Compatibility call to the standalone Wikipedia script. See [Wikipedia](Wikipedia). |

```text
RunScript(plugin.video.themoviedb.helper,split_value=Action / Adventure,property=MySkin.Genres)
RunScript(plugin.video.themoviedb.helper,kodi_setting=lookandfeel.skin,property=CurrentSkin)
```

## Window management and maintenance

The window-manager commands `add_path`, `add_tmdb`, `add_dbid`, `add_query`, `close_dialog`, `reset_path`, `call_id`, `call_path`, and `call_update` share a handler. Follow the [Extended Info replacement](Replacing-Extended-Info) contract when combining them with window parameters. `recommendations` uses the separate [Recommendations Dialog](Recommendations-Dialog) contract.

| Command | Parameters | Side effects |
| :--- | :--- | :--- |
| `invalidate_sync=SCOPE` | Scope: `watched`, `collection`, `watchlist`, `favorites`, `ratings`, or `all`; optional `sync`, `notification` (both default on) | Invalidate the selected cached data. The default resync retains existing data until successful replacement. A bare `invalidate_sync` opens the scope selector. |
| `delete_itemtype` | Optional `mediatype=movie`, `tvshow`, or `all` | Delete matching item-details cache and custom artwork after confirmation, then invalidate assembled details. Omitting media type opens selection. |
| `delete_listdata` | None | Delete the list cache. Subsequent lists must retrieve data again. |
| `clean_image_cache` | None | Run image-cache cleanup using the configured limit, then reopen its settings. |
| `restart_service` | None | Request the monitor service restart. |
| `open_settings` | None | Open TMDbHelper settings. |

For `invalidate_sync`, omitting `sync` keeps immediate resync enabled. An empty `sync=` disables immediate resync and clears affected cached data instead; an empty `notification=` suppresses the completion dialog. These arguments are not text-Boolean converters: the string `false` is still truthy.

Commands involving dialogs require an interactive Kodi context. Actions that modify data are not read-only queries. Do not use internal service-launch or test routes as skin APIs.
