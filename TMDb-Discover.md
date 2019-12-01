## Discover  
More complex searching for items of a specific type that much several parameters:  
`plugin://plugin.video.themoviedb.helper?info=discover&amp;type=movie&amp;with_cast=$INFO[ListItem.Label]`  

Types: `movie` `tv` 

Optional Parameters:  
`&amp;with_cast=`  Includes items that have one of the specified people as a cast member  
`&amp;with_crew=`  Includes items that have one of the specified people as a crew member  
`&amp;with_people=`  Includes items that have one of the specified people as a cast or crew member  
`&amp;with_companies=`  Includes items from a matching movie studio   
`&amp;with_genres=`  Includes items with a matching genre  
`&amp;without_genres=`  Excludes items with a matching genre  


Discover will lookup the TMDb IDs for the values in with_genres/with_companies etc. If the TMDb ID is already available, it can be used instead by specifying the with_id parameter:  
`&amp;with_id=True`  

The default discover behaviour is to provide items matching ALL of the values in with_genres/with_companies etc.To retrieve items that match ANY values, change the with_separator to OR:  
`&amp;with_separator=OR`  

If you need to include the with_separator params, you can still get the default behaviour of retrieve items that match ALL values by changing the with_separator to AND:  
`&amp;with_separator=AND`  

If multiple values are separated by a "/" but only the first matching value is desired, then change the with_separator to NONE:  
`&amp;with_separator=NONE`  