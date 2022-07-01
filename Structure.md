# Structure WIP

The Widget is in practice a webpage, and all of its internal functionality runs as JavaScript. Below is a high level description of how the pipework goes.

## Events
A big part of what you set up if you want to use the widget, are the events. These represents something that will happen due to something occurring, and is the main way to add functionality.

### Triggers
Said events are triggered by, well, triggers. There are currently four kinds:
1. Twitch rewards
2. Twitch chat commands
3. Twitch cheering
4. A timer

### Actions
Something have to happen when an event is triggered right? These are the actions, and any or all of these can be triggered.
1. `audio` - Play back audio files, data or URLs
2. `audioUrl` - 
3. chat
4. commands
5. discord
6. exec
7. label
8. lights
9. obs
10. openVR2WS
11. pipe
12. plugs
13. screenshots
14. sign
15. speech
16. web
```

Modulues
States
Callbacks
Settings

// Events have triggers and actions.
Events
    Options
    Triggers
        Rewards
        Commands
        Cheers
    Actions
        Pipe
        OBS
        Chat
        Speech
        ... to be continued.
```