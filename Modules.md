# ChannelStore
**code**: `BdApi.Webpack.getModule(e=>e.getCurrentlySelectedChannelId)`

**returns**:
* [getChannelId: ƒ (e)](https://github.com/unknown81311/BetterDiscord-Lookup-API/wiki/Modules#getChannelId)
* getCurrentlySelectedChannelId: ƒ (e)
* getLastChannelFollowingDestination: ƒ ()
* getLastSelectedChannelId: ƒ (e)
* getLastSelectedChannels: ƒ (e)
* getMostRecentSelectedTextChannelId: ƒ (e)
* getVoiceChannelId: ƒ ()

## getChannelId
**code**: `this.getChannelId`

**description**:<br>
gets the last Snowflake ID the client has visited<br>
if argument no.1 is used it will return the last channel visited in the guild 

**arguments**:
1. <string, guild Snowflake, optional>

# Forum toolbar
**code**: `BdApi.Webpack.getModule((_) => Object.values(_).some((v) => v?.FORUM_TOOLBAR))`

**returns**:
* TW: Object
* WO: ƒ C(e,t,n,i)
* Ym: ƒ b(e,t,n,i,r)
* iV: ƒ A(e)
* [rU: ƒ S(e,t,n)](https://github.com/unknown81311/BetterDiscord-Lookup-API/wiki/Modules#ru-message-emoji-reaction)
* wX: ƒ T(e,t)

## rU (message emoji reaction)
**code**: `this.rU`

**arguments**:
1. <string, channel Snowflake>
2. <string, message Snowflake>
3. `{id: <string, emoji ID>, name: <string, emoji ID>, animated: <boolean, true/false, optional>}`

# message function thing please fix idk
**code**: `BdApi.Webpack.getModule(m => m.ZP && m.ZP.name === "m")`

**returns**:
* Z0: ƒ d(e)
* [ZP: ƒ (e)](https://github.com/unknown81311/BetterDiscord-Lookup-API/wiki/Modules#ZP-MiniPopover)
* zx: ƒ p(e)

## ZP (MiniPopover)
**code**: `this.ZP`

**arguments**:
1. {children:[<null, unknown?>,<reactElement, unknown?>]}