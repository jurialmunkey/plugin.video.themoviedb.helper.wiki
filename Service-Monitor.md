## Service Monitor

TMDbHelper provides a ListItem service monitor that provides details about the current item from online APIs. By default, the service monitor will be in an idle state. To use the service monitor, enable the skin setting `TMDbHelper.Service` in your skin.

| Command | Description |
| :--- | :--- |
| Skin.SetBool(TMDbHelper.Service) | Set service monitor to ACTIVE state |
| Skin.Reset(TMDbHelper.Service) | Set service monitor to IDLE state |
| Skin.ToggleSetting(TMDbHelper.Service) | Toggle state |
| !String.IsEmpty(Window(Home).Property(TMDbHelper.IsUpdating)) | Service Monitor is updating |
| String.IsEmpty(Window(Home).Property(TMDbHelper.IsUpdating)) | Service Monitor finished updating |
| SetProperty(TMDbHelper.WidgetContainer,WIDGET_ID,Home) | Specify a widget container ID to load info for. Note that the service monitor works automatically for dialogvideoinfo without a container ID specified. |


## Properties returned

TMDbHelper Service Monitor returns the properties of the detailed item as a home window property.

| $INFO[Window(Home).Property(TMDbHelper.ListItem.PROPERTY)] |
| :--- |

Replace "PROPERTY" with the property name from the table below

| Property | Description |
| :--- | :--- |
| Label | Label |
| Icon | Icon |
| Poster | Poster Image |
| Thumb | Episode Thumb |
| Fanart | Fanart |
| Cast | Cast list |
| Title | Title |
| OriginalTitle | Original Language Title |
| TvShowTitle | Title of Tv Show |
| Plot | Plot |
| Rating | Average TMDb rating |
| Votes | Number of votes on TMDb |
| Premiered | YYYY-MM-DD for Movie Release Date, Episode Air Date, TvShow First Aired Date |
| Year | YYYY only of ListItem.Premiered |
| IMDbNumber | IMDb ID |
| Tagline | Movie Tagline |
| Status | Airing Status of TvShow - Continuing, Ended, Airing |
| Episode | Episode number or TvShow total number of episodes |
| Season | Season number or TvShow total number of seasons |
| Duration | Runtime |
| Set | Name of collection movie belongs to |
| Studio | List of studios or networks |
| Country | Production or origin country |
| MPAA | Parental guidance rating |
| Writer | List of writers |
| Director | List of directors |
| Genre | List of genres |
| TMDb_ID | TMDb ID |
| IMDb_ID | IMDb ID |
| TVDb_ID | TVDb ID |
| Biography | Biography of person |
| Age | Age of person |
| Birthday | Date of person's birth |
| Deathday | Date of person's death |
| Aliases | Other names the person is known by |
| Character | Character person plays |
| Department | Department person works in |
| Job | Job person has |
| Role | Character, job, or department |
| Born | Place person was born |
| Last_Aired | Date of last aired episode |
| Last_Aired.Episode | Episode number of last aired episode |
| Last_Aired.Name |  Name of last aired episode |
| Last_Aired.Tmdb_Id | TMDb ID of last aired episode |
| Last_Aired.Plot | Plot of last aired episode |
| Last_Aired.Season | Season number of last aired episode |
| Last_Aired.Rating | TMDb average rating of last aired episode |
| Last_Aired.Votes | TMDb number of votes of last aired episode |
| Last_Aired.Thumb | Thumbnail of last aired episode |
| Next_Aired | Date of next aired episode |
| Next_Aired.Episode | Episode number of next aired episode |
| Next_Aired.Name |  Name of next aired episode |
| Next_Aired.TMDb_ID | TMDb ID of next aired episode |
| Next_Aired.Plot | Plot of next aired episode |
| Next_Aired.Season | Season number of next aired episode |
| Next_Aired.Thumb | Thumbnail of next aired episode |
| Cast.X.Name | Name of Cast Member at number X |
| Cast.X.Role | Role of Cast Member at number X |
| Cast.X.Thumb | Thumb of Cast Member at number X |
| Crew.X.Name | Name of Crew Member at number X |
| Crew.X.Role | Role of Crew Member at number X |
| Crew.X.Department | Department of Crew Member at number X |
| Crew.X.Thumb | Thumb of Crew Member at number X |
| Director.X.Name | Name of Director at number X |
| Director.X.Role | Role of Director at number X |
| Director.X.Department | Department of Director at number X |
| Director.X.Thumb | Thumb of Director at number X |
| Writer.X.Name | Name of Writer at number X |
| Writer.X.Role | Role of Writer at number X |
| Writer.X.Department | Department of Writer at number X |
| Writer.X.Thumb | Thumb of Writer at number X |
| Screenplay.X.Name | Name of Screenplay Writer at number X |
| Screenplay.X.Role | Role of Screenplay Writer at number X |
| Screenplay.X.Department | Department of Screenplay Writer at number X |
| Screenplay.X.Thumb | Thumb of Screenplay Writer at number X |
| Producer.X.Name | Name of Producer at number X |
| Producer.X.Role | Role of Producer at number X |
| Producer.X.Department | Department of Producer at number X |
| Producer.X.Thumb | Thumb of Producer at number X |
| Editor.X.Name | Name of Editor at number X |
| Editor.X.Role | Role of Editor at number X |
| Editor.X.Department | Department of Editor at number X |
| Editor.X.Thumb | Thumb of Editor at number X |
| Sound_Department.X.Name | Name of Sound_Department at number X |
| Sound_Department.X.Role | Role of Sound_Department at number X |
| Sound_Department.X.Department | Department of Sound_Department at number X |
| Sound_Department.X.Thumb | Thumb of Sound_Department at number X |
| Art_Department.X.Name | Name of Art_Department at number X |
| Art_Department.X.Role | Role of Art_Department at number X |
| Art_Department.X.Department | Department of Art_Department at number X |
| Art_Department.X.Thumb | Thumb of Art_Department at number X |
| Photography.X.Name | Name of Director of Photography at number X |
| Photography.X.Role | Role of Director of Photography at number X |
| Photography.X.Department | Department of Director of Photography at number X |
| Photography.X.Thumb | Thumb of Director of Photography at number X |
| Creator | List of tvshow creators |
| Creator.X.Name | Name of creator at number X |
| Creator.X.TMDb_ID | TMDb ID of creator at number X |
| Genre.X.Name | Name of genre at number X |
| Genre.X.TMDb_ID | TMDb ID of genre at number X |
| Studio.X.Name | Name of studio at number X |
| Studio.X.TMDb_ID | TMDb ID of studio at number X |
| Studio.X.Icon | Icon of studio at number X |
| Country.X.Name | Name of country at number X |
| Country.X.TMDb_ID | TMDb ID of country at number X |
| Language.X.Name | Name of language at number X |
| Language.X.ISO | ISO code of language at number X |
| Known_For | Titles person is known for |
| Known_For.X.Title | Title at number X person is known for |
| Known_For.X.TMDb_ID | TMDB ID of title at number X person is known for |
| Known_For.X.Rating | Average rating of title at number X person is known for |
| Known_For.X.TMDb_Type | Type of item the title at number X person is known for |
| Budget | Comma separated dollar value of budget |
| Revenue | Comma separated dollar value of total revenue |
| Set.TMDb_ID | TMDb ID of collection movie belongs to |
| Set.Name | Name of collection movie belongs to |
| Set.Poster | Poster of collection movie belongs to |
| Set.Fanart | Fanart of collection movie belongs to |
| Awards | Awards (OMDb) |
| Metacritic_Rating | Metacritic rating (OMDb) |
| IMDb_Rating | IMDb average rating (OMDb) |
| IMDb_Votes | Number of votes on IMDb (OMDb) |
| Trakt_Rating | Trakt average rating (Trakt) |
| Trakt_Votes | Number of votes on Trakt (Trakt) |
| RottenTomatoes_Rating | Rotten Tomatoes Rating (OMDb) |
| RottenTomatoes_Image | Rotten Tomatoes Rotten/Fresh Image Boolean (OMDb) |
| RottenTomatoes_ReviewsTotal | Rotten Tomatoes Number of Reviews (OMDb) |
| RottenTomatoes_ReviewsFresh | Rotten Tomatoes Number of Fresh Reviews (OMDb) |
| RottenTomatoes_ReviewsRotten | Rotten Tomatoes Number of Rotten Reviews (OMDb) |
| RottenTomatoes_Consensus | Rotten Tomatoes Critics' Consensus (OMDb) |
| RottenTomatoes_UserMeter | Rotten Tomatoes Average User Rating (OMDb) |
| RottenTomatoes_UserReviews | Rotten Tomatoes Number of User Reviews (OMDb) |



