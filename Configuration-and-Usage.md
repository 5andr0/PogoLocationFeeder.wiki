PogoLocationFeeder is brought to you by 5andr0 and Ilses

![](https://dl.dropboxusercontent.com/s/myyeb0gckikaqi7/snipr.jpg?dl=0)

PogoLocationFeeder (PogoLoco, PogoFeeder) is designed to interface with [NecroBot](https://github.com/NecronomiconCoding/NecroBot/wiki) (and recent forks thereof) to allow it to automatically snipe Pokémon posted to dedicated Discord sniper channels (among other locations).

---
# How to Configure

Building from source will always keep you up-to-date with the latest features and bugfixes. That said, the latest release may also be found on the [releases page](https://github.com/5andr0/PogoLocationFeeder/releases/latest).

---
## Server
After building the project and running the executable for the first time, follow the on-screen instructions and fill out the config.json file. Make sure you connect your discord account with [NecroBot](https://discord.gg/VsVrjgr) and [PokemonGo Rare Hunting](https://discord.gg/sTQBGpm) first.

Here's a config example:
```json
{
  "Port": 16969,
  "usePokeSnipers": true,
  "useTrackemon": true
}
```

You should only need to run a single server for all of your local bots.

NOTE that the discord_channels.json file is for **id --> name translation only**, and should not be modified. Please PM us if you would like a channel to be added to the feed. We will be working toward a cleaner update solution.

---
## Client

Your client's wiki should contain a configurations guides that better explains client-side sniping settings. Here is a brief overview of common settings:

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

A reasonable default list of NecroBot config.json sniper settings may be found at: [Ilses' PokeSnipe List V1.3](http://pastebin.com/a8pqCiex)

You might wish to remove most (or all) of the locations unless feed data is insufficient.

---

###Contact
Discord: @Ilses#9123

Make sure to report any issues you encounter on our [issue tracker](https://github.com/5andr0/PogoLocationFeeder/issues)!