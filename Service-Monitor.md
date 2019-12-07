## Service Monitor

TMDbHelper provides a ListItem service monitor that provides details about the current item from online APIs. By default, the service monitor will be in an idle state. To use the service monitor, enable the skin setting `TMDbHelper.Service` in your skin.

| Command | Description |
| :--- | :--- |
| Skin.SetBool(TMDbHelper.Service) | Set service monitor to ACTIVE state |
| Skin.Reset(TMDbHelper.Service) | Set service monitor to IDLE state |
| Skin.ToggleSetting(TMDbHelper.Service) | Toggle state |


## Properties returned

TMDbHelper Service Monitor returns the properties of the detailed item.

| Property | Description |
| :--- | :--- |
| Window(Home).Property(TMDbHelper.ListItem.Label) | Label |
| Window(Home).Property(TMDbHelper.ListItem.Icon) | Icon |
| Window(Home).Property(TMDbHelper.ListItem.Poster) | Poster Image |
| Window(Home).Property(TMDbHelper.ListItem.Thumb) | Episode Thumb |
| Window(Home).Property(TMDbHelper.ListItem.Fanart) | Fanart |
| Window(Home).Property(TMDbHelper.ListItem.Cast) | Cast list |
| Window(Home).Property(TMDbHelper.ListItem.Title) | Title |
| Window(Home).Property(TMDbHelper.ListItem.OriginalTitle) | Original Language Title |
| Window(Home).Property(TMDbHelper.ListItem.TvShowTitle) | Title of Tv Show |
| Window(Home).Property(TMDbHelper.ListItem.Plot) | Plot |
| Window(Home).Property(TMDbHelper.ListItem.Rating) | Average TMDb rating |
| Window(Home).Property(TMDbHelper.ListItem.Votes) | Number of votes on TMDb |
| Window(Home).Property(TMDbHelper.ListItem.Premiered) | YYYY-MM-DD for Movie Release Date, Episode Air Date, TvShow First Aired Date |
| Window(Home).Property(TMDbHelper.ListItem.Year) | YYYY only of ListItem.Premiered |
| Window(Home).Property(TMDbHelper.ListItem.IMDbNumber) | IMDb ID |
| Window(Home).Property(TMDbHelper.ListItem.Tagline) | Movie Tagline |
| Window(Home).Property(TMDbHelper.ListItem.Status) | Airing Status of TvShow - Continuing, Ended, Airing |
| Window(Home).Property(TMDbHelper.ListItem.Episode) | Episode number or TvShow total number of episodes |
| Window(Home).Property(TMDbHelper.ListItem.Season) | Season number or TvShow total number of seasons |
| Window(Home).Property(TMDbHelper.ListItem.Duration) | Runtime |
| Window(Home).Property(TMDbHelper.ListItem.Set) | Name of collection movie belongs to |
| Window(Home).Property(TMDbHelper.ListItem.Studio) | List of studios or networks |
| Window(Home).Property(TMDbHelper.ListItem.Country) | Production or origin country |
| Window(Home).Property(TMDbHelper.ListItem.MPAA) | Parental guidance rating |
| Window(Home).Property(TMDbHelper.ListItem.Writer) | List of writers |
| Window(Home).Property(TMDbHelper.ListItem.Director) | List of directors |
| Window(Home).Property(TMDbHelper.ListItem.Genre) | List of genres |
| Window(Home).Property(TMDbHelper.ListItem.TMDb_ID) | TMDb ID |
| Window(Home).Property(TMDbHelper.ListItem.IMDb_ID) | IMDb ID |
| Window(Home).Property(TMDbHelper.ListItem.TVDb_ID) | TVDb ID |
| Window(Home).Property(TMDbHelper.ListItem.Biography) | Biography of person |
| Window(Home).Property(TMDbHelper.ListItem.Age) | Age of person |
| Window(Home).Property(TMDbHelper.ListItem.Birthday) | Date of person's birth |
| Window(Home).Property(TMDbHelper.ListItem.Deathday) | Date of person's death |
| Window(Home).Property(TMDbHelper.ListItem.Aliases) | Other names the person is known by |
| Window(Home).Property(TMDbHelper.ListItem.Character) | Character person plays |
| Window(Home).Property(TMDbHelper.ListItem.Department) | Department person works in |
| Window(Home).Property(TMDbHelper.ListItem.Job) | Job person has |
| Window(Home).Property(TMDbHelper.ListItem.Role) | Character, job, or department |
| Window(Home).Property(TMDbHelper.ListItem.Born) | Place person was born |
| Window(Home).Property(TMDbHelper.ListItem.Last_Aired) | Date of last aired episode |
| Window(Home).Property(TMDbHelper.ListItem.Last_Aired.Episode) | Episode number of last aired episode |
| Window(Home).Property(TMDbHelper.ListItem.Last_Aired.Name) |  Name of last aired episode |
| Window(Home).Property(TMDbHelper.ListItem.Last_Aired.Tmdb_Id) | TMDb ID of last aired episode |
| Window(Home).Property(TMDbHelper.ListItem.Last_Aired.Plot) | Plot of last aired episode |
| Window(Home).Property(TMDbHelper.ListItem.Last_Aired.Season) | Season number of last aired episode |
| Window(Home).Property(TMDbHelper.ListItem.Last_Aired.Rating) | TMDb average rating of last aired episode |
| Window(Home).Property(TMDbHelper.ListItem.Last_Aired.Votes) | TMDb number of votes of last aired episode |
| Window(Home).Property(TMDbHelper.ListItem.Last_Aired.Thumb) | Thumbnail of last aired episode |
| Window(Home).Property(TMDbHelper.ListItem.Next_Aired) | Date of next aired episode |
| Window(Home).Property(TMDbHelper.ListItem.Next_Aired.Episode) | Episode number of next aired episode |
| Window(Home).Property(TMDbHelper.ListItem.Next_Aired.Name) |  Name of next aired episode |
| Window(Home).Property(TMDbHelper.ListItem.Next_Aired.TMDb_ID) | TMDb ID of next aired episode |
| Window(Home).Property(TMDbHelper.ListItem.Next_Aired.Plot) | Plot of next aired episode |
| Window(Home).Property(TMDbHelper.ListItem.Next_Aired.Season) | Season number of next aired episode |
| Window(Home).Property(TMDbHelper.ListItem.Next_Aired.Thumb) | Thumbnail of next aired episode |
| Window(Home).Property(TMDbHelper.ListItem.Creator) | List of tvshow creators |
| Window(Home).Property(TMDbHelper.ListItem.Creator.X.Name) | Name of creator at number X |
| Window(Home).Property(TMDbHelper.ListItem.Creator.X.TMDb_ID) | TMDb ID of creator at number X |
| Window(Home).Property(TMDbHelper.ListItem.Genre.X.Name) | Name of genre at number X |
| Window(Home).Property(TMDbHelper.ListItem.Genre.X.TMDb_ID) | TMDb ID of genre at number X |
| Window(Home).Property(TMDbHelper.ListItem.Studio.X.Name) | Name of studio at number X |
| Window(Home).Property(TMDbHelper.ListItem.Studio.X.TMDb_ID) | TMDb ID of studio at number X |
| Window(Home).Property(TMDbHelper.ListItem.Country.X.Name) | Name of country at number X |
| Window(Home).Property(TMDbHelper.ListItem.Country.X.TMDb_ID) | TMDb ID of country at number X |
| Window(Home).Property(TMDbHelper.ListItem.Language.X.Name) | Name of language at number X |
| Window(Home).Property(TMDbHelper.ListItem.Language.X.ISO) | ISO code of language at number X |
| Window(Home).Property(TMDbHelper.ListItem.Known_For) | Titles person is known for |
| Window(Home).Property(TMDbHelper.ListItem.Known_For.X.Title) | Title at number X person is known for |
| Window(Home).Property(TMDbHelper.ListItem.Known_For.X.TMDb_ID) | TMDB ID of title at number X person is known for |
| Window(Home).Property(TMDbHelper.ListItem.Known_For.X.Rating) | Average rating of title at number X person is known for |
| Window(Home).Property(TMDbHelper.ListItem.Known_For.X.TMDb_Type) | Type of item the title at number X person is known for |
| Window(Home).Property(TMDbHelper.ListItem.Budget) | Comma separated dollar value of budget |
| Window(Home).Property(TMDbHelper.ListItem.Revenue) | Comma separated dollar value of total revenue |
| Window(Home).Property(TMDbHelper.ListItem.Set.TMDb_ID) | TMDb ID of collection movie belongs to |
| Window(Home).Property(TMDbHelper.ListItem.Set.Name) | Name of collection movie belongs to |
| Window(Home).Property(TMDbHelper.ListItem.Set.Poster) | Poster of collection movie belongs to |
| Window(Home).Property(TMDbHelper.ListItem.Set.Fanart) | Fanart of collection movie belongs to |
| Window(Home).Property(TMDbHelper.ListItem.Awards) | Awards (OMDb) |
| Window(Home).Property(TMDbHelper.ListItem.Metacritic_Rating) | Metacritic rating (OMDb) |
| Window(Home).Property(TMDbHelper.ListItem.Imdb_Rating) | IMDb average rating (OMDb) |
| Window(Home).Property(TMDbHelper.ListItem.Imdb_Votes) | Number of votes on IMDb (OMDb) |
| Window(Home).Property(TMDbHelper.ListItem.Rottentomatoes_Rating) | Rotten Tomatoes Rating (OMDb) |
| Window(Home).Property(TMDbHelper.ListItem.Rottentomatoes_Image) | Rotten Tomatoes Rotten/Fresh Image Boolean (OMDb) |
| Window(Home).Property(TMDbHelper.ListItem.Rottentomatoes_ReviewsTotal) | Rotten Tomatoes Number of Reviews (OMDb) |
| Window(Home).Property(TMDbHelper.ListItem.Rottentomatoes_ReviewsFresh) | Rotten Tomatoes Number of Fresh Reviews (OMDb) |
| Window(Home).Property(TMDbHelper.ListItem.Rottentomatoes_ReviewsRotten) | Rotten Tomatoes Number of Rotten Reviews (OMDb) |
| Window(Home).Property(TMDbHelper.ListItem.Rottentomatoes_Consensus) | Rotten Tomatoes Critics' Consensus (OMDb) |
| Window(Home).Property(TMDbHelper.ListItem.Rottentomatoes_UserMeter) | Rotten Tomatoes Average User Rating (OMDb) |
| Window(Home).Property(TMDbHelper.ListItem.Rottentomatoes_UserReviews) | Rotten Tomatoes Number of User Reviews (OMDb) |





