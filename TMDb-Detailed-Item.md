## Detailed Item  
| Example Command | `plugin://plugin.video.themoviedb.helper/?info=details&amp;type=movie&amp;query=$INFO[ListItem.Title]` |
| :--- | :--- |


| Params | Required | Possible Values | Details |
| :--- | :--- | :--- | :--- |
| `&amp;type=` | Required | `movie` `tv` `person` | Type of item | 
| `&amp;query=` | Optional | `ListItem.Title` `ListItem.TvShowTitle` | Title of item |
| `&amp;imdb_id` | Optional | `ListItem.IMDbNumber` `ListItem.Property(imdb_id)` | IMDb ID of item |
| `&amp;tmdb_id=` | Optional | `ListItem.Property(tmdb_id)` | TMDb ID of item |
| `&amp;year=` | Optional | `ListItem.Year` |  Used in conjunction with query= |

Must specify either query, imdb_id, or tmdb_id. Use year param with query for more precise results.

Provides the following infolabels

| Infolabel | Description |
| :--- | :--- |
| ListItem.Label | Label |
| ListItem.Icon | Icon |
| ListItem.Art(poster) | Poster Image |
| ListItem.Art(thumb) | Episode Thumb |
| ListItem.Art(fanart) | Fanart |
| ListItem.Cast | Cast list |
| ListItem.Title | Title |
| ListItem.OriginalTitle | Original Language Title |
| ListItem.TvShowTitle | Title of Tv Show |
| ListItem.Plot | Plot |
| ListItem.Rating | Average TMDb rating |
| ListItem.Votes | Number of votes on TMDb |
| ListItem.Premiered | YYYY-MM-DD for Movie Release Date, Episode Air Date, TvShow First Aired Date |
| ListItem.Year | YYYY only of ListItem.Premiered |
| ListItem.IMDbNumber | IMDb ID |
| ListItem.Tagline | Movie Tagline |
| ListItem.Status | Airing Status of TvShow - Continuing, Ended, Airing |
| ListItem.Episode | Episode number or TvShow total number of episodes |
| ListItem.Season | Season number or TvShow total number of seasons |
| ListItem.Duration | Runtime |
| ListItem.Set | Name of collection movie belongs to |
| ListItem.Studio | List of studios or networks |
| ListItem.Country | Production or origin country |
| ListItem.MPAA | Parental guidance rating |
| ListItem.Property(tmdb_id) | TMDb ID |
| ListItem.Property(imdb_id) | IMDb ID |
| ListItem.Property(tvdb_id) | TVDb ID |
| ListItem.Property(biography) | Biography of person |
| ListItem.Property(age) | Age of person |
| ListItem.Property(birthday) | Date of person's birth |
| ListItem.Property(deathday) | Date of person's death |
| ListItem.Property(aliases) | Other names the person is known by |
| ListItem.Property(character) | Character person plays |
| ListItem.Property(department) | Department person works in |
| ListItem.Property(job) | Job person has |
| ListItem.Property(role) | Character, job, or department |
| ListItem.Property(born) | Place person was born |
| ListItem.Property(last_aired) | Date of last aired episode |
| ListItem.Property(last_aired.episode) | Episode number of last aired episode |
| ListItem.Property(last_aired.name) |  Name of last aired episode |
| ListItem.Property(last_aired.tmdb_id) | TMDb ID of last aired episode |
| ListItem.Property(last_aired.plot) | Plot of last aired episode |
| ListItem.Property(last_aired.season) | Season number of last aired episode |
| ListItem.Property(last_aired.rating) | TMDb average rating of last aired episode |
| ListItem.Property(last_aired.votes) | TMDb number of votes of last aired episode |
| ListItem.Property(last_aired.thumb) | Thumbnail of last aired episode |
| ListItem.Property(next_aired) | Date of next aired episode |
| ListItem.Property(next_aired.episode) | Episode number of next aired episode |
| ListItem.Property(next_aired.name) |  Name of next aired episode |
| ListItem.Property(next_aired.tmdb_id) | TMDb ID of next aired episode |
| ListItem.Property(next_aired.plot) | Plot of next aired episode |
| ListItem.Property(next_aired.season) | Season number of next aired episode |
| ListItem.Property(next_aired.thumb) | Thumbnail of next aired episode |
| ListItem.Property(creator) | List of tvshow creators |
| ListItem.Property(creator.X.name) | Name of creator at number X |
| ListItem.Property(creator.X.tmdb_id) | TMDb ID of creator at number X |
| ListItem.Property(genre.X.name) | Name of genre at number X |
| ListItem.Property(genre.X.name) | TMDb ID of genre at number X |
| ListItem.Property(studio.X.name) | Name of studio at number X |
| ListItem.Property(studio.X.name) | TMDb ID of studio at number X |
| ListItem.Property(country.X.name) | Name of country at number X |
| ListItem.Property(country.X.name) | TMDb ID of country at number X |
| ListItem.Property(language.X.name) | Name of language at number X |
| ListItem.Property(language.X.iso) | ISO code of language at number X |
| ListItem.Property(known_for) | Titles person is known for |
| ListItem.Property(known_for.X.title) | Title at number X person is known for |
| ListItem.Property(known_for.X.tmdb_id) | TMDB ID of title at number X person is known for |
| ListItem.Property(known_for.X.rating) | Average rating of title at number X person is known for |
| ListItem.Property(known_for.X.tmdb_type) | Type of item the title at number X person is known for |
| ListItem.Property(budget) | Comma separated dollar value of budget |
| ListItem.Property(revenue) | Comma separated dollar value of total revenue |
| ListItem.Property(set.tmdb_id) | TMDb ID of collection movie belongs to |
| ListItem.Property(set.name) | Name of collection movie belongs to |
| ListItem.Property(set.poster) | Poster of collection movie belongs to |
| ListItem.Property(set.fanart) | Fanart of collection movie belongs to |
## Detailed Item  
| Example Command | `plugin://plugin.video.themoviedb.helper/?info=details&amp;type=movie&amp;query=$INFO[ListItem.Title]` |
| :--- | :--- |


| Params | Required | Possible Values | Details |
| :--- | :--- | :--- | :--- |
| `&amp;type=` | Required | `movie` `tv` `person` | Type of item | 
| `&amp;query=` | Optional | `ListItem.Title` `ListItem.TvShowTitle` | Title of item |
| `&amp;imdb_id` | Optional | `ListItem.IMDbNumber` `ListItem.Property(imdb_id)` | IMDb ID of item |
| `&amp;tmdb_id=` | Optional | `ListItem.Property(tmdb_id)` | TMDb ID of item |
| `&amp;year=` | Optional | `ListItem.Year` |  Used in conjunction with query= |

Must specify either query, imdb_id, or tmdb_id. Use year param with query for more precise results.

Provides the following infolabels

| Infolabel | Description |
| :--- | :--- |
| ListItem.Label | Label |
| ListItem.Icon | Icon |
| ListItem.Art(poster) | Poster Image |
| ListItem.Art(thumb) | Episode Thumb |
| ListItem.Art(fanart) | Fanart |
| ListItem.Cast | Cast list |
| ListItem.Title | Title |
| ListItem.OriginalTitle | Original Language Title |
| ListItem.TvShowTitle | Title of Tv Show |
| ListItem.Plot | Plot |
| ListItem.Rating | Average TMDb rating |
| ListItem.Votes | Number of votes on TMDb |
| ListItem.Premiered | YYYY-MM-DD for Movie Release Date, Episode Air Date, TvShow First Aired Date |
| ListItem.Year | YYYY only of ListItem.Premiered |
| ListItem.IMDbNumber | IMDb ID |
| ListItem.Tagline | Movie Tagline |
| ListItem.Status | Airing Status of TvShow - Continuing, Ended, Airing |
| ListItem.Episode | Episode number or TvShow total number of episodes |
| ListItem.Season | Season number or TvShow total number of seasons |
| ListItem.Duration | Runtime |
| ListItem.Set | Name of collection movie belongs to |
| ListItem.Studio | List of studios or networks |
| ListItem.Country | Production or origin country |
| ListItem.MPAA | Parental guidance rating |
| ListItem.Writer | List of writers |
| ListItem.Director | List of directors |
| ListItem.Genre | List of genres |
| ListItem.Property(tmdb_id) | TMDb ID |
| ListItem.Property(imdb_id) | IMDb ID |
| ListItem.Property(tvdb_id) | TVDb ID |
| ListItem.Property(biography) | Biography of person |
| ListItem.Property(age) | Age of person |
| ListItem.Property(birthday) | Date of person's birth |
| ListItem.Property(deathday) | Date of person's death |
| ListItem.Property(aliases) | Other names the person is known by |
| ListItem.Property(character) | Character person plays |
| ListItem.Property(department) | Department person works in |
| ListItem.Property(job) | Job person has |
| ListItem.Property(role) | Character, job, or department |
| ListItem.Property(born) | Place person was born |
| ListItem.Property(last_aired) | Date of last aired episode |
| ListItem.Property(last_aired.episode) | Episode number of last aired episode |
| ListItem.Property(last_aired.name) |  Name of last aired episode |
| ListItem.Property(last_aired.tmdb_id) | TMDb ID of last aired episode |
| ListItem.Property(last_aired.plot) | Plot of last aired episode |
| ListItem.Property(last_aired.season) | Season number of last aired episode |
| ListItem.Property(last_aired.rating) | TMDb average rating of last aired episode |
| ListItem.Property(last_aired.votes) | TMDb number of votes of last aired episode |
| ListItem.Property(last_aired.thumb) | Thumbnail of last aired episode |
| ListItem.Property(next_aired) | Date of next aired episode |
| ListItem.Property(next_aired.episode) | Episode number of next aired episode |
| ListItem.Property(next_aired.name) |  Name of next aired episode |
| ListItem.Property(next_aired.tmdb_id) | TMDb ID of next aired episode |
| ListItem.Property(next_aired.plot) | Plot of next aired episode |
| ListItem.Property(next_aired.season) | Season number of next aired episode |
| ListItem.Property(next_aired.thumb) | Thumbnail of next aired episode |
| ListItem.Property(creator) | List of tvshow creators |
| ListItem.Property(creator.X.name) | Name of creator at number X |
| ListItem.Property(creator.X.tmdb_id) | TMDb ID of creator at number X |
| ListItem.Property(genre.X.name) | Name of genre at number X |
| ListItem.Property(genre.X.name) | TMDb ID of genre at number X |
| ListItem.Property(studio.X.name) | Name of studio at number X |
| ListItem.Property(studio.X.name) | TMDb ID of studio at number X |
| ListItem.Property(country.X.name) | Name of country at number X |
| ListItem.Property(country.X.name) | TMDb ID of country at number X |
| ListItem.Property(language.X.name) | Name of language at number X |
| ListItem.Property(language.X.iso) | ISO code of language at number X |
| ListItem.Property(known_for) | Titles person is known for |
| ListItem.Property(known_for.X.title) | Title at number X person is known for |
| ListItem.Property(known_for.X.tmdb_id) | TMDB ID of title at number X person is known for |
| ListItem.Property(known_for.X.rating) | Average rating of title at number X person is known for |
| ListItem.Property(known_for.X.tmdb_type) | Type of item the title at number X person is known for |
| ListItem.Property(budget) | Comma separated dollar value of budget |
| ListItem.Property(revenue) | Comma separated dollar value of total revenue |
| ListItem.Property(set.tmdb_id) | TMDb ID of collection movie belongs to |
| ListItem.Property(set.name) | Name of collection movie belongs to |
| ListItem.Property(set.poster) | Poster of collection movie belongs to |
| ListItem.Property(set.fanart) | Fanart of collection movie belongs to |
| ListItem.Property(awards) | Awards (OMDb) |
| ListItem.Property(metacritic_rating) | Metacritic rating (OMDb) |
| ListItem.Property(imdb_rating) | IMDb average rating (OMDb) |
| ListItem.Property(imdb_votes) | Number of votes on IMDb (OMDb) |
| ListItem.Property(rottentomatoes_rating) | Rotten Tomatoes Rating (OMDb) |
| ListItem.Property(rottentomatoes_image) | Rotten Tomatoes Rotten/Fresh Image Boolean (OMDb) |
| ListItem.Property(rottentomatoes_reviewtotal) | Rotten Tomatoes Number of Reviews (OMDb) |
| ListItem.Property(rottentomatoes_reviewsfresh) | Rotten Tomatoes Number of Fresh Reviews (OMDb) |
| ListItem.Property(rottentomatoes_reviewsrotten) | Rotten Tomatoes Number of Rotten Reviews (OMDb) |
| ListItem.Property(rottentomatoes_consensus) | Rotten Tomatoes Critics' Consensus (OMDb) |
| ListItem.Property(rottentomatoes_usermeter) | Rotten Tomatoes Average User Rating (OMDb) |
| ListItem.Property(rottentomatoes_userreviews) | Rotten Tomatoes Number of User Reviews (OMDb) |


