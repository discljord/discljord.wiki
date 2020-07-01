Discord sends a lot of data to bots connected via the gateway (assuming the proper intents are applied), and a large portion of that data can be cached to help prevent the need to repeatedly request information from the REST API. Discljord provides two functions in the `discljord.events.state` namespace to allow caching of this information to happen automatically: `caching-middleware`, and `caching-transducer`, the purposes of which are outlined below.

Both functions take a user-created atom which must contain a map, and the result will cache data received from Discord in keys of this map when given events. The `caching-middleware` is intended to be used to create a middleware which can be wrapped around a handler provided by the user, while `caching-transducer` is intended to be put as a transducer onto the events channel which is then passed to `discljord.connections/connect-bot!` during bot creation, and allows caching to take place separately from your event processing code (especially in such a case as you are not using discljord event handlers).

The state map will have the following keys added to it as events are received from Discord to facilitate them:
 - `:discljord.events.state/bot`: the user object for the bot itself; no intents are required
 - `:discljord.events.state/guilds`: a map from guild ids to guild objects; the `:guilds` intent is required
 - `:discljord.events.state/users`: a map from user ids to user objects; contains only the bot user unless `:guild-presences` is specified
 - `:discljord.events.state/private-channels`: a map from channel id to direct or group message channel objects; requires the `:direct-messages` intent

The guild objects stored in `:discljord.events.state/guilds` are modified slightly from those specified in Discord's documentation. Each key of `:members`, `:channels`, and `:roles` are not vectors, but instead maps from object id to object map. Member objects are modified in that the `:user` maps to the id of the user, not the user object itself (the user object itself can be found in the `:discljord.events.state/users` key of the state map).

If the `:guild-voice-states` intent is specified, then a `:voice` key will be added as it is received to the pertinent user.

The complete list of intents that discljord will cache information from is below:
 - `:guilds`
 - `:guild-members`
 - `:guild-emojis`
 - `:guild-voice-states`
 - `:guild-presences`
 - `:guild-messages`
 - `:direct-messages`

If not all of these intents are supplied (and often they won't be), the information won't be cached and may need to be requested explicitly via the REST API.