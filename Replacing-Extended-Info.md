## Using TMDbHelper to Replace ExtendedInfo Script

With some custom window tricks, it is possible to use TMDbHelper to replace ExtendedInfo.

The basic implementation is as follows

#### Onclick Action for TMDbHelper Lists
```xml
<onclick>RunScript(plugin.video.themoviedb.helper,add_path=$INFO[ListItem.FolderPath],call_id=1150,prevent_del)</onclick>
```
This action adds the item's path to `$INFO[Window(Home).Property(TMDbHelper.Path.Current)]` and then calls `ActivateWindow(1150)`. You can change the call_id to any custom window ID that you wish to use.



#### Custom Window 1150
```xml
<?xml version="1.0" encoding="UTF-8"?>
<window type="window" id="1150">
    <defaultcontrol always="true">9999</defaultcontrol>
    <controls>
        <control type="button" id="9999">
            <onfocus>ReplaceWindow(1140)</onfocus>
        </control>
    </controls>
</window>
```
This window calls custom window 1140. The main purpose of this window is to first unload 1140 from memory, forcing it to be reloaded when it is called. Again, you can use any custom window ID that you wish.

#### Custom Window 1140
```xml
<?xml version="1.0" encoding="UTF-8"?>
<window type="window" id="1140">
    <defaultcontrol always="true">9999</defaultcontrol>
    <controls>
        <control type="list" id="9999">
            <width>1</width>
            <height>1</height>
            <left>-1000</left>
            <top>-1000</top>
            <onfocus condition="!Integer.IsEqual(Container(9999).NumItems,0) + !Container(9999).IsUpdating + !String.IsEmpty(Window(Home).Property(TMDbHelper.Path.Current))">Action(Info)</onfocus>
            <onfocus condition="[Integer.IsEqual(Container(9999).NumItems,0) | Container(9999).IsUpdating] + !String.IsEmpty(Window(Home).Property(TMDbHelper.Path.Current))">AlarmClock(doinfo,SetFocus(9999),00:01,silent)</onfocus>
            <onfocus condition="String.IsEmpty(Window(Home).Property(TMDbHelper.Path.Current))">Action(Back)</onfocus>
            <itemlayout />
            <focusedlayout />
            <content limit="1" target="videos">$INFO[Window(Home).Property(TMDbHelper.Path.Current)]</content>
        </control>
    </controls>
</window>
```
This window has a hidden list with TMDbHelper.Path.Current as added by our onclick action above. It sits in a focus loop until the item loads and then calls Action(Info) to open the info dialog.



#### DialogVideoInfo
```xml
<onunload condition="!String.IsEmpty(Window(Home).Property(TMDbHelper.Path.Current))">RunScript(plugin.video.themoviedb.helper,del_path,call_id=1150)</onunload>
```
Finally, in DialogVideoInfo you need an onunload condition to clear the path on back. This action deletes the path in TMDbHelper.Path.Current and replaces it with the previous path held in the path history.


#### Additional Person Info Page
If you wish to add paths for people, you will need to create a fake person information dialog. Look at the implementation in Arctic Zephyr 2 for ideas: https://github.com/jurialmunkey/skin.arctic.zephyr.2/blob/master/1080i/Custom_1136_TMDB_Info.xml


#### Additional Script Functions
See the [Script Functions Wiki Page](https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Script-Functions) for more details on the script functions.
