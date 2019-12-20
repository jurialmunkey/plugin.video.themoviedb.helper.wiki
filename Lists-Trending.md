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


## Optional Exclusion and Filter Params  
| Param | Description |
| :--- | :--- |
| `&amp;filter_key=KEY&amp;filter_value=VALUE` | Only include items that have the specified key that matches the specified value. |
| `&amp;exclude_key=KEY&amp;exclude_value=VALUE` | Exclude all items that have the specified key that matches the specified value. |
