The Widget is in practice a webpage, and all of its internal functionality runs as JavaScript. Below is a high level description of how the pipework goes.

# Events
A big part of what you set up if you want to use the widget, are the events. These represents something that will happen due to something occurring, and is the main way to add functionality.

## Triggers
Said events are triggered by, well, triggers. There are currently four kinds:

* `reward` -> Twitch reward redemptions.
* `command` -> Twitch chat commands with custom prefix and permissions.
* `cheer` -> When someone cheers on Twitch, a unique amount will be the trigger.
* `timer` -> A timer, can have initial delay, interval and limited trigger count.

## Actions
Something have to happen when an event is triggered right? These are the actions, and any or all of these can be triggered.

* `audio` -> Play back audio files, data or URLs
* `chat` -> Write message in chat
* `commands` -> Trigger multiple chat commands at an interval
* `discord` -> Post message to Discord
* `exec` -> Trigger key presses in any application or run custom URI scheme
* `label` -> Write value to a text file on disk that can be used in OBS
* `lights` -> Set the color of Philips Hue lights
* `obs` -> Toggle sources and filters in OBS
* `openVR2WS` -> Change SteamVR settings remotely with OpenVR2WS
* `pipe` -> Run an OpenVRNotificationPipe overlay
* `plugs` -> Toggle Philips Hue smart plugs (or lights)
* `screenshots` -> Trigger SuperScreenShotterVR or OBS screenshots
* `sign` -> Trigger HTML element that pops in with text and image
* `speech` -> Speak text with the TTS
* `web` -> Load a URL in the background, can be used for webhooks like IFTTT