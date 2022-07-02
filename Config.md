The main way to set the widget up is through the config files. These reside in `src/_configs` and are all `*.ts` files.

# Config Loading
Using various symbols in the config names will make them load at various times, these are possible to customize in `config.php`.

* `-` Will be loaded before the main `config.ts`, e.g. `config-before.ts`
* `+` Will be loaded after the main `config.ts`, e.g. `config+after.ts`
* `=` Will be loaded last if referenced in the `config` URL-param, e.g. `index.php?config=other` will load `config=other.ts`

# Merging Values
If you want to extend something, you can spread the contents and merge it in a new object or array. See examples below.
```ts
const obj = {one: 1, two: 2}
const obj2 = {...obj, two: 11, three: 3}
// obj2 is now {one: 1, two: 11, three: 3}

const arr = [1, 2, 3]
const arr2 = [...arr, 4, 5, 6]
// arr2 is now [1, 2, 3, 4, 5, 6]
```

## Stuff, remnants from OAuth page.

, and if you want a separate bot to write in chat, do this twice, once for the channel owner and once for the chat bot. Insert the tokens in the credentials part of the config that resides here: `src/_configs/config.ts`

As a side note, the tokens in the config will not get updated, they are used for initially getting new tokens that are written to `_settings/twitch_tokens.csv`, and those are the ones that will be used in the future.

You might want to repeat this with a bot account if you want that for writing in Twitch chat.

That's it, the Widget will refresh the tokens every time you run it to allow for as long downtime as possible between sessions.  
**Observe**: If you run the widget for longer than 24 hours, the access token might have expired, which means you should reload the widget for things to work.
