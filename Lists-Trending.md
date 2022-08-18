## Default Lists  
These lists are taken from TMDb and are based upon trends such as recent releases or popularity. Only a type param is required.

| Name | Path | Types |
| :--- | :--- | :--- |
| Popular | `plugin://plugin.video.themoviedb.helper?info=popular&amp;type=movie`| `movie` `tv` `person` |
| Top Rated | `plugin://plugin.video.themoviedb.helper?info=top_rated&amp;type=movie` | `movie` `tv` |
| Upcoming | `plugin://plugin.video.themoviedb.helper?info=upcoming&amp;type=movie` | `movie` |
| Airing Today | `plugin://plugin.video.themoviedb.helper?info=airing_today&amp;type=tv` | `tv` |
| In Theatres | `plugin://plugin.video.themoviedb.helper?info=now_playing&amp;type=movie` | `movie` |
| Currently Airing | `plugin://plugin.video.themoviedb.helper?info=on_the_air&amp;type=tv` | `tv` |
| Trending Today | `plugin://plugin.video.themoviedb.helper?info=trending_day&amp;type=movie` | `movie` `tv` `person` |
| Trending This Week | `plugin://plugin.video.themoviedb.helper?info=trending_week&amp;type=movie` | `movie` `tv` `person` |
| Highest Revenue | `plugin://plugin.video.themoviedb.helper?info=revenue_movies&amp;type=movie` | `movie` |
| Most Voted | `plugin://plugin.video.themoviedb.helper?info=most_voted&amp;type=movie` | `movie` `tv` |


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
