## Service Monitor

TMDbHelper provides a ListItem service monitor that provides details about the current item from online APIs. By default, the service monitor will be in an idle state. To use the service monitor, enable the skin setting `TMDbHelper.Service` in your skin. You can also disable some parts of the service monitor such as additional artwork lookups if not needed.

| Command | Description |
| :--- | :--- |
| Skin.SetBool(TMDbHelper.Service) | Set service monitor to ACTIVE state |
| Skin.Reset(TMDbHelper.Service) | Set service monitor to IDLE state |
| Skin.ToggleSetting(TMDbHelper.Service) | Toggle state |
| Skin.ToggleSetting(TMDbHelper.EnableBlur) | [Enable blur image](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Service-Monitor#blur-monitor) |
| Skin.ToggleSetting(TMDbHelper.EnableDesaturate) | [Enable desaturated image](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Service-Monitor#desaturate-monitor) |
| Skin.ToggleSetting(TMDbHelper.EnableColors) | [Enable color monitor](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Service-Monitor#color-monitor) |
| Skin.ToggleSetting(TMDbHelper.DisableArtwork) | Disable additional artwork lookups |
| Skin.ToggleSetting(TMDbHelper.DisablePersonStats) | Disable kodi db person statistics |
| Skin.ToggleSetting(TMDbHelper.DisableExtendedProperties) | Disable additional properties such as Director.X.Name |
| !String.IsEmpty(Window(Home).Property(TMDbHelper.IsUpdating)) | Service Monitor is updating |
| String.IsEmpty(Window(Home).Property(TMDbHelper.IsUpdating)) | Service Monitor finished updating |
| SetProperty(TMDbHelper.WidgetContainer,WIDGET_ID,Home) | Specify a widget container ID to load info for. Note that the service monitor works automatically for dialogvideoinfo without a container ID specified. |
| SetProperty(TMDbHelper.ServicePause,1) | Pause the service monitor while the current window is active and has focus. Use with `<onload>` to stop a custom dialog from updating the service monitor. v4.4.34+ |


## Properties returned

TMDbHelper Service Monitor returns the properties of the detailed item as a home window property.

| $INFO[Window(Home).Property(TMDbHelper.ListItem.PROPERTY)] |
| :--- |

Replace "PROPERTY" with the property name from the tables below

### General
| Property | Description |
| :--- | :--- |
| Label | Label |
| Icon | Icon |
| Thumb | Thumb | 
| Title | Title |
| OriginalTitle | Original Language Title |
| Plot | Plot |
| Rating | TMDb Average Rating |
| Votes | TMDb Number of Votes |
| Premiered | Premiered |
| Premiered_Long | Premiered formatted with Kodi longdate settings |
| Premiered_Custom | Premiered formatted using custom strftime `Skin.SetString(TMDbHelper.Date.Format,%d %b %Y)` see https://strftime.org/ for formatting string options |
| Year | Year |
| IMDbNumber | IMDb Number |
| Status | Status Airing Cancelled etc. |
| Genre | List of Genres |
| Duration | Total Minutes e.g. 3hr12m will return 192 |
| Duration_H | Hours Portion e.g. 3hr12m will return 3 |
| Duration_M | Minutes Portion e.g. 3hr12m will return 12 |
| Duration_HHMM | Formatted HH:MM e.g. 3hr12m will return 03:12 |
| Studio | List of Studios |
| Country | List of Countries |
| MPAA | Certification |
| Trailer | Youtube Trailer |
| Cast | List of Cast Members |
| Director | List of Directors |
| Writer | List of Writers |
| PlayCount | Playcount (Trakt) |
| Overlay | Watched Indicator (Trakt) |
| LastPlayed | Last Played Date (Trakt) |
| TMDb_ID | TMDb ID |
| IMDb_ID | IMDb ID |
| TVDb_ID | TVDb ID |
| Genre.X.Name | Name of Genre at X position |
| Genre.X.TMDb_ID | TMDb_ID of Genre at X position |
| Studio.X.Name | Name of Studio at X position |
| Studio.X.Icon | Icon of Studio at X position |
| Studio.X.TMDb_ID | TMDb_ID of Studio at X position |
| Country.X.Name | Name of Country at X position |
| Country.X.TMDb_ID | TMDb_ID of Country at X position |
| Language.X.Name | Name of Language at X position |
| Language.X.ISO | ISO of Language at X position |
| Cast.X.Name | Name of Cast at X position |
| Cast.X.Role | Role of Cast at X position |
| Cast.X.Character | Character of Cast at X position |
| Cast.X.Thumb | Thumb of Cast at X position |
| Crew.X.Name | Name of Crew at X position |
| Crew.X.Role | Role of Crew at X position |
| Crew.X.Job | Job of Crew at X position |
| Crew.X.Department | Department of Crew at X position |
| Crew.X.Thumb | Thumb of Crew at X position |
| Screenplay.X.Name | Name of Screenplay at X position |
| Screenplay.X.Role | Role of Screenplay at X position |
| Screenplay.X.Job | Job of Screenplay at X position |
| Screenplay.X.Department | Department of Screenplay at X position |
| Screenplay.X.Thumb | Thumb of Screenplay at X position |
| Director.X.Name | Name of Director at X position |
| Director.X.Role | Role of Director at X position |
| Director.X.Job | Job of Director at X position |
| Director.X.Department | Department of Director at X position |
| Director.X.Thumb | Thumb of Director at X position |
| Writer.X.Name | Name of Writer at X position |
| Writer.X.Role | Role of Writer at X position |
| Writer.X.Job | Job of Writer at X position |
| Writer.X.Department | Department of Writer at X position |
| Writer.X.Thumb | Thumb of Writer at X position |
| Producer.X.Name | Name of Producer at X position |
| Producer.X.Role | Role of Producer at X position |
| Producer.X.Job | Job of Producer at X position |
| Producer.X.Department | Department of Producer at X position |
| Producer.X.Thumb | Thumb of Producer at X position |
| Sound_Department.X.Name | Name of Sound_Department at X position |
| Sound_Department.X.Role | Role of Sound_Department at X position |
| Sound_Department.X.Job | Job of Sound_Department at X position |
| Sound_Department.X.Department | Department of Sound_Department at X position |
| Sound_Department.X.Thumb | Thumb of Sound_Department at X position |
| Art_Department.X.Name | Name of Art_Department at X position |
| Art_Department.X.Role | Role of Art_Department at X position |
| Art_Department.X.Job | Job of Art_Department at X position |
| Art_Department.X.Department | Department of Art_Department at X position |
| Art_Department.X.Thumb | Thumb of Art_Department at X position |
| Photography.X.Name | Name of Photography at X position |
| Photography.X.Role | Role of Photography at X position |
| Photography.X.Job | Job of Photography at X position |
| Photography.X.Department | Department of Photography at X position |
| Photography.X.Thumb | Thumb of Photography at X position |
| Editor.X.Name | Name of Editor at X position |
| Editor.X.Role | Role of Editor at X position |
| Editor.X.Job | Job of Editor at X position |
| Editor.X.Department | Department of Editor at X position |
| Editor.X.Thumb | Thumb of Editor at X position |

### Movie Specific
| Property | Description |
| :--- | :--- |
| Set | Name of Set Movie Belongs To|
| Tagline | Tagline |
| Budget | Budget |
| Revenue | Revenue |
| Set.TMDb_ID | TMDb_ID of Set Movie Belongs To |
| Set.Name | Name of Set Movie Belongs To |
| Set.Poster | Poster of Set Movie Belongs To |
| Set.Fanart | Fanart of Set Movie Belongs To |

### TvShow Specific
| Property | Description |
| :--- | :--- |
| Episode | Episode Number |
| Season | Season Number |
| Last_Aired | Last Aired Date |
| Last_Aired.Day | Last Aired Day |
| Last_Aired.Long | Last Aired Long Format Date |
| Last_Aired.Episode | Last Aired Episode |
| Last_Aired.Name | Last Aired Name |
| Last_Aired.TMDb_ID | Last Aired TMDb_ID |
| Last_Aired.Plot | Last Aired Plot |
| Last_Aired.Season | Last Aired Season |
| Last_Aired.Rating | Last Aired Rating |
| Last_Aired.Votes | Last Aired Votes |
| Last_Aired.Thumb | Last Aired Thumb |
| Next_Aired | Next Aired Date |
| Next_Aired.Day | Next Aired Day |
| Next_Aired.Long | Next Aired Long Format Date |
| Next_Aired.Episode | Next Aired Episode |
| Next_Aired.Name | Next Aired Name |
| Next_Aired.TMDb_ID | Next Aired TMDb_ID |
| Next_Aired.Plot | Next Aired Plot |
| Next_Aired.Season | Next Aired Season |
| Next_Aired.Thumb | Next Aired Thumb |
| Creator | List of TvShow Creators |
| Creator.X.Name | Name of Creator at X Position |
| Creator.X.TMDb_ID | TMDb ID of Creator at X Position |
| Creator.X.Thumb | Thumb of Creator at X Position |
| Air_Time | Time Program Airs (Trakt) |
| UnWatchedEpisodes | Number of Episodes Remaining (Trakt) |

### Person Specific
| Property | Description |
| :--- | :--- |
| Biography | Biography |
| Age | Age |
| Birthday | Date of Birth |
| Deathday | Date of Death |
| Character | Character Person is Known For |
| Department | Department Most Commonly Associated With Person |
| Job | Job Most Commonly Associated With Person |
| Known_For | List of Title Person is Known For |
| Role | Role Person is Known For |
| Born | Place Person Was Born |
| Gender | Gender |
| Aliases | Other Names Person is Known By |
| Known_For.X.Title | Title of Known For Item at X Position |
| Known_For.X.TMDb_ID | TMDb ID of Known For Item at X Position |
| Known_For.X.Rating | Rating of Known For Item at X Position |
| Known_For.X.TMDb_Type | TMDb Type of Known For Item at X Position |

### Movie Set Specific
| Property | Description |
| :--- | :--- |
| Set.X.Title | Title of Movie at X Position in Set |
| Set.X.TMDb_ID | TMDb_ID of Movie at X Position in Set |
| Set.X.OriginalTitle | OriginalTitle of Movie at X Position in Set |
| Set.X.Plot | Plot of Movie at X Position in Set |
| Set.X.Premiered | Premiered of Movie at X Position in Set |
| Set.X.Year | Year of Movie at X Position in Set |
| Set.X.Rating | Rating of Movie at X Position in Set |
| Set.X.Votes | Votes of Movie at X Position in Set |
| Set.X.Poster | Poster of Movie at X Position in Set |
| Set.X.Fanart | Fanart of Movie at X Position in Set |
| Set.Year.First | Year of First Movie in Set |
| Set.Year.Last | Year of Last Movie in Set |
| Set.Years | Earliest and Latest Years |
| Set.Rating | Average of Ratings for All Movies in Set |
| Set.Votes | Total Votes for All Movies in Set |
| Set.NumItems | Number of Items in Set |

### Ratings Specific
| Property | Description |
| :--- | :--- |
| Awards | Oscars and Other Awards/Nominations (OMDb) |
| Oscar_Wins | Number of Oscar wins (OMDb) |
| Oscar_Nominations | Number of Oscar nominations (OMDb) |
| Award_Wins | Number of other award wins (OMDb) |
| Award_Nominations | Number of other award nominations (OMDb) |
| TMDb_Rating | TMDb Rating |
| TMDb_Votes | TMDb Votes |
| Trakt_Rating | Trakt Rating (Trakt) |
| Trakt_Votes | Trakt Votes (Trakt) |
| Metacritic_Rating | Metacritic Rating (OMDb) |
| IMDb_Rating | IMDb_Rating (OMDb) |
| IMDb_Votes | IMDb_Votes (OMDb) |
| Top250 | IMDb Top250 Rank (Trakt) |
| RottenTomatoes_Rating | RottenTomatoes_Rating (OMDb) |
| RottenTomatoes_Image | RottenTomatoes_Image (OMDb) |
| RottenTomatoes_ReviewsTotal | RottenTomatoes_ReviewsTotal (OMDb) |
| RottenTomatoes_ReviewsFresh | RottenTomatoes_ReviewsFresh (OMDb) |
| RottenTomatoes_ReviewsRotten | RottenTomatoes_ReviewsRotten (OMDb) |
| RottenTomatoes_Consensus | RottenTomatoes_Consensus (OMDb) |
| RottenTomatoes_UserMeter | RottenTomatoes_UserMeter (OMDb) |
| RottenTomatoes_UserReviews | RottenTomatoes_UserReviews (OMDb) |


### Watched Providers
Information is provided by JustWatch via the TMDb API for services on which the item is available for streaming, download, rent or buy. You *MUST* display the JustWatch logo and attribute this data as being from JustWatch whenever you use it.  


![](https://i.imgur.com/ORdr24P.png)

| Property | Description |
| :--- | :--- |
| Provider.X.Name | Name of the provider |
| Provider.X.Icon | Icon of the provider |
| Provider.X.Type | The format the provider has the item e.g. Rent, Buy, Flatrate |
| Provider.X.ID | The ID of the provider on JustWatch |


### Artwork
| Property | Description |
| :--- | :--- |
| icon | icon |
| poster | poster |
| thumb | thumb |
| fanart | fanart |
| discart | discart |
| clearart | clearart |
| clearlogo | clearlogo |
| landscape | landscape |
| banner | banner |

Note: Many of these artwork types are only available if the user enables Fanart TV lookups for the service monitor in TMDbH settings. Otherwise only artwork from TMDb is used (poster/fanart/thumb).

## Blur Monitor
TMDbHelper also provides a simple blur monitor.
```
Skin.ToggleSetting(TMDbHelper.EnableBlur)
```

### Source image
```
SetProperty(TMDbHelper.Blur.SourceImage,poster,Home)
```

| Key | Order of artwork used |
| :--- | :--- |
| thumb | Art(thumb) |
| poster | Art(tvshow.poster), Art(poster), Art(thumb) |
| fanart | Art(fanart), Art(thumb) |
| landscape | Art(landscape), Art(fanart), Art(thumb) |

The blurred artwork is taken from the active item in the service monitor. If you set a widget container ID property, it will take the source image for that item.

As of v2.4.37 it is possible to set a pipe `|` separated custom order of source artwork properties
```
SetProperty(TMDbHelper.Blur.SourceImage,Art(tvshow.fanart)|Art(fanart)|Art(tvshow.poster),Home)
```

### Fallback Source Image
```
SetProperty(TMDbHelper.Blur.Fallback,special://skin/extras/backgrounds/background.jpg,Home)
```
This image will be used for the blur if the specified source images are not available.

### Manual RunScript
```
RunScript(plugin.video.themoviedb.helper,blur_image=special://skin/extras/backgrounds/background.jpg)
```

### Output Blur Image
```
$INFO[Window(Home).Property(TMDbHelper.ListItem.BlurImage)]
$INFO[Window(Home).Property(TMDbHelper.ListItem.BlurImage.Original)]
```
Original contains the unblurred image to allow syncing of image change with blur

## Desaturate Monitor
Desaturate image. Usage is same as blur monitor

| Desaturate Monitor | |
| :--- | :--- |
| Enable | `Skin.ToggleSetting(TMDbHelper.EnableDesaturate)` |
| Source | `SetProperty(TMDbHelper.Desaturate.SourceImage,poster,Home)` |
| Fallback | `SetProperty(TMDbHelper.Desaturate.Fallback,path/image.jpg,Home)` |
| Output Image | `$INFO[Window(Home).Property(TMDbHelper.ListItem.DesaturateImage)]` |
| Original Image | `$INFO[Window(Home).Property(TMDbHelper.ListItem.DesaturateImage.Original)]` |

## Color Monitor
Match colors of image. Usage is same as blur monitor.
Outputs main colour of image and a complimentary triadic colour using a 120 degree hue shift.
Luminance and Saturation values can be fixed to a floating point value between 0.0 and 1.0

| Color Monitor | |
| :--- | :--- |
| Enable | `Skin.ToggleSetting(TMDbHelper.EnableColors)` |
| Source | `SetProperty(TMDbHelper.Colors.SourceImage,poster,Home)` |
| Fallback | `SetProperty(TMDbHelper.Colors.Fallback,path/image.jpg,Home)` |
| Fixed Luminance (0.0 - 1.0) | `Skin.SetString(TMDbHelper.Colors.Luminance,0.75)` |
| Fixed Saturation (0.0 - 1.0) | `Skin.SetString(TMDbHelper.Colors.Saturation,0.75)` |
| Output Main | `$INFO[Window(Home).Property(TMDbHelper.ListItem.Colors.Main)]` |
| Output Complimentary | `$INFO[Window(Home).Property(TMDbHelper.ListItem.Colors.Comp)]` |