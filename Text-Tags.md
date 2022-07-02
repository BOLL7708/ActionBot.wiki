For many of the strings used in the events, there will be automatic replacement of a range of tags.  
If you bump into a string where you want to use a tag and it doesn't work, please report an [issue](../issues). 

# How to Use
In a string, insert any of the tags listed below, e.g. `%targetName is playing %targetGame!` or `%userName cheered: %userBits!`.

# Available Tags

## User
These tags are available if a user triggered the event and relate to the user that did said triggering:

* `%userLogin` The user's login name, all lower caps.
* `%userName` The user's display name with case intact.
* `%userTag` The user's username as a user tag.
* `%userInput` The user's input, from reward or chat.
* `%userNumber` The user's input parsed to number or NaN if it wasn't a number.
* `%userWord` The user's input truncated to the first word.
* `%userBits` The user's cheered bit amount.
* `%userBitsTotal` The user's historial total bits cheered.

## Game
These tags are availalbe If there currently is a Steam game that is played:

* `%gameId` The game's app ID.
* `%gamePrice` The game's price.
* `%gameLink` The game's store URL.
* `%gameName` The game's name.
* `%gameInfo` The game's short description.
* `%gameDeveloper` The game's developer(s).
* `%gamePublisher` The game's publisher(s).
* `%gameBanner` The game's header image URL.
* `%gameRelease` The game's release date.

## Target
These tags are available if a target is detected, which means there's a valid Twitch account either as a user @tag, a channel link or just the first word in the input:

* `%targetLogin` The target's login name, all lower caps.
* `%targetName` The target's display name with case intact.
* `%targetTag` The target's username as a tag.
* `%targetGame` The target's last played game on Twitch.
* `%targetTitle` The target's last stream title from Twitch.
* `%targetLink` The link to the target's Twitch channel.