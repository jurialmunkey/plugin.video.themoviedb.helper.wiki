## Discover

| Example | `plugin://plugin.video.themoviedb.helper?info=discover&amp;type=movie&amp;with_cast=$INFO[ListItem.Label]` |
| :--- | :--- |

## Available Parameters
Discover allows for complex searches using the following parameters

| Param | Description |
| :--- | :--- |
| `&amp;type=` | Type of item. Required! Must be `movie` or `tv` |
| `&amp;with_cast=` | Includes items that have one of the specified people as a cast member |
| `&amp;with_crew=` | Includes items that have one of the specified people as a crew member |
| `&amp;with_people=` | Includes items that have one of the specified people as a cast or crew member |
| `&amp;with_companies=` | Includes items from a matching movie studio  |
| `&amp;with_genres=` | Includes items with a matching genre |
| `&amp;without_genres=` | Excludes items with a matching genre |
| `&amp;with_id=True` | By default discover will translate names into TMDb IDs for you. However, if the TMDb ID is already available, you can pass IDs instead by setting the with_id param to True |
| `&amp;with_separator=OR`  | By default, if multiple values separated by a slash "/" are passed as params, discover will only return items matching ALL those values. To instead return items matching ANY of those values, change with_separator to OR |
| `&amp;with_separator=AND`  | Default behaviour |
| `&amp;with_separator=NONE`  | Only match with the first value in list of separated values |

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

