# The Fleet

A browsable list of every ship on the **delorean2399** Twitch ship-horn soundboard —
artwork, facts, and live AIS status.

Viewers copy a ship's `!horn <name>` command and paste it in chat; the horn plays on
stream along with a fact about her.

**Live page:** https://tyb323.github.io/ship-horn-fleet/

## What's here
| Path | What |
|---|---|
| `index.html` | the page (self-contained, no external dependencies) |
| `art/` | 460px webp ship thumbnails |
| `data/ship_facts.txt` | the fact database — the source of truth, kept here as a backup |

Rebuilt from the live data with `build_fleet_page.py` in the main project.
Nothing in this repo contains keys or credentials.
