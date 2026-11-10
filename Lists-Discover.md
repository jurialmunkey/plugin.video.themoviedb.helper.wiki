## Discover

`info=discover` returns movie or TV results for a TMDb Discover query. Pass `tmdb_type=movie` or `tmdb_type=tv`. Results use normal item enrichment and pagination; see [additional parameters](Lists-Additional-Params).

```text
plugin://plugin.video.themoviedb.helper/?info=discover&tmdb_type=movie&with_genres=Action / Adventure&with_separator=OR
```

Use `&amp;` inside XML and URL-encode query values when constructing a URL. The tables below describe TMDbHelper's translation layer and the fields exposed by its Discover builder; arbitrary upstream fields are passed through rather than validated locally.

## Names, IDs, and multiple values

| Parameter | Contract |
| :--- | :--- |
| `with_id=True` | Treat translated filter values as IDs instead of resolving names. Omit this parameter when passing names. |
| `with_separator=AND` | For filters using the user-selected separator, require all supplied values. This is the default. |
| `with_separator=OR` | For those filters, match any supplied value. |
| `with_separator=NONE` | Keep only the first supplied value. |

The input separator is a slash with spaces on both sides: `Action / Adventure`. The translation layer turns these into the appropriate comma or pipe separated ID query. `with_separator` is not a global separator for all upstream fields.

| Filter | Input without `with_id` | Separator behavior |
| :--- | :--- | :--- |
| `with_genres`, `without_genres` | Genre names in the configured language | User-selected AND/OR/NONE. |
| `with_keywords`, `without_keywords` | Keyword names | User-selected AND/OR/NONE. |
| `with_cast`, `with_crew`, `with_people` | Person names | User-selected AND/OR/NONE; builder exposes these for movies. |
| `with_companies` | Company name | First value only. |
| `with_networks` | Network IDs | OR; TV builder field. Network names are not resolved by this translation layer. |
| `with_watch_providers` | Watch-service IDs | OR. Service names are not resolved by this translation layer. |
| `with_release_type` | Numeric release-type IDs | OR; movie builder field. |

```text
plugin://plugin.video.themoviedb.helper/?info=discover&tmdb_type=movie&with_id=True&with_genres=28 / 12&with_separator=OR&sort_by=vote_count.desc
```

## Query fields

The media-type column follows which fields the built-in builder offers. Direct URLs are forwarded to TMDb; use fields appropriate to the requested media type.

| Parameters | Builder media type | Values and meaning |
| :--- | :--- | :--- |
| `sort_by` | Both | Upstream sort field and direction, such as `popularity.desc` or `vote_count.desc`. This sorts the query results, not the Kodi container locally. |
| `with_genres`, `without_genres` | Both | Include/exclude genres; names or IDs as above. |
| `with_keywords`, `without_keywords` | Both | Include/exclude keywords; names or IDs as above. |
| `with_companies` | Both | Production company name or ID. |
| `with_cast`, `with_crew`, `with_people` | Movie | People credited as cast, crew, or either. |
| `with_networks` | TV | Network IDs. |
| `watch_region` | Both | Two-letter country code used with watch-service and monetization filters, for example `AU`. |
| `with_watch_providers` | Both | Watch-service IDs for the selected `watch_region`. |
| `with_watch_monetization_types` | Both | `flatrate`, `free`, `ads`, `rent`, `buy`; this is passed through, so use upstream separators for multiple values. |
| `region` | Movie | Two-letter release-region code. Distinct from `watch_region`. |
| `with_release_type` | Movie | `1` premiere, `2` limited theatrical, `3` theatrical, `4` digital, `5` physical, `6` TV. |
| `primary_release_year` | Movie | Four-digit primary release year. |
| `first_air_date_year` | TV | Four-digit first-air year. |
| `primary_release_date.gte`, `primary_release_date.lte` | Movie | Inclusive primary-release date boundaries. |
| `release_date.gte`, `release_date.lte` | Movie | Inclusive release-date boundaries, combined with release-region/type filters where required. |
| `first_air_date.gte`, `first_air_date.lte` | TV | Inclusive first-air date boundaries. |
| `air_date.gte`, `air_date.lte` | TV | Inclusive episode air-date boundaries. |
| `timezone` | TV | Timezone name for air-date queries, for example `Australia/Sydney`. |
| `with_type` | TV | `0` documentary, `1` news, `2` miniseries, `3` reality, `4` scripted, `5` talk show, `6` video. |
| `with_status` | TV | `0` returning series, `1` planned, `2` in production, `3` ended, `4` cancelled, `5` pilot. |
| `with_origin_country` | Movie | Country code. |
| `with_original_language` | Both | Original-language code, for example `ja`. |
| `certification_country` | Movie | Country whose certification scheme is used. |
| `certification`, `certification.gte`, `certification.lte` | Movie | Certification or inclusive certification bounds in that country's scheme. |
| `vote_average.gte`, `vote_average.lte` | Both | Rating boundaries on a 0-10 scale. |
| `vote_count.gte`, `vote_count.lte` | Both | Vote-count boundaries. |
| `with_runtime.gte`, `with_runtime.lte` | Both | Runtime boundaries in minutes. |

The builder's rating and runtime controls generate `.gte`/`.lte` fields; `vote_average` and `with_runtime` alone are not their emitted query keys. There are no TMDbHelper-side defaults for omitted upstream filters.

Common sort fields are `popularity`, `vote_average`, `vote_count`, and movie `revenue`/`primary_release_date` or TV `first_air_date`. Append `.asc` or `.desc`. Movie title fields include `title` and `original_title`; TV uses `name` and `original_name`.

## Relative dates

All eight date-boundary fields above accept a literal `YYYY-MM-DD` or a relative code. `t` means today, `t-30` means 30 days before today, and `t+7` means seven days after today. Conversion uses the local date when the query is prepared. Encode a literal plus as `%2B` in the plugin URL so it is not decoded as a space.

```text
plugin://plugin.video.themoviedb.helper/?info=discover&tmdb_type=movie&release_date.gte=t-30&release_date.lte=t&sort_by=popularity.desc
plugin://plugin.video.themoviedb.helper/?info=discover&tmdb_type=tv&air_date.gte=t&air_date.lte=t%2B7&timezone=Australia/Sydney
```

## Builder and saved queries

| Endpoint | Parameters | Behavior |
| :--- | :--- | :--- |
| `dir_discover` | None required | Return the current query's search/edit/clear controls and saved-query nodes. |
| `user_discover` | `tmdb_type=movie` or `tv`, optional query fields | Open the interactive builder, preloaded with supplied values. The builder works with IDs, so pass IDs for translated filters when preloading. |
| `user_discover&method=save` | None required | Prompt for a name and save the current query as a node. |
| `user_discover&method=clear` | None required | Clear the current query's window properties; saved nodes remain. |
| `user_discover&method=delete` | None required | Delete the saved Discover node file. This removes all entries stored in that file. |

Builder actions return the Discover menu after performing their action. `update_listing=true` asks Kodi to replace the current listing. These interactive endpoints are different from the noninteractive `discover` result URL.

Current-query output uses Home-window properties:

| Property | Value |
| :--- | :--- |
| `TMDbHelper.UserDiscover.FolderPath` | Complete Discover plugin URL. |
| `TMDbHelper.UserDiscover.FolderPath.name` | Generated query label. |
| `TMDbHelper.UserDiscover.FolderPath.paramstring` | Query fields without the plugin URL prefix. |
| `TMDbHelper.UserDiscover.FolderPath.reload` | Change marker for refreshing consumers. |

Saved queries are normal nodes in `special://profile/addon_data/plugin.video.themoviedb.helper/nodes/TMDb Discover.json`. Consume their saved paths directly; see [Node Customisation](Node-Customisation).
