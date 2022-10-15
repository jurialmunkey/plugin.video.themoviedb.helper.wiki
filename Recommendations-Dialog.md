## Scripted Recommendations

TMDbHelper v5+ provides a scripted recommendations window as an alternative to the [call_auto/add_path method](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Replacing-Extended-Info) of replacing extended info. Note that the two methods cannot be mixed as the window management routines will conflict.

The recommendations window provides a way to combine Kodi's native info dialog with a more traditional scripted recommendations dialog similar to extended info without forcing a default layout.

The main benefits of the script window are faster widget loading and display times. Additionally, the recommendations window automatically handles window management and provides a more natural backtracking.


## Setup

### Background window

The recommendations window requires a custom window to act as the background layer behind the info dialog. This window should contain whatever you would normally include for the background of your media windows. There are no required controls or restrictions on what you place in this window.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<window type="window" id="1191">
    <controls>
        <include>Background_Main</include>
    </controls>
</window>
```

Any window ID can be used for this window (I'm using 1191 here). This window will be active as the background window layer behind the info dialog whilst the recommendations script is actively managing the info dialog windows.


### Recommendations dialog

The recommendations dialog is a separate window which will contain all the related widget lists for your info dialog. It is activated via a runscript command. Create a dialog in your skin called script-tmdbhelper-recommendations.xml and add some empty lists with unique IDs to it. These lists will be filled by the script when we call it. The lists should not have any onclick actions or similar as these will be managed by the script.


```
script-tmdbhelper-recommendations.xml
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<window type="dialog">
    <defaultcontrol always="true">6000</defaultcontrol>
    <controls>
        <control type="grouplist" id="6000">
            <control type="list" id="5000">
                <include>MyPosterListDefinition</include>
            </control>
            <control type="list" id="5001">
                <include>MyPosterListDefinition</include>
            </control>
        </control>
    </controls>
</window>
```

There are no restrictions or required controls in this window. You can add as many or few lists as you require, and in whatever configuration that you like. In the above I have created two lists inside a grouplist but this is merely an example.


### Running the script

The recommendations dialog is called from the info dialog via a RunScript command.

```
Runscript(plugin.video.themoviedb.helper,recommendations=5000|info=cast|true|info,window_id=1191,tmdb_type=movie,tmdb_id=348)
```

| Param | Required | Description |
| :--- | :--- | :--- |
| window_id={id} | Required | The id of the base window to be used as the background |
| tmdb_type={type}<br>tmdb_id={id} | Required | Details of the item the recommendations window will be based upon.<br>Standard [lookup query params](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Additional-Params#lookup-parameters) can be used here if the tmdb_id is not known. |
| recommendations={id\|endpoint\|related\|action} | Required | The definition of the lists to load. Separate multiple list definitions by using a double pipe `\|\|` <br>See below section for further details. |
| context={builtin} | Optional | The Kodi builtin to call when contextmenu button is pressed e.g. `context=SetFocus(9000)` will set focus to control 9000 when the contextmenu button is pressed. If omitted the contextmenu button will perform same action as select |
| setproperty={name} | Optional | Sets `Window(Home).Property(TMDbHelper.{name})` to True when the user clicks an item to open a new info dialog. Can be useful if you need to set a property to trigger a specific type of animation |
| winprop_{name}={value} | Optional | Sets the local `Window.Property({name})` for the recommendations dialog. Can add as many as you like e.g. `winprop_genre=$INFO[ListItem.Genre],winprop_studio=$INFO[ListItem.Studio]` will set the genre and studio from the info dialog to the recommendations dialog `Window.Property(genre)` and `Window.Property(studio)` |


#### Recommendations Params

`recommendations=id|endpoint|related|action`

| Param | Description |
| :--- | :--- |
| id | Content will be added to this list ID in `script-tmdbhelper-recommendations.xml` |
| endpoint | Content will be retrieved from this info= endpoint. Any TMDbHelper info= path can be used. |
| related | Set to true when using a [related list endpoint](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Related) to automatically add the item lookup params to the path |
| action | The action to perform when the user clicks an item in the list. Can be `info` `play` `browse` `text` or a Kodi builtin command. |



Example
```
recommendations=5000|info=cast|true|info||5001|info=similar|true|play
```

Adds info=cast to the list id="5000" and info=similar to the list id="5001". When a user clicks a cast member the info will open. When the user clicks a similar movie it will play. 

The related boolean is set to "true" because we want the lookup params to be added to both paths. Additionally, some standard params are added to all lists `&nextpage=false&fanarttv=false&cacheonly=true`

`info=cast` becomes `plugin://plugin.video.themoviedb.helper/?info=cast&tmdb_type=movie&tmdb_id=348&nextpage=false&fanarttv=false&cacheonly=true`

The `action` param can be `info|play|browse|text` or a standard Kodi builtin.

**TBC**