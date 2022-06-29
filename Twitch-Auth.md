# Twitch Auth

## Authenticator
Navigate to the folder that contains [Twitch OAuth][tools]. You should also have a twitch [Client ID and Client Secret][client].

1. Start with copying the `config.json.template` file and name it `config.json`, open it for editing.
2. Copy your client ID and client secret into the appropriate fields in the config, keep the double quotes, then add the missing scopes:
```json
{
    "client": {
        "id": "PASTE CLIENT ID IN HERE",
        "secret": "PASTE CLIENT SECRET IN HERE"
    },
    "scope": [
        "bits:read",
        "chat:read",
        "chat:edit",
        "whispers:read",
        "whispers:edit",
        "channel:read:redemptions",
        "channel:read:subscriptions",
        "channel:manage:redemptions",
        "channel:manage:broadcast",
        "channel:manage:raids"
    ]
}
```
3. Run Command Prompt in the same folder as Twitch OAuth, then run the application with [Node.JS][tools] like this: `npm start`
4. Navigate to this page in your browser: <http://localhost:3030>
5. Go through authenticating with Twitch for the account for your channel. 
6. Copy and save the `refresh_token` from the response displayed in the browser. We will use this in the [Config][config] setup.
```json
TODO: FAKE RESPONSE
```

[tools]: ../wiki/prerequisites#tools
[client]: https://github.com/jeppevinkel/twitch-oauth#usage
[config]: ../wiki/config