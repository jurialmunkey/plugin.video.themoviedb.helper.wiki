## Detailed Item  
| Example Command | `plugin://plugin.video.themoviedb.helper/?info=details&amp;tmdb_type=movie&amp;query=$INFO[ListItem.Title]` |
| :--- | :--- |

Supports: [Lookup Parameters](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Additional-Params#lookup-parameters)


### General

| InfoLabel | Description |
| :--- | :--- |
| ListItem.Label | Label |
| ListItem.Icon | Icon |
| ListItem.Thumb | Thumb | 
| ListItem.Title | Title |
| ListItem.OriginalTitle | Original Language Title |
| ListItem.Plot | Plot |
| ListItem.Rating | TMDb Average Rating |
| ListItem.Votes | TMDb Number of Votes |
| ListItem.Premiered | Premiered |
| ListItem.Year | Year |
| ListItem.IMDbNumber | IMDb Number |
| ListItem.Status | Status Airing Cancelled etc. |
| ListItem.Genre | List of Genres |
| ListItem.Duration | Duration |
| ListItem.Studio | List of Studios |
| ListItem.Country | List of Countries |
| ListItem.MPAA | Certification |
| ListItem.Trailer | Youtube Trailer |
| ListItem.Cast | List of Cast Members |
| ListItem.Director | List of Directors |
| ListItem.Writer | List of Writers |
| ListItem.PlayCount | Playcount from synced history or the Kodi library |
| ListItem.Overlay | Watched indicator from synced history or the Kodi library |
| ListItem.LastPlayed | Last played date from synced history or the Kodi library |
| ListItem.Property(Param.Info) | The value of the `info=` param key in Container.FolderPath. Works with other params. Replace `Info` with desired param |
| ListItem.Property(TMDb_ID) | TMDb ID |
| ListItem.Property(IMDb_ID) | IMDb ID |
| ListItem.Property(TVDb_ID) | TVDb ID |
| ListItem.Property(Genre.X.Name) | Name of Genre at X position |
| ListItem.Property(Genre.X.TMDb_ID) | TMDb_ID of Genre at X position |
| ListItem.Property(Studio.X.Name) | Name of Studio at X position. Note for TV Shows `ListItem.Studio` combines Release Network + Production Studios. `Studio.X` properties only list Production Studios. Use `Network.X` properties to retrieve TV Networks |
| ListItem.Property(Studio.X.Icon) | Icon of Studio at X position |
| ListItem.Property(Studio.X.TMDb_ID) | TMDb_ID of Studio at X position |
| ListItem.Property(Country.X.Name) | Name of Country at X position |
| ListItem.Property(Country.X.ISO_Country) | Country code at X position |
| ListItem.Property(Language.X.Name) | Name of Language at X position |
| ListItem.Property(Language.X.ISO_Language) | Language code at X position |
| ListItem.Property(Cast.X.Name) | Name of Cast at X position |
| ListItem.Property(Cast.X.Role) | Role of Cast at X position |
| ListItem.Property(Cast.X.Character) | Character of Cast at X position |
| ListItem.Property(Cast.X.Thumb) | Thumb of Cast at X position |
| ListItem.Property(Crew.X.Name) | Name of Crew at X position |
| ListItem.Property(Crew.X.Role) | Role of Crew at X position |
| ListItem.Property(Crew.X.Job) | Job of Crew at X position |
| ListItem.Property(Crew.X.Department) | Department of Crew at X position |
| ListItem.Property(Crew.X.Thumb) | Thumb of Crew at X position |
| ListItem.Property(Screenplay.X.Name) | Name of Screenplay at X position |
| ListItem.Property(Screenplay.X.Role) | Role of Screenplay at X position |
| ListItem.Property(Screenplay.X.Job) | Job of Screenplay at X position |
| ListItem.Property(Screenplay.X.Department) | Department of Screenplay at X position |
| ListItem.Property(Screenplay.X.Thumb) | Thumb of Screenplay at X position |
| ListItem.Property(Director.X.Name) | Name of Director at X position |
| ListItem.Property(Director.X.Role) | Role of Director at X position |
| ListItem.Property(Director.X.Job) | Job of Director at X position |
| ListItem.Property(Director.X.Department) | Department of Director at X position |
| ListItem.Property(Director.X.Thumb) | Thumb of Director at X position |
| ListItem.Property(Writer.X.Name) | Name of Writer at X position |
| ListItem.Property(Writer.X.Role) | Role of Writer at X position |
| ListItem.Property(Writer.X.Job) | Job of Writer at X position |
| ListItem.Property(Writer.X.Department) | Department of Writer at X position |
| ListItem.Property(Writer.X.Thumb) | Thumb of Writer at X position |
| ListItem.Property(Producer.X.Name) | Name of Producer at X position |
| ListItem.Property(Producer.X.Role) | Role of Producer at X position |
| ListItem.Property(Producer.X.Job) | Job of Producer at X position |
| ListItem.Property(Producer.X.Department) | Department of Producer at X position |
| ListItem.Property(Producer.X.Thumb) | Thumb of Producer at X position |
| ListItem.Property(Sound_Department.X.Name) | Name of Sound_Department at X position |
| ListItem.Property(Sound_Department.X.Role) | Role of Sound_Department at X position |
| ListItem.Property(Sound_Department.X.Job) | Job of Sound_Department at X position |
| ListItem.Property(Sound_Department.X.Department) | Department of Sound_Department at X position |
| ListItem.Property(Sound_Department.X.Thumb) | Thumb of Sound_Department at X position |
| ListItem.Property(Art_Department.X.Name) | Name of Art_Department at X position |
| ListItem.Property(Art_Department.X.Role) | Role of Art_Department at X position |
| ListItem.Property(Art_Department.X.Job) | Job of Art_Department at X position |
| ListItem.Property(Art_Department.X.Department) | Department of Art_Department at X position |
| ListItem.Property(Art_Department.X.Thumb) | Thumb of Art_Department at X position |
| ListItem.Property(Photography.X.Name) | Name of Photography at X position |
| ListItem.Property(Photography.X.Role) | Role of Photography at X position |
| ListItem.Property(Photography.X.Job) | Job of Photography at X position |
| ListItem.Property(Photography.X.Department) | Department of Photography at X position |
| ListItem.Property(Photography.X.Thumb) | Thumb of Photography at X position |
| ListItem.Property(Editor.X.Name) | Name of Editor at X position |
| ListItem.Property(Editor.X.Role) | Role of Editor at X position |
| ListItem.Property(Editor.X.Job) | Job of Editor at X position |
| ListItem.Property(Editor.X.Department) | Department of Editor at X position |
| ListItem.Property(Editor.X.Thumb) | Thumb of Editor at X position |
| ListItem.Property(original_language) | Original language of the production |

### Synced dates

Movie and episode `ListItem.Property(lastplayed)` date properties use local time,
including `.long`, `.short`, `.day`, `.day_short`, `.year`, `.custom`, and relative-day properties.
`ListItem.Property(lastplayed.original)` contains the local ISO timestamp with a UTC offset.
Movie and TV show `ListItem.Property(collected_date)` uses the local date in `YYYY-MM-DD` format.
Date-only metadata such as premiere dates is displayed without timezone conversion.

### Movie Specific
| InfoLabel | Description |
| :--- | :--- |
| ListItem.Set | Name of Set Movie Belongs To|
| ListItem.Tagline | Tagline |
| ListItem.Property(Budget) | Budget |
| ListItem.Property(Revenue) | Revenue |
| ListItem.Property(Set.TMDb_ID) | TMDb_ID of Set Movie Belongs To |
| ListItem.Property(Set.Name) | Name of Set Movie Belongs To |
| ListItem.Property(Set.Poster) | Poster of Set Movie Belongs To |
| ListItem.Property(Set.Fanart) | Fanart of Set Movie Belongs To |

### TvShow Specific
| InfoLabel | Description |
| :--- | :--- |
| ListItem.Episode | Episode Number |
| ListItem.Season | Season Number |
| ListItem.Property(Last_Aired) | Last Aired Date in Kodi System Short Format |
| ListItem.Property(Last_Aired.Day) | Last Aired Day |
| ListItem.Property(Last_Aired.Long) | Last Aired Date in Kodi System Long Format |
| ListItem.Property(Last_Aired.Short) | Last Aired in `%d %b` format e.g. `6 May` |
| ListItem.Property(Last_Aired.Episode) | Last Aired Episode |
| ListItem.Property(Last_Aired.Name) | Last Aired Name |
| ListItem.Property(Last_Aired.TMDb_ID) | Last Aired TMDb_ID |
| ListItem.Property(Last_Aired.Plot) | Last Aired Plot |
| ListItem.Property(Last_Aired.Season) | Last Aired Season |
| ListItem.Property(Last_Aired.Rating) | Last Aired Rating |
| ListItem.Property(Last_Aired.Votes) | Last Aired Votes |
| ListItem.Property(Last_Aired.Thumb) | Last Aired Thumb |
| ListItem.Property(Next_Aired) | Next Aired Date in Kodi System Short Format |
| ListItem.Property(Next_Aired.Day) | Next Aired Day |
| ListItem.Property(Next_Aired.Long) | Next Aired Date in Kodi System Long Format |
| ListItem.Property(Next_Aired.Short) | Next Aired Date in `%d %b` format e.g. `6 May` |
| ListItem.Property(Next_Aired.Episode) | Next Aired Episode |
| ListItem.Property(Next_Aired.Name) | Next Aired Name |
| ListItem.Property(Next_Aired.TMDb_ID) | Next Aired TMDb_ID |
| ListItem.Property(Next_Aired.Plot) | Next Aired Plot |
| ListItem.Property(Next_Aired.Season) | Next Aired Season |
| ListItem.Property(Next_Aired.Thumb) | Next Aired Thumb |
| ListItem.Property(Creator) | List of TvShow Creators |
| ListItem.Property(Creator.X.Name) | Name of Creator at X Position |
| ListItem.Property(Creator.X.TMDb_ID) | TMDb ID of Creator at X Position |
| ListItem.Property(Creator.X.Thumb) | Thumb of Creator at X Position |
| ListItem.Property(Network) | List of Networks. Note for TV Shows `ListItem.Studio` combines Release Network + Production Studios. Use `Network` property to retrieve only TV Networks. |
| ListItem.Property(Network.X.Name) | Name of Network at X position. Note for TV Shows `Studio.X` properties contain only Production Studios. Use `Network.X` properties to retrieve TV Networks. |
| ListItem.Property(Network.X.Icon) | Icon of Network at X position |
| ListItem.Property(Network.X.TMDb_ID) | TMDb_ID of Network at X position |
| ListItem.Property(UnWatchedEpisodes) | Number of episodes remaining, based on synced history or Kodi library details |

### Person Specific
| InfoLabel | Description |
| :--- | :--- |
| ListItem.Property(Biography) | Biography |
| ListItem.Property(Age) | Age |
| ListItem.Property(Birthday) | Date of Birth |
| ListItem.Property(Deathday) | Date of Death |
| ListItem.Property(Character) | Character in a cast entry, when supplied by the source list |
| ListItem.Property(Department) | Department Most Commonly Associated With Person |
| ListItem.Property(Job) | Job in a crew entry, when supplied by the source list |
| ListItem.Property(Role) | Role in a cast or crew entry, when supplied by the source list |
| ListItem.Property(Born) | Place Person Was Born |
| ListItem.Property(Gender) | Gender |
| ListItem.Property(Aliases) | Other Names Person is Known By |
| ListItem.Property(Movie.Cast.X.Title) | Title of Movie person starred in at X position. Also accepts TMDb_ID, Role, Character, Year, Premiered, Status in place of Title. |
| ListItem.Property(Movie.Crew.X.Title) | Title of Movie person crewed in at X position. Also accepts TMDb_ID, Role, Job, Department, Year, Premiered, Status in place of Title. |
| ListItem.Property(TVShow.Cast.X.Title) | Title of TVShow person starred in at X position. Also accepts TMDb_ID, Role, Character, Year, Premiered, Status in place of Title. |
| ListItem.Property(TVShow.Crew.X.Title) | Title of TVShow person crewed in at X position. Also accepts TMDb_ID, Role, Job, Department, Year, Premiered, Status in place of Title. |
| ListItem.Property(numitems.tmdb.movies.cast) | Number of credited movies as a cast member |
| ListItem.Property(numitems.tmdb.movies.crew) | Number of credited movies as a crew member |
| ListItem.Property(numitems.tmdb.tvshows.cast) | Number of credited tvshows as a cast member |
| ListItem.Property(numitems.tmdb.tvshows.crew) | Number of credited tvshows as a crew member |

### Movie Set Specific
| InfoLabel | Description |
| :--- | :--- |
| ListItem.Property(Set.X.Title) | Title of Movie at X Position in Set |
| ListItem.Property(Set.X.TMDb_ID) | TMDb_ID of Movie at X Position in Set |
| ListItem.Property(Set.X.OriginalTitle) | OriginalTitle of Movie at X Position in Set |
| ListItem.Property(Set.X.Plot) | Plot of Movie at X Position in Set |
| ListItem.Property(Set.X.Premiered) | Premiered of Movie at X Position in Set |
| ListItem.Property(Set.X.Year) | Year of Movie at X Position in Set |
| ListItem.Property(Set.X.Rating) | Rating of Movie at X Position in Set |
| ListItem.Property(Set.X.Votes) | Votes of Movie at X Position in Set |
| ListItem.Property(Set.Year.First) | Year of First Movie in Set |
| ListItem.Property(Set.Year.Last) | Year of Last Movie in Set |
| ListItem.Property(Set.Years) | Earliest and Latest Years |
| ListItem.Property(Set.Rating) | Average of Ratings for All Movies in Set |
| ListItem.Property(Set.Votes) | Total Votes for All Movies in Set |
| ListItem.Property(Set.NumItems) | Number of Items in Set |
| ListItem.Property(Set.Genres) | All Genres of Movies in Set |

### Ratings Specific

Ratings and award-summary fields depend on the enabled ratings providers and their available data. Configure providers and their priority under Services > Ratings in TMDbHelper settings. Higher-priority providers take precedence when they supply the same field; lower-priority providers can fill missing fields. A rating property's name identifies the rating service, which may differ from the provider that retrieves it. TVDb award breakdowns are read from TMDbHelper's bundled awards database.

| InfoLabel | Description |
| :--- | :--- |
| ListItem.Property(Awards) | Oscars and Other Awards/Nominations |
| ListItem.Property(Oscar_Wins) | Number of Oscar wins |
| ListItem.Property(Oscar_Nominations) | Number of Oscar nominations |
| ListItem.Property(Award_Wins) | Number of other award wins |
| ListItem.Property(Award_Nominations) | Number of other award nominations |
| ListItem.Property(TMDb_Rating) | TMDb Rating |
| ListItem.Property(TMDb_Votes) | TMDb Votes |
| ListItem.Property(Trakt_Rating) | Trakt Rating |
| ListItem.Property(Trakt_Votes) | Trakt Votes |
| ListItem.Property(Metacritic_Rating) | Metacritic Rating |
| ListItem.Property(IMDb_Rating) | IMDb_Rating |
| ListItem.Property(IMDb_Votes) | IMDb_Votes |
| ListItem.Property(RottenTomatoes_Rating) | RottenTomatoes_Rating |
| ListItem.Property(RottenTomatoes_Image) | RottenTomatoes_Image |
| ListItem.Property(RottenTomatoes_ReviewsTotal) | RottenTomatoes_ReviewsTotal |
| ListItem.Property(RottenTomatoes_ReviewsFresh) | RottenTomatoes_ReviewsFresh |
| ListItem.Property(RottenTomatoes_ReviewsRotten) | RottenTomatoes_ReviewsRotten |
| ListItem.Property(RottenTomatoes_Consensus) | RottenTomatoes_Consensus |
| ListItem.Property(RottenTomatoes_UserMeter) | RottenTomatoes_UserMeter |
| ListItem.Property(RottenTomatoes_UserReviews) | RottenTomatoes_UserReviews |
| ListItem.Property(emmy_wins) | Emmy Wins |
| ListItem.Property(emmy_nominations) | Emmy Nominations |
| ListItem.Property(top250) | IMDb Top250 position from the first enabled provider in priority order that supplies the list |
| ListItem.Property(total_awards_won) | Total Awards Won (TVDb) |
| ListItem.Property(awards_won) | Separated `/` list of Awards Won (TVDb) |
| ListItem.Property(awards_won_cr) | Separated '[CR]' list of Awards Won (TVDb) |
| ListItem.Property(academy_awards_won) | Total Academy Awards Won (TVDb) |
| ListItem.Property(goldenglobe_awards_won) | Total Golden Globes Won (TVDb) |
| ListItem.Property(mtv_awards_won) | Total MTV Awards Won (TVDb) |
| ListItem.Property(criticschoice_awards_won) | Total Critics Choice Awards Won (TVDb) |
| ListItem.Property(emmy_awards_won) | Total Primetime Emmys Won (TVDb) |
| ListItem.Property(sag_awards_won) | Total SAG Awards Won (TVDb) |
| ListItem.Property(bafta_awards_won) | Total BAFTA Awards Won (TVDb) |
| ListItem.Property(total_awards_nominated) | Total Awards Nominated (TVDb) |
| ListItem.Property(awards_nominated) | Separated `/` list of Awards Nominated (TVDb) |
| ListItem.Property(awards_nominated_cr) | Separated '[CR]' list of Awards Nominated (TVDb) |
| ListItem.Property(academy_awards_nominated) | Total Academy Awards Nominated (TVDb) |
| ListItem.Property(goldenglobe_awards_nominated) | Total Golden Globes Nominated (TVDb) |
| ListItem.Property(mtv_awards_nominated) | Total MTV Awards Nominated (TVDb) |
| ListItem.Property(criticschoice_awards_nominated) | Total Critics Choice Awards Nominated (TVDb) |
| ListItem.Property(emmy_awards_nominated) | Total Primetime Emmys Nominated (TVDb) |
| ListItem.Property(sag_awards_nominated) | Total SAG Awards Nominated (TVDb) |
| ListItem.Property(bafta_awards_nominated) | Total BAFTA Awards Nominated (TVDb) |


### Artwork Specific
| InfoLabel | Description |
| :--- | :--- |
| ListItem.Art(Poster) | Poster |
| ListItem.Art(Fanart) | Fanart |
| ListItem.Art(ClearArt) | ClearArt (Fanart.tv) |
| ListItem.Art(ClearLogo) | Clearlogo (TMDb or Fanart.tv) |
| ListItem.Art(Landscape) | Landscape (TMDb or Fanart.tv) |
| ListItem.Art(Banner) | Banner (Fanart.tv) |

### Additional rating properties

These properties are present only when a supplying source returns the field. They use `ListItem.Property(NAME)` like the ratings above; the service monitor exposes the corresponding `TMDbHelper.ListItem.NAME` or `TMDbHelper.Player.NAME` window properties when available.

| Property | Display scale or value |
| :--- | :--- |
| `metacriticuser_rating` | 0-10, one decimal place. |
| `letterboxd_rating` | 0-5 stars, one decimal place. |
| `letterboxd_votes` | Integer vote count. |
| `mdblist_rating` | 0-100. |
| `mdblist_votes` | Integer vote count. |
| `rogerebert_rating` | 0-4 stars, one decimal place. |
| `rogerebert_image` | Source-supplied rating image/classification value. |
| `myanimelist_rating` | 0-10, one decimal place. |
| `metacritic_image` | Source-supplied rating image/classification value. |
| `rottentomatoes_usermeter_image` | Source-supplied audience rating image/classification value. |
| `goldenglobe_wins`, `goldenglobe_nominations` | Award-summary counts, separate from the TVDb award-breakdown properties. |

For an integer-backed field whose name ends in `_rating`, the mapper also supplies normalized variants. Use the full field name after the prefix:

| Pattern | Example for a normalized rating of 83 |
| :--- | :--- |
| `percent_FIELD` | `percent_imdb_rating=83` (0-100). |
| `decimal_FIELD` | `decimal_imdb_rating=8.3` (0-10). |
| `starred_FIELD` | `starred_imdb_rating=4.2` (0-5, formatted to one decimal place). |
| `comma_FIELD` | For integer fields not ending in `_rating`, for example `comma_imdb_votes=12,345`. This also applies to supported counts and ranks. |

The unprefixed rating retains its service's display scale. For example, the same normalized value displays as IMDb `8.3`, Letterboxd `4.2`, or Roger Ebert `3.3`. Numeric zero ratings remain available; zero-valued award fields ending in `_wins` or `_nominations` are omitted. Empty or missing source values do not create a property. `rottentomatoes_usermeter` does not end in `_rating`, so it has the integer `comma_` variant, not the three normalized-rating variants.

### Translation properties

On directories, request `translated=true&detailed=true&cacheonly=false` to fetch and expose translation metadata. `detailed=true` maps the extended properties, while `translated=true` requests the translation data. With cache-only mode, only already cached data can be used. The service monitor uses its translation/extended-property controls described in [Service Monitor](Service-Monitor).

| Property pattern | Example | Meaning |
| :--- | :--- | :--- |
| `LANG_title`, `LANG_plot`, `LANG_tagline` | `de_title` | First available non-empty value for that language. |
| `LANG-COUNTRY_title`, `LANG-COUNTRY_plot`, `LANG-COUNTRY_tagline` | `de-DE_title` | Value for a specific language/country translation. |
| `LANG_tvshowtitle`, `LANG_tvshowplot`, `LANG_tvshowtagline` | `de_tvshowtitle` | Parent-show translation on season and episode items. Country-specific forms such as `de-DE_tvshowtitle` also apply. |
| `LANG_seasontitle`, `LANG_seasonplot`, `LANG_seasontagline` | `de_seasontitle` | Parent-season translation on episode items. Country-specific forms also apply. |

Replace `LANG` and `COUNTRY` with the codes actually returned by TMDb. There is no dot between the parent name and field in these translation keys. Missing translations are omitted; these ListItem properties do not use the player formatter's translated-title fallback rules.

### Additional indexed metadata

Indexes start at `1`. These properties require detailed output and source data, as do the existing indexed fields above.

| Property | Meaning |
| :--- | :--- |
| `Country.X.ISO_Country` | Two-letter country code. Country entries do not have a TMDb numeric ID. |
| `Language.X.ISO_Language` | Language code; this is the current key for the language ISO value. |
| `Language.X.English_Name` | English language name. |
| `Studio.X.Country`, `Network.X.Country` | Country associated with the studio/network. |
| `Provider.X.TMDb_ID` | TMDb's watch-service identifier. |
| `numitems.tmdb.cast`, `numitems.tmdb.crew` | Person credit totals across movies and TV, in each credit category. A title credited in both categories contributes to both category totals. |

### Parent artwork and disc art

`ListItem.Art(discart)` exposes disc artwork when available. Season items can expose `ListItem.Art(tvshow.KEY)`; episode items can expose both `ListItem.Art(tvshow.KEY)` and `ListItem.Art(season.KEY)`. Supported parent keys are `poster`, `fanart`, `landscape`, `clearlogo`, `clearart`, and `banner`, subject to available source artwork. Parent artwork may also fill an otherwise missing unprefixed artwork slot.

Parent artwork is accessed through `Art(...)`, not `Property(...)`. Artwork choice still follows regional/language preferences and custom-artwork configuration; an empty key means that artwork was not supplied.
