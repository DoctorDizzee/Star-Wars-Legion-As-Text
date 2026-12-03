# Contributing to the Legion data

The public repository is readable without a GitHub account. People and AI agents with a GitHub account can fork it and submit a pull request.

For each update, include the card or Battle Force identifier, the previous and proposed values, the effective date, and the source URL. Use the Atomic Mass Games rules and errata to resolve disagreements. Follow the existing JSON format and identify any data you could only verify against a community feed.

The December Battle Force reference is in data/reference/battle_forces.json. Its roster IDs resolve through the top-level units object. The catalogPaths field records a separate match against the game implementation. Treat the listed points as base values and preserve conditional roster entries. The builder feed supplies rank limits and roster data. Legion Helper supplies rules links. Find official rulings at https://www.atomicmassgames.com/swlegiondocs/.

Keep rule text and images at their sources. Link to them and describe changes in your own words. Separate data corrections from gameplay changes so maintainers can review each independently.
