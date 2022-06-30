# Prerequisites

## Mandatory Software

### Webserver
1. [XAMPP][xampp] - Download and install.

### Tools
A majority of the project is written in TypeScript, this needs to be transpiled into JavaScript to run as a browser source, this is what we need to accomplish that.
1. [Node.JS][nodejs] - Comes with NPM that we need, and Node is needed to run Jeppe's auth tool.
    1. [TypeScript][typescript] - Can be installed with NPM using: `npm install -g typescript`
2. [Visual Studio Code][vsc] (or equivalent alternative) - An IDE that we will edit configs with and which builds TypeScript.
3. Clone or download [this repository][repo] - The master branch is usually the last stable release.
4. Clone or download [Twitch OAuth][auth] - Jeppe's Twitch Authenticator that we will use to get tokens for Twitch features like chat, rewards and category.
5. [PowerShell][powershell]

## Optional Software

### Recommended Tools
1. [OBS Studio](https://obsproject.com/) - For streaming video to Twitch, can be remote controlled by the widget.
    1. [OBS Websocket Plugin 4.x](https://github.com/obsproject/obs-websocket/releases) - Note, the widget currently uses the 4.x version.
2. [7-Zip](https://www.7-zip.org/) - For the backup scripts to work, put the program folder in your PATH environment variable.
3. [AutoIt v3](https://www.autoitscript.com/site/autoit/downloads/) - Used to trigger key presses in applications.
4. [Fork](https://git-fork.com/) - If you want a nice interface to manage Git, this is what I use, you can keep to the console commands if you want to though.

### VR Applications
If you are streaming with SteamVR, these VR applications will enable a lot of features to be used in the widget.  
Note: Be sure to put them in a place you want to keep them in before running them the first time, as SteamVR registers their location at that point.
1. [OpenVRNotificationPipe](https://github.com/BOLL7708/OpenVRNotificationPipe) - For overlay popups in VR.
2. [SuperScreenShotterVR](https://github.com/BOLL7708/SuperScreenShotterVR) - For triggering VR screenshots.
3. [OpenVR2WS](https://github.com/BOLL7708/OpenVR2WS) - Provides SteamVR data, like the currently running app.

## Keys & Tokens
### Mandatory
* [Twitch Dev Application](https://dev.twitch.tv/console/apps) - A Client ID and Client Secret are needed, create a Broadcaster Suite (or similar) application with a URL set to: `http://localhost:3030/auth/twitch/callback`
### Optional
1. [Google Cloud Platform - Text to Speech](https://cloud.google.com/text-to-speech) - An API key is needed if you want the widget to speak, free for 1 million characters/month.
2. [Steam Web API](https://steamcommunity.com/dev/apikey) - An API key is needed for non-VR game detection as well as Steam achievement tracking.

[xampp]: https://www.apachefriends.org
[nodejs]: https://nodejs.org/
[typescript]: https://www.typescriptlang.org/download/
[vsc]: https://code.visualstudio.com/
[repo]: https://github.com/BOLL7708/streaming_widget.git
[auth]: https://github.com/jeppevinkel/twitch-oauth.git
[powershell]: https://github.com/PowerShell/PowerShell
