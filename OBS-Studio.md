1. It is presumed you are running [OBS Studio](https://obsproject.com/) to manage your stream, it's optional though and most things in the widget will still work, only the remote control of OBS will not.
2. Install the [OBS-Websocket](https://github.com/obsproject/obs-websocket/releases) plugin for OBS Studio.
3. Open the settings for the plugin in the OBS application: `Tools > WebSockets Server Settings`
4. Check `Enable WebSockets Server` and `Enable authentication` if needed.
5. Supply a password which you also copy into the config for this widget.
6. Add `http://localhost/streaming_widget/` as `Browser Source` in OBS.