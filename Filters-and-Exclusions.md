
## Optional Parameters for ALL Lists  
Only include items that have the specified key that matches the specified value.  
`&amp;filter_key=KEY&amp;filter_value=VALUE`  

Exclude all items that have the specified key that matches the specified value.  
`&amp;exclude_key=KEY&amp;exclude_value=VALUE`  

Example:
`plugin://plugin.video.themoviedb.helper/?info=crew_in_movies&amp;type=person&amp;filter_key=job&amp;filter_value=Director&amp;query=$INFO[ListItem.Director]&amp;exclude_key=title&amp;exclude_value=$INFO[ListItem.Title]`  
This plugin path will get all movies were the Director was a crew member and their job was director. The currently selected movie will be excluded from the list.

