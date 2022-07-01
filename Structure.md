The Widget is in practice a webpage, and all of its internal functionality runs as JavaScript. Below is a high level description of how the pipework goes.

# Events
A big part of what you set up if you want to use the widget, are the events. These represents something that will happen due to something occurring, and is the main way to add functionality.

## Triggers
Said events are triggered by, well, triggers. There are currently four kinds:
1. Twitch rewards
2. Twitch chat commands
3. Twitch cheering
4. A timer

## Actions
Something have to happen when an event is triggered right? These are the actions, and any or all of these can be triggered.
1. `audio` - Play back audio files, data or URLs
2. `chat` - Write message in chat
3. `commands` - Trigger multiple chat commands at an interval
4. `discord` - Post message to Discord
5. `exec` - Trigger key presses in any application or run custom URI scheme
6. `label` - Write value to a text file on disk that can be used in OBS
7. `lights` - Set the color of Philis Hue lights
8. `obs` - Toggle sources and filters in OBS
9. `openVR2WS` - Change SteamVR settings remotely with OpenVR2WS
10. `pipe` - Run OpenVRNotificationPipe overlay
11. `plugs` - Toggle Philips Hue smart plugs (or lights)
12. `screenshots` - Trigger SuperScreenShotterVR or OBS screenshots
13. `sign` - Trigger HTML element that pops in with text and image
14. `speech` - Speak text with the TTS
15. `web` - Load a URL in the background, can be used for webhooks like IFTTT