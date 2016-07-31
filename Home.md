#Welcome to the PogoLocationFeeder wiki!
![](https://dl.dropboxusercontent.com/s/myyeb0gckikaqi7/snipr.jpg?dl=0)

Brought to you by 5andr0 and Ilses
---
# About
This is a standalone server that will scrape messages containing Pokémon to snipe from a Discord channel. It will parse those messages and broadcast them to connected clients as JSON objects. 

NOTE: Client integration with NecroBot supported as of 4.0 release.

PogoLocationFeeder (PogoLoco) is designed to interface with [MobBot](https://github.com/PocketMobsters/PokeMobBot/wiki/) / [NecroBot](https://github.com/NecronomiconCoding/NecroBot/wiki) to allow it to automatically snipe Pokémon posted to dedicated Discord sniper channels.

The wikis of both these respective projects have configurations guides that explain client-side sniping settings.

---
# How to Configure

---
## Server
After building the project and running the executable for the first time, follow the on-screen instructions and fill out the config.json file. Make sure you connect your discord account with [NecroBot](https://discord.gg/VsVrjgr) and [PokemonGo Rare Hunting](https://discord.gg/sTQBGpm) first.

Here's a config example:
```json
{
  "ServerChannels": [
    "coord-bot",
    "coords_bot",
    "coordsbots",
    "90_plus_iv",
    "90plus_ivonly",
    "rare_spottings",
    "high_iv_pokemon",
    "rare_pokemon"
  ],
  "DiscordToken": "<if you're listening with a bot, insert token here and set useToken to true; otherwise leave blank>",
  "Port": 16969,
  "useToken": false,
  "DiscordUser": "discord_mail",
  "DiscordPassword": "discord_pwd",
  "usePokeSnipers": true
}
```
---
## Client
NecroBot's config.json file contains the following relevant options:
```json
  "SnipeAtPokestops": true,
  "MinPokeballsToSnipe": 0,
  "SnipeLocationServer": "<set this to the configured server>",
  "SnipeLocationServerPort": <integer port of the configured server>,
  "UseSnipeLocationServer": true,
  "UseTransferIVForSnipe": <true/false. Note that this will SKIP sniping Pokémon below your transfer IV setting>,
  "MinDelayBetweenSnipes": 5000,

  "PokemonToSnipe": {
    "Locations": [ 
      {  
         "Latitude": "<This feature checks additional locations...>",  
         "Longitude": "<...other than those used by this bot>"
      }
    ], 
    "Pokemon": [
      "<List of Pokémon the bot is allowed to snipe>",
      "Mewtwo"
    ]
  }
```

---

###Additional Information

NOTE: Current GTX pathing in NecroBot does not give ample time to the sniper task. I will update this message when the logic is fixed.

A reasonable default list of NecroBot config.json sniper settings may be found at: [Ilses' PokeSnipe List V1.3](http://pastebin.com/a8pqCiex)

---

###Contact
Discord: @Ilses#9123

Make sure to report any #Welcome to the PogoLocationFeeder wiki!
![](https://dl.dropboxusercontent.com/s/myyeb0gckikaqi7/snipr.jpg?dl=0)

Brought to you by 5andr0 and Ilses
---
# About
This is a standalone server that will scrape messages containing Pokémon to snipe from a Discord channel. It will parse those messages and broadcast them to connected clients as JSON objects. 

NOTE: Client integration with NecroBot supported as of 4.0 release.

PogoLocationFeeder (PogoLoco) is designed to interface with [MobBot](https://github.com/PocketMobsters/PokeMobBot/wiki/) / [NecroBot](https://github.com/NecronomiconCoding/NecroBot/wiki) to allow it to automatically snipe Pokémon posted to dedicated Discord sniper channels.

The wikis of both these respective projects have configurations guides that explain client-side sniping settings.

---
# How to Configure

---
## Server
After building the project and running the executable for the first time, follow the on-screen instructions and fill out the config.json file. Make sure you connect your discord account with [NecroBot](https://discord.gg/VsVrjgr) and [PokemonGo Rare Hunting](https://discord.gg/sTQBGpm) first.

Here's a config example:
```json
{
  "ServerChannels": [
    "coord-bot",
    "coords_bot",
    "coordsbots",
    "90_plus_iv",
    "90plus_ivonly",
    "rare_spottings",
    "high_iv_pokemon",
    "rare_pokemon"
  ],
  "DiscordToken": "<if you're listening with a bot, insert token here and set useToken to true; otherwise leave blank>",
  "Port": 16969,
  "useToken": false,
  "DiscordUser": "discord_mail",
  "DiscordPassword": "discord_pwd",
  "usePokeSnipers": true
}
```
---
## Client
NecroBot's config.json file contains the following relevant options:
```json
  "SnipeAtPokestops": true,
  "MinPokeballsToSnipe": 0,
  "SnipeLocationServer": "<set this to the configured server>",
  "SnipeLocationServerPort": <integer port of the configured server>,
  "UseSnipeLocationServer": true,
  "UseTransferIVForSnipe": <true/false. Note that this will SKIP sniping Pokémon below your transfer IV setting>,
  "MinDelayBetweenSnipes": 5000,

  "PokemonToSnipe": {
    "Locations": [ 
      {  
         "Latitude": "<This feature checks additional locations...>",  
         "Longitude": "<...other than those used by this bot>"
      }
    ], 
    "Pokemon": [
      "<List of Pokémon the bot is allowed to snipe>",
      "Mewtwo"
    ]
  }
```

---

###Additional Information

NOTE: Current GTX pathing in NecroBot does not give ample time to the sniper task. I will update this message when the logic is fixed.

A reasonable default list of NecroBot config.json sniper settings may be found at: [Ilses' PokeSnipe List V1.3](http://pastebin.com/a8pqCiex)

---

###Contact
Discord: @Ilses#9123

Make sure to report any issues you encounter on our [issue tracker](https://github.com/5andr0/PogoLocationFeeder/issues)!