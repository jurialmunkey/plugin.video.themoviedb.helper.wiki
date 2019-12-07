## Service Monitor

TMDbHelper provides a ListItem service monitor that provides details about the current item from online APIs. By default, the service monitor will be in an idle state. To use the service monitor, enable the skin setting `TMDbHelper.Service` in your skin.

| Command | Description |
| :--- | :--- |
| Skin.SetBool(TMDbHelper.Service) | Set service monitor to ACTIVE state |
| Skin.Reset(TMDbHelper.Service) | Set service monitor to IDLE state |
| Skin.ToggleSetting(TMDbHelper.Service) | Toggle state |


## Properties returned

TMDbHelper Service Monitor returns the properties of the detailed item as a home window property.

`$INFO[Window(Home).Property(TMDbHelper.ListItem.Label)]`

| Property | Description |
| :--- | :--- |
| TMDbHelper.ListItem.Label | Label |
| TMDbHelper.ListItem.Icon | Icon |
| TMDbHelper.ListItem.Poster | Poster Image |
| TMDbHelper.ListItem.Thumb | Episode Thumb |
| TMDbHelper.ListItem.Fanart | Fanart |
| TMDbHelper.ListItem.Cast | Cast list |
| TMDbHelper.ListItem.Title | Title |
| TMDbHelper.ListItem.OriginalTitle | Original Language Title |
| TMDbHelper.ListItem.TvShowTitle | Title of Tv Show |
| TMDbHelper.ListItem.Plot | Plot |
| TMDbHelper.ListItem.Rating | Average TMDb rating |
| TMDbHelper.ListItem.Votes | Number of votes on TMDb |
| TMDbHelper.ListItem.Premiered | YYYY-MM-DD for Movie Release Date, Episode Air Date, TvShow First Aired Date |
| TMDbHelper.ListItem.Year | YYYY only of ListItem.Premiered |
| TMDbHelper.ListItem.IMDbNumber | IMDb ID |
| TMDbHelper.ListItem.Tagline | Movie Tagline |
| TMDbHelper.ListItem.Status | Airing Status of TvShow - Continuing, Ended, Airing |
| TMDbHelper.ListItem.Episode | Episode number or TvShow total number of episodes |
| TMDbHelper.ListItem.Season | Season number or TvShow total number of seasons |
| TMDbHelper.ListItem.Duration | Runtime |
| TMDbHelper.ListItem.Set | Name of collection movie belongs to |
| TMDbHelper.ListItem.Studio | List of studios or networks |
| TMDbHelper.ListItem.Country | Production or origin country |
| TMDbHelper.ListItem.MPAA | Parental guidance rating |
| TMDbHelper.ListItem.Writer | List of writers |
| TMDbHelper.ListItem.Director | List of directors |
| TMDbHelper.ListItem.Genre | List of genres |
| TMDbHelper.ListItem.TMDb_ID | TMDb ID |
| TMDbHelper.ListItem.IMDb_ID | IMDb ID |
| TMDbHelper.ListItem.TVDb_ID | TVDb ID |
| TMDbHelper.ListItem.Biography | Biography of person |
| TMDbHelper.ListItem.Age | Age of person |
| TMDbHelper.ListItem.Birthday | Date of person's birth |
| TMDbHelper.ListItem.Deathday | Date of person's death |
| TMDbHelper.ListItem.Aliases | Other names the person is known by |
| TMDbHelper.ListItem.Character | Character person plays |
| TMDbHelper.ListItem.Department | Department person works in |
| TMDbHelper.ListItem.Job | Job person has |
| TMDbHelper.ListItem.Role | Character, job, or department |
| TMDbHelper.ListItem.Born | Place person was born |
| TMDbHelper.ListItem.Last_Aired | Date of last aired episode |
| TMDbHelper.ListItem.Last_Aired.Episode | Episode number of last aired episode |
| TMDbHelper.ListItem.Last_Aired.Name |  Name of last aired episode |
| TMDbHelper.ListItem.Last_Aired.Tmdb_Id | TMDb ID of last aired episode |
| TMDbHelper.ListItem.Last_Aired.Plot | Plot of last aired episode |
| TMDbHelper.ListItem.Last_Aired.Season | Season number of last aired episode |
| TMDbHelper.ListItem.Last_Aired.Rating | TMDb average rating of last aired episode |
| TMDbHelper.ListItem.Last_Aired.Votes | TMDb number of votes of last aired episode |
| TMDbHelper.ListItem.Last_Aired.Thumb | Thumbnail of last aired episode |
| TMDbHelper.ListItem.Next_Aired | Date of next aired episode |
| TMDbHelper.ListItem.Next_Aired.Episode | Episode number of next aired episode |
| TMDbHelper.ListItem.Next_Aired.Name |  Name of next aired episode |
| TMDbHelper.ListItem.Next_Aired.TMDb_ID | TMDb ID of next aired episode |
| TMDbHelper.ListItem.Next_Aired.Plot | Plot of next aired episode |
| TMDbHelper.ListItem.Next_Aired.Season | Season number of next aired episode |
| TMDbHelper.ListItem.Next_Aired.Thumb | Thumbnail of next aired episode |
| TMDbHelper.ListItem.Creator | List of tvshow creators |
| TMDbHelper.ListItem.Creator.X.Name | Name of creator at number X |
| TMDbHelper.ListItem.Creator.X.TMDb_ID | TMDb ID of creator at number X |
| TMDbHelper.ListItem.Genre.X.Name | Name of genre at number X |
| TMDbHelper.ListItem.Genre.X.TMDb_ID | TMDb ID of genre at number X |
| TMDbHelper.ListItem.Studio.X.Name | Name of studio at number X |
| TMDbHelper.ListItem.Studio.X.TMDb_ID | TMDb ID of studio at number X |
| TMDbHelper.ListItem.Country.X.Name | Name of country at number X |
| TMDbHelper.ListItem.Country.X.TMDb_ID | TMDb ID of country at number X |
| TMDbHelper.ListItem.Language.X.Name | Name of language at number X |
| TMDbHelper.ListItem.Language.X.ISO | ISO code of language at number X |
| TMDbHelper.ListItem.Known_For | Titles person is known for |
| TMDbHelper.ListItem.Known_For.X.Title | Title at number X person is known for |
| TMDbHelper.ListItem.Known_For.X.TMDb_ID | TMDB ID of title at number X person is known for |
| TMDbHelper.ListItem.Known_For.X.Rating | Average rating of title at number X person is known for |
| TMDbHelper.ListItem.Known_For.X.TMDb_Type | Type of item the title at number X person is known for |
| TMDbHelper.ListItem.Budget | Comma separated dollar value of budget |
| TMDbHelper.ListItem.Revenue | Comma separated dollar value of total revenue |
| TMDbHelper.ListItem.Set.TMDb_ID | TMDb ID of collection movie belongs to |
| TMDbHelper.ListItem.Set.Name | Name of collection movie belongs to |
| TMDbHelper.ListItem.Set.Poster | Poster of collection movie belongs to |
| TMDbHelper.ListItem.Set.Fanart | Fanart of collection movie belongs to |
| TMDbHelper.ListItem.Awards | Awards (OMDb) |
| TMDbHelper.ListItem.Metacritic_Rating | Metacritic rating (OMDb) |
| TMDbHelper.ListItem.IMDb_Rating | IMDb average rating (OMDb) |
| TMDbHelper.ListItem.IMDb_Votes | Number of votes on IMDb (OMDb) |
| TMDbHelper.ListItem.RottenTomatoes_Rating | Rotten Tomatoes Rating (OMDb) |
| TMDbHelper.ListItem.RottenTomatoes_Image | Rotten Tomatoes Rotten/Fresh Image Boolean (OMDb) |
| TMDbHelper.ListItem.RottenTomatoes_ReviewsTotal | Rotten Tomatoes Number of Reviews (OMDb) |
| TMDbHelper.ListItem.RottenTomatoes_ReviewsFresh | Rotten Tomatoes Number of Fresh Reviews (OMDb) |
| TMDbHelper.ListItem.RottenTomatoes_ReviewsRotten | Rotten Tomatoes Number of Rotten Reviews (OMDb) |
| TMDbHelper.ListItem.RottenTomatoes_Consensus | Rotten Tomatoes Critics' Consensus (OMDb) |
| TMDbHelper.ListItem.RottenTomatoes_UserMeter | Rotten Tomatoes Average User Rating (OMDb) |
| TMDbHelper.ListItem.RottenTomatoes_UserReviews | Rotten Tomatoes Number of User Reviews (OMDb) |



