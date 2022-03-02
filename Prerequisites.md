# Prerequisites

## General
1. [OBS Studio](https://obsproject.com/) - For streaming video to Twitch.
    1. [OBS Websocket Plugin 4.x](https://github.com/obsproject/obs-websocket/releases) - Note, the widget currently uses the 4.x version.
2. [7-Zip](https://www.7-zip.org/) - For the backup scripts to work, put the program folder in your PATH environment variable.
3. [AutoIt v3](https://www.autoitscript.com/site/autoit/downloads/) - Used to trigger key presses in applications.
4. [Fork](https://git-fork.com/) - If you want a nice interface to manage Git, this is what I use, you can keep to the console commands if you want to though.

## Webserver
1. [XAMPP](https://www.apachefriends.org) - Download and install.

## VR
As a side note, I made all of these. Make sure to put them in a place you want to keep them in before running them the first time, as SteamVR registers their location at that point.
1. [OpenVRNotificationPipe](https://github.com/BOLL7708/OpenVRNotificationPipe) - For overlay popups in VR.
2. [SuperScreenShotterVR](https://github.com/BOLL7708/SuperScreenShotterVR) - For triggering VR screenshots.
3. [OpenVR2WS](https://github.com/BOLL7708/OpenVR2WS) - Provides SteamVR data, like the currently running app.

## Build it
A majority of the project is written in TypeScript, this needs to be transpiled into JavaScript to run in a browser source, this is what we need to do that.
1. [Node.JS](https://nodejs.org/) - Comes with NPM that we need, and Node is needed to run Jeppe's auth tool.
    1. [TypeScript](https://www.typescriptlang.org/download/) - Can be installed with NPM using: `npm install -g typescript`
2. [Visual Studio Code](https://code.visualstudio.com/) - The IDE that we will edit configs with and which runs TypeScript.
3. [PowerShell 6 or higher](https://github.com/PowerShell/PowerShell/releases/) - Needed to run the install script for the widget, pick the latest non-preview release.
5. Clone [this repository](https://github.com/BOLL7708/streaming_widget.git) - The master branch is usually the last stable release.
6. Clone [Twitch OAuth](https://github.com/jeppevinkel/twitch-oauth.git) - Jeppe's Twitch Authenticator that we will use to get tokens for Twitch features like chat, rewards and category.

## Keys & Tokens
1. [Google Cloud Platform - Text to Speech](https://cloud.google.com/text-to-speech) - An API key is needed if you want the widget or chat to speak, free for 1 million characters/month.
2. [Steam Web API](https://steamcommunity.com/dev/apikey) - An API key is needed for non-VR game detection as well as Steam achievement tracking.
3. [Twitch Application](https://dev.twitch.tv/console/apps) - A Client ID and Client Secret are needed, create a Broadcaster Suite (or similar) application here with a URL set to: `http://localhost:3030/auth/twitch/callback`