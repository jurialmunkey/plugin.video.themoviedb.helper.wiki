TMDbHelper provides a number of script functions

```
RunScript(plugin.video.themoviedb.helper,FUNCTION)
```

| Function | Description |
| :--- | :--- |
| `authenticate_trakt` | Force Trakt authenticate dialog |
| `revoke_trakt` | Logout of Trakt and revoke authentication. Useful if you need to login to another Trakt account temporarily. |
| `split_value=$INFO[]` | Will split a `/` separated info label into window properties. Sets as `Window(Home).Property(TMDbHelper.Split.X)` where X is the index starting at 0. Optionally add `,property=PROPERTYNAME` to determine the property name. Optionally add `,separator=SEPARATORSTRING` to change the separator used to split. |
| `kodi_setting=SETTING` | Retrieve a Kodi setting value via JSON RPC. Sets the setting value to `Window(Home).Property(TMDbHelper.KodiSetting)`. Optionally add `,property=PROPERTYNAME` to determine the property name. |
| `get_player_audiostreams` | Retrieve the subtitle and audiostreams available for the currently playing video. Sets `Window(Home).Property(TMDbHelper.Subtitles|AudioStreams.X.PROPERTY)` where PROPERTY can be 'bitrate', 'channels', 'codec', 'index', 'isdefault', 'isimpaired', 'isoriginal', 'language', 'name', 'samplerate'. Also sets `TMDbHelper.Subtitles|AudioStreams.CurrentIndex|Total` |
| `set_player_subtitle=INDEX` | Set the currently playing video to use the subtitle at INDEX |
| `set_player_audiostream=INDEX` | Set the currently playing video to use the audiostream at INDEX | 
| `sync_trakt` | Pop-up the sync_trakt context menu (add/remove to watchlist/history etc.). Takes standard query params https://github.com/jurialmunkey/plugin.video.themoviedb.helper/wiki/Lists-Related#lookup-parameters (separate script params with commas - i.e. replace `&amp;` with `,`). |
