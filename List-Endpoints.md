## List endpoint reference

Use these paths as container content or widget URLs:

```text
plugin://plugin.video.themoviedb.helper/?info=ENDPOINT&tmdb_type=TYPE
```

Use `&amp;` instead of `&` inside XML. Encode parameter values as URL query values. `tmdb_type` identifies the TMDb media type; the returned Kodi content may differ, for example an episode list requested with `tmdb_type=tv`.

[Additional parameters](Lists-Additional-Params) describes detail enrichment, filtering, and widget options. [Detailed Item](Detailed-Item) describes normal item output. An endpoint-specific mapper can supply additional properties or folder callbacks. Follow returned item paths when drilling into a directory rather than reconstructing them from labels.

## Existing list references

| Lists | Reference |
| :--- | :--- |
| Popular, top rated, upcoming, airing, trending, revenue, most voted | [Default lists](Lists-Trending) |
| Search, cast, crew, artwork, recommendations, seasons, episodes, collections | [Related lists](Lists-Related) |
| Discover results and saved queries | [Discover](Lists-Discover) |
| History, watchlist, next episodes, Trakt browsing | [Trakt and sync lists](Lists-Trakt) |
| Calendar date ranges and stacked episode properties | [Next Aired Calendar](Lists-Next-Aired-Calendar) |
| Collection-based movie recommendations | [Your Next Movies](Lists-Sync-Next-Movies) |
| Combined next-to-watch and paused items | [Currently Watching](Lists-Sync-Currently-Watching) |
| Calendar-component watched filters | [Watched On](Lists-Sync-Watched-On) |
| Daily/monthly counts | [History Stats](Lists-Trakt-History-Stats) |
| MDbList and saved JSON lists | [MDbList lists](Lists-MDbList) |

## Additional sync endpoints

The following endpoints use synced data. The selected source must supply the requested data. Standard sync lists accept `page` starting at `1`, plus `sort_by` and `sort_how`. Their page size is normally 20 times the Sync page multiplier. `sort_by=random` suppresses the next-page item. Filters and item enrichment still use the normal list pipeline.

| `info` | Common `tmdb_type` values | Results and default order |
| :--- | :--- | :--- |
| `sync_collection` | `movie`, `tv`, `both` | Collected movies/shows, title ascending. |
| `sync_watchlist_released` | `movie`, `tv`, `both` | Watchlist items with a known premiered date before the current UTC date; release descending. Today is not included by this query. |
| `sync_watchlist_anticipated` | `movie`, `tv`, `both` | Watchlist items premiering today or later in UTC, or with an unknown date; release ascending. |
| `sync_dropped` | `tv` | Dropped shows, retaining the source list order. |
| `sync_ondeck_unwatched` | `movie`, `tv` | Paused movies or episodes without a watched timestamp, pause date descending. `tv` returns episodes. |
| `sync_upnext` | `tv` | Upcoming-to-watch episodes for the show selected by required `tmdb_id`. This is not the global next-episodes list. |

Standard sort keys include `title`, `year`, `released`, `runtime`, `votes`, `watched`, `plays`, `paused`, and `random`; meaningful keys depend on the list. `sort_how=asc` or `desc` overrides the key's normal direction. Next-episode ordering additionally supports `airdate`, `recentlywatched`, `todays`, and `lastweek`.

```text
plugin://plugin.video.themoviedb.helper/?info=sync_watchlist_released&tmdb_type=movie&page=1&sort_by=title&sort_how=asc
plugin://plugin.video.themoviedb.helper/?info=sync_upnext&tmdb_type=tv&tmdb_id=48891
```

### Airing Next

| `info` | Seed shows | Output |
| :--- | :--- | :--- |
| `sync_airingnext` | Unhidden shows started in synced history | The TMDb next-aired episode for each eligible show. |
| `library_airingnext` | Shows in the Kodi video library | The TMDb next-aired episode for each eligible show. |

These lists return episode content ordered by premiered date ascending, not the next unwatched episode. They include entries passing the next-aired date check, including today's date. They accept `page=1` and optional positive `length`. Page size is 20 times the effective multiplier: `length` is capped at eight in cache-only mode, or at the configured Other page multiplier when fetching details. Omitting `length` uses that configured multiplier. Results are briefly cached. They do not accept the calendar's `startdate`/`days` range contract.

## Combined person credits

| `info` | Required parameters | Output |
| :--- | :--- | :--- |
| `stars_in_both` | `tmdb_type=person`, `tmdb_id` | Movies and TV shows credited as cast. |
| `crew_in_both` | `tmdb_type=person`, `tmdb_id` | Movies and TV shows credited as crew. |
| `credits_in_both` | `tmdb_type=person`, `tmdb_id` | Combined cast and crew credits across movies and TV shows. |

These database-view lists also accept `page`, `limit`, `sort_by`, `sort_how`, filters, and `cacheonly`. The default maximum `limit` is 250. With `cacheonly=true`, that limit is the page size; otherwise it is capped by 20 times the Sync page multiplier. A next-page item is returned when more records exist. Container content follows the dominant movie/TV type on the returned page; use each item's `tmdb_type` to distinguish mixed results.

## Episode groups and explicit episodes

| `info` | Parameters | Output |
| :--- | :--- | :--- |
| `episode_groups` | `tmdb_type=tv`, show `tmdb_id` | Group folders; their paths open `episode_group_seasons`. |
| `episode_group_seasons` | Show `tmdb_id`, `group_id` | Season folders within the selected TMDb episode group. |
| `episode_group_season_episodes` | Show `tmdb_id`, `group_id`, `season_group_id` | Episodes in the selected group season. |
| `anticipated_episodes` | `tmdb_type=tv`, show `tmdb_id`; optional `limit` | Anticipated episodes for that show. |
| `specified_episodes` | `tmdb_type=tv`, show `tmdb_id`, `episodes` | Explicit episodes in the supplied order. Format `episodes=1x1/1x2/2x1`. |

Group lists do not paginate. Group and group-season IDs are opaque IDs from the returned folder paths, not season numbers. Group-season entries expose `group_season`, `totalepisodes`, `airedepisodes`, and `watchedepisodes`. Group episodes expose `group_season` and `group_episode`; their normal `Season` and `Episode` labels and `season`/`episode` callback parameters retain canonical TMDb numbering. Playback callbacks also carry `virtual_season` and `virtual_episode`; see [player episode numbering](Player-Function#episode-numbering).

```text
plugin://plugin.video.themoviedb.helper/?info=episode_groups&tmdb_type=tv&tmdb_id=48891
plugin://plugin.video.themoviedb.helper/?info=specified_episodes&tmdb_type=tv&tmdb_id=48891&episodes=1x1/1x2/2x1
```

## Browse indexes and random selections

| `info` | `tmdb_type` | Output |
| :--- | :--- | :--- |
| `genres`, `watch_providers` | `movie` or `tv` | Genre or watch-service folders that open matching Discover queries. |
| `all_studios`, `all_keywords` | `movie` | Studio or keyword folders. |
| `all_networks` | `tv` | Network folders. |
| `all_collections` | `collection` | Movie collection folders. |
| `all_movies`, `all_tvshows` | `movie`, `tv` respectively | Title entries from the exported TMDb index. |
| `random_genres`, `random_providers` | `movie` or `tv` | Discover results for one randomly chosen genre or watch service. |
| `random_keywords`, `random_studios` | `movie` | Discover results for one randomly chosen keyword or studio. |
| `random_networks` | `tv` | Discover results for one randomly chosen network. |

The exported-index lists accept `page=1` and an explicit `limit`. Studios, keywords, and networks default to 250 entries; collections, movies, and TV shows default to 20. The genre and watch-service menus are not paginated. Random routes choose a seed from their corresponding index, not a uniformly random movie or show. The chosen seed determines the list title and Discover constraints; another request may select a different seed.

## Additional Trakt list endpoints

These routes extend the [Trakt list reference](Lists-Trakt). They use normal plugin parameters rather than `RunScript` commands. Account-only lists require stored Trakt authorization.

| `info` | Parameters | Output |
| :--- | :--- | :--- |
| `trakt_favorites` | `tmdb_type=movie` or `tv`; optional `page`, sorting | Account favourites. |
| `trakt_mostviewers` | `tmdb_type=movie` or `tv`; optional `page` | Titles watched by the most viewers this week. Distinct from most-played totals. |
| `trakt_searchlists` | `query`, `tmdb_type=both`; optional `page` | List folders matching a name query. Omitting the query opens input. |
| `trakt_userslists` | `user_slug`, `tmdb_type=both`; optional `page` | Public list folders belonging to that user. |
| `trakt_inlists` | `tmdb_type=movie` or `tv`, `tmdb_id`; optional `page`, `sort_by` (default `popular`) | Personal lists containing the item. |
| `trakt_related` | `tmdb_type=movie` or `tv`, `tmdb_id`; optional `page` | Related titles from Trakt. |
| `trakt_comments` | `tmdb_type=movie` or `tv`, `tmdb_id`; optional `page`, `sort_by` (default `newest`) | Comment entries, not playable media. |
| `trakt_watchers` | `tmdb_type=movie` or `tv`, `tmdb_id`; optional `page` | Entries for users currently watching, not playable media. |
| `trakt_moviecalendar`, `trakt_dvdcalendar` | `startdate`, `days`; optional `user=false` | Movie release or DVD calendar results. Defaults to the account calendar; `user=false` selects all releases. Date offsets follow the [calendar contract](Lists-Next-Aired-Calendar). |
| `trakt_random_trending`, `trakt_random_popular`, `trakt_random_mostplayed`, `trakt_random_mostviewers`, `trakt_random_anticipated` | `tmdb_type=movie`, `tv`, or `both`; optional `page`, `length` | Random sample of the corresponding result list. No next-page entry; mixed mode samples from movie and TV results. |
| `trakt_random_trendinglists`, `trakt_random_popularlists`, `trakt_random_likedlists`, `trakt_random_mylists` | `tmdb_type=both` | Contents of one randomly selected list from the named list directory. Liked and owned list selection require authorization. |

The random title routes sample from a bounded retrieved result set, not all remote titles. Random-list routes choose a list folder and follow its supplied list parameters. Legacy `random_*` Trakt aliases redirect to the corresponding `trakt_random_*` routes.

## Additional MDbList endpoints

| `info` | Parameters | Output |
| :--- | :--- | :--- |
| `mdblist_likedlists`, `mdblist_curatedlists` | Optional `tmdb_type` (default `both`), `page` | Liked or curated list folders. |
| `mdblist_officiallists` | `tmdb_type=movie` or `tv`; optional `page` | Official list folders. |
| `mdblist_officiallist` | Required `list_id`; optional `tmdb_type` (default `both`), `genre`, `sort_by`, `sort_how`, `page` | Titles in the selected official list. |
| `mdblist_streamingcharts` | `tmdb_type=movie` or `tv` | Chart-period folders. No pagination. |
| `mdblist_streamingchart` | `tmdb_type=movie` or `tv`; optional `rank=1`, `7`, or `30`, `page` | Streaming chart titles for the chosen period; invalid or omitted `rank` uses `1`. |

Follow folder paths to preserve list IDs and chart-period parameters. See [MDbList lists](Lists-MDbList) for the other routes and saved-JSON format.

## TMDb account lists

These endpoints read the signed-in TMDb account directly. They return empty results when no stored account authorization is available; loading a list does not start sign-in. They are independent of the selected sync source.

| `info` | Parameters | Output |
| :--- | :--- | :--- |
| `tmdb_recommendations` | `tmdb_type=movie` or `tv`, optional `page` | Account recommendations. |
| `tmdb_favorites` | `tmdb_type=movie` or `tv`, optional `page` | Favourites, newest first. |
| `tmdb_rated` | `tmdb_type=movie` or `tv`, optional `page` | Rated items, newest first. |
| `tmdb_lists` | `tmdb_type=both`; optional `page` | Account custom-list folders, with a combined Watchlist folder on page 1. |
| `tmdb_list` | `list_id`, `tmdb_type=both`; optional `page` | Contents of a TMDb custom list. |
| `tmdb_v4_watchlist` | `tmdb_type=movie`, `tv`, or `both`; optional `page` | Direct account watchlist. `both` combines movies followed by TV shows, preserving newest-first order within each type. |

The older `tmdb_v4_recommendations`, `tmdb_v4_favorites`, `tmdb_v4_rated`, `tmdb_v4_lists`, and `tmdb_v4_list` routes redirect to the corresponding routes above.

## Additional service list endpoints

These are plugin URL contracts, not script commands. Their service module must be available and authorized as required by that service.

| `info` | Parameters | Output |
| :--- | :--- | :--- |
| `tvdb_awards` | None | Award folders. |
| `tvdb_award_categories` | Award `tvdb_id` | Award-category folders. |
| `tvdb_award_category` | Category `tvdb_id`; optional `page` | Nominee movie/show items, ordered by year descending. |
| `tvdb_genres` | `tmdb_type=movie` or `tv` | Genre folders. |
| `tvdb_genre` | Genre `tvdb_id`, `tmdb_type=movie` or `tv`; optional `page` | Titles in the genre. |
| `gemini_recommendations` | `query` | Movie/show recommendations, with a `reason` property on each item. No pagination; omitting `query` prompts for input. |

For TVDb folders, pass the returned `tvdb_id` unchanged; award, category, and genre IDs have different meanings. Follow folder callbacks to retain the relevant type and ID.
