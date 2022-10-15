## Scripted Recommendations

TMDbHelper v5+ provides a scripted recommendations window as an alternative to the [call_auto/add_path method](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Replacing-Extended-Info) of replacing extended info. Note that the two methods cannot be mixed as their respective window management routines will conflict.

The recommendations window provides a way to combine Kodi's native info dialog with a more traditional scripted recommendations dialog similar to extended info without forcing a default layout.

The main benefits of the script window are faster widget loading and display times. Additionally, the recommendations window automatically handles window management and provides a more natural backtracking.


## Setup

### Background window

The recommendations window requires a custom window to act as the background layer behind the info dialog. This window should contain whatever you would normally include for the background of your media windows. There are no required controls or restrictions on what you place in this window.

Any window ID can be used for this window (I'm using 1191 here). This window will be active as the background window layer behind the info dialog whilst the recommendations script is actively managing the info dialog windows.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<window type="window" id="1191">
    <controls>
        <include>Background_Main</include>
    </controls>
</window>
```

### Recommendations dialog

The recommendations dialog is a separate window which will contain all the related widget lists for your info dialog. It is activated via a runscript command. Create a dialog in your skin called script-tmdbhelper-recommendations.xml and add some empty lists with unique IDs to it. These lists will be filled by the script when we call it. The lists should not have any onclick actions or similar as these will be managed by the script.

There are no restrictions or required controls in this window. You can add as many or few lists as you require, and in whatever configuration that you like. In the below example I have created two lists inside a grouplist but this is merely an example.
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

### Running the script

The recommendations dialog is called from the info dialog via a RunScript command.

```
Runscript(plugin.video.themoviedb.helper,recommendations=5000|info=cast|true|info,window_id=1191,tmdb_type=movie,tmdb_id=348)
```

#### window_id
This is the custom window we created above and will be opened to act as the background for the info dialog

#### tmdb_type | tmdb_id
These are the details of the item that the recommendations lists will be based upon. Standard [lookup query params](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Additional-Params#lookup-parameters) can be used here if the tmdb_id is not known.

#### recommendations
These are the lists which will be added to the recommendataions dialog in the IDs we specified. Additional lists can be defined by adding a `||` separator. 
```
list_id(int)|paramstring(str)|related(bool)|action(str)
```

Example:
```
recommendations=5000|info=cast|true|info||5001|info=similar|true|play
```

This will add the cast to container 5000 and the similar to container 5001.

The `related` boolean set to true automatically adds the lookup params from the main item.
Example: `info=cast` becomes `info=cast&tmdb_type=movie&tmdb_id=348` in this case.
Set the boolean to false if the list is not related to the main item.

Additionally, some standard params are added to all lists
`&nextpage=false&fanarttv=false&cacheonly=true`

The `action` param can be `info|play|browse|text` or a standard Kodi builtin.

**TBC**