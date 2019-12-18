## Player Function
| Type | Path |
| :--- | :--- |
| Movie | `RunPlugin(plugin://plugin.video.themoviedb.helper?info=play&amp;tmdb_id=$INFO[ListItem.Property(tmdb_id)]&amp;type=movie)` |
| Episode | `RunPlugin(plugin://plugin.video.themoviedb.helper?info=play&amp;tmdb_id=$INFO[ListItem.Property(tmdb_id)]&amp;type=episode&amp;season=$INFO[ListItem.Season]&amp;episode=$INFO[ListItem.Episode])` 

The player function will automatically play the local file if found in the library. If the item is not found, the plugin will display a pop-up dialog for the user to select from a list of external players.

## Player Files
Put user created player files in `userdata/addon_data/plugin.video.themoviedb.helper/players/`

For an example player, see the default [Netflix Player](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/blob/master/resources/players/netflix.json) 

| Key | Description |
| :--- | :--- |
| name | label in the pop-up select dialog |
| plugin | plugin ID which is used to check if addon is installed.  |
| search_movie | movie plugin url passed to `ActivateWindow(videos, url, return)` |
| search_episode | episode plugin url passed to `ActivateWindow(videos, url, return)` |
| play_movie | movie plugin url passed to `RunPlugin(url)` |
| play_episode | episode plugin url passed to `RunPlugin(url)` |

Use play_movie/episode if the url will directly play the item (will display as "Play with NAME").
Use search_movie/episode if the url will open a search folder of items (will display as "Search NAME").

## Available Keys
Curly brace {keys} are used to format the url with the appropriate info.

| Key | Info |
| :--- | :--- |
| {id} | `tmdb id` `tvdb id` |
| {tmdb} | `tmdb id` |
| {imdb} | `imdb id` |
| {tvdb} | `tvdb id` |
| {trakt} | `trakt number id` |
| {slug} | `trakt slug id` |
| {name} | `title (year)` `title S01E01` |
| {year} | `year only` |
| {season} | `season number` |
| {episode} | `episode number` |
| {premiered} | `premiered date YYYY-MM-DD` |
| {released} | `release data YYYY-MM-DD` |
| {showname} | `tvshow title` |
| {clearname} | `title` `tvshow title` |
| {thumbnail} | `thumb image` |
| {poster} | `poster image` |
| {fanart} | `fanart image` |
| {title} | `episode title` |
| {epid} | `tvdb episode id` |
| {epimdb} | `imdb episode id` |
| {eptmdb} | `tmdb episode id` |
| {eptrakt} | `trakt episode id` |
| {now} | `current timestamp` |



## Special Suffixes
These special suffixes will replaces spaces in the value of a key with a special character

| Key | Description |
| :--- | :--- |
| {KEY_+} | replaces spaces with `+` |
| {KEY_-} | replaces spaces with `-` |
| {KEY_escaped} | replaces spaces with `%2520` |
| {KEY_escaped+} | replaces spaces with `%252B` |