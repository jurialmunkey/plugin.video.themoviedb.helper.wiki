## Detailed Item  
`plugin://plugin.video.themoviedb.helper/?info=details&amp;type=movie&amp;query=$INFO[ListItem.Title]`  

Provides additional details about a specific item.
Require `&amp;type=` parameter to be specified. Type can be `movie` `tv` or `person`

An additional parameter is required to specify the item that the list will be based upon:  
`&amp;query=$INFO[ListItem.Title]`  
`&amp;imdb_id=$INFO[ListItem.IMDBNumber]`  
`&amp;tmdb_id=$INFO[ListItem.Property(tmdb_id)]`  

Skinners can also specify the optional `&amp;year=` parameter to get more precise results when using `&amp;query=`. However, it is recommended to use tmdb_id or IMDBNumber where possible.


**InfoLabels**  
`ListItem.Title`  
`ListItem.Plot`   
`ListItem.Genre`   
`ListItem.Studio`   
`ListItem.MPAA`   
`ListItem.Country`   
`ListItem.Year`   
`ListItem.Premiered`  
`ListItem.Rating`  
`ListItem.Duration`  

**ListItem.Property(property)**  
`ListItem.Property(tmdb_id)`  
`ListItem.Property(Genre.X.Name)`  
`ListItem.Property(Genre.X.ID)`  
`ListItem.Property(Studio.X.Name)`  
`ListItem.Property(Studio.X.ID)`  
`ListItem.Property(Country.X.Name)`  
`ListItem.Property(Country.X.ID)`
`ListItem.Property(Language.X.Name)`  
`ListItem.Property(birthday)`  
`ListItem.Property(deathday)`  
`ListItem.Property(aliases)`  
`ListItem.Property(role)`  
`ListItem.Property(born)`  
`ListItem.Property(budget)`  
`ListItem.Property(revenue)`  

**Additional Properties if OMDb api key specified**  
`ListItem.Property(awards)`  
`ListItem.Property(metacritic_rating)`  
`ListItem.Property(imdb_rating)`  
`ListItem.Property(imdb_votes)`  
`ListItem.Property(rottentomatoes_rating)`  
`ListItem.Property(rottentomatoes_image)`  
`ListItem.Property(rottentomatoes_consensus)`  
`ListItem.Property(rottentomatoes_reviewtotal)`  
`ListItem.Property(rottentomatoes_reviewsfresh)`  
`ListItem.Property(rottentomatoes_reviewsrotten)`  
`ListItem.Property(rottentomatoes_usermeter)`  
`ListItem.Property(rottentomatoes_userreviews)`  