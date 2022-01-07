## Additional Params
TMDbHelper provides some additional params for use with widgets. All below params are set to False by default. Only include the param if you wish to set it to True. 


| Param | Description |
| :--- | :--- |
| `&amp;widget=true` | Overrides the user's TMDbHelper onclick setting if "browse" and forces it to be "play". This param is automatically appended if the widget was added via skinshortcuts dialog in skin settings. Applies any "widget" based TMDbHelper user settings |
| `&amp;nextpage=true` | Displays the "Next Page" item at the end of lists with a next page |
| `&amp;fanarttv=true` | Gets additional artwork from FanartTV. Used if you required additional artwork for a widget in video info dialog. Set to `false` to override user's settings and prevent unneeded additional artwork lookups |
| `&amp;cacheonly=true` | Prevents additional TMDb details and FanartTV artwork lookups for items unless cached. Recommended to use for speed on widgets where only basic info is needed (i.e. poster, fanart, title, year). (v4.4.57+) |