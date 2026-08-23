# poe2-team-filter

This page exists so that operators of the data sources this client uses can find out who is
calling them, how often, and why. If you run one of those services and want the client to stop
or to behave differently, open an issue here — it will be acted on.

The client sends this identification with every request:

```
User-Agent: poe2-team-filter/<version> (+https://github.com/H0lder80/poe2-team-lootfilter)
```

## What it does

It is a private loot filter generator for **Path of Exile 2**, used by a small group of friends
who play together. Once a day it reads public market data, works out which item bases are worth
at least one Divine Orb, and writes those value tiers into a `.filter` file so that everyone in
the group sees the same items highlighted in game.

It is not a trading tool, not a bot, and not a service. It does not interact with the game
client in any way: no process inspection, no memory access, no input automation, no changes to
game files. Its only output is a text file that Path of Exile 2 reads by itself.

## What it requests

One run per day, in the morning, with a random delay of 0–120 seconds before the first request
so that many independent installations would not arrive at the same instant.

| Source | Requests per run | What is read |
|---|---:|---|
| poe.ninja | 11 | league list, currency overview, nine unique-item overviews |
| POE2 Scout | league list + one paginated pass per unique category | unique item prices and base types |
| GGG Currency Exchange | 1 | the hourly public trade digest, for the Divine Orb rate |

The nine poe.ninja overview types are `UniqueWeapons`, `UniqueArmours`, `UniqueAccessories`,
`UniqueFlasks`, `UniqueCharms`, `UniqueJewels`, `UniqueSanctumRelics`, `UniqueTablets` and
`PrecursorTablets`.

That is the entire footprint. There is no polling loop, no retry storm, and no second run.

## How it tries to be a good citizen

- **Conditional requests.** Responses are stored with their `ETag`, and the next run sends
  `If-None-Match`. When nothing changed, the answer is `304 Not Modified` and no payload is
  transferred at all.
- **One request per endpoint per day.** Results are cached locally; nothing is fetched twice
  within a run.
- **Retries are bounded** against an overall time budget, with exponential backoff. A failing
  source is not hammered — the run continues with the remaining sources and records lower
  confidence for that day.
- **No scraping of the trade endpoints.** The official trade site is deliberately not used. Only
  documented, public feeds are read.
- **Failure is quiet, not loud.** If a source is unavailable, the previous good data is kept and
  the previously published filter stays in place. There is no fallback that generates extra
  traffic.

## Contact

Open an issue on this repository. Requests from the operators of poe.ninja, POE2 Scout or
Grinding Gear Games take priority over anything else here — including a request to stop
entirely, which will be honoured without discussion.

## Note on this repository

This repository is the identification page for the client's User-Agent. The generator itself is
a private project and is not published here; it targets one household's local network and its
configuration is of no use to anyone else.

## Acknowledgement

The generated filter is an overlay on top of [NeverSink's Path of Exile 2
filter](https://github.com/NeverSinkDev/NeverSink-Filter-for-PoE2) (MIT), which is pinned by
release tag and used unmodified. All the hard work of deciding what is worth showing at all is
NeverSink's; this project only adds a daily price layer on top for one group of players.

## Licence

MIT — see [LICENSE](LICENSE).
