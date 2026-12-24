# Marmots of the Dark Wood: result

- Prompt: [PROMPT.md](PROMPT.md) (some wording changed from the version used)
- Code: not public
- Models: Claude Opus 5.6 for the first version and the polish pass, Claude Sonnet 5.6 for later bug fixes
- Prototype and images: none (the prompt was written before the template existed)

The prompt is a rewrite of [a prompt published by @loktar00](https://x.com/loktar00/status/2135188099550601454), moved to a forest where everyone is a marmot.

## What worked the first time

The first version already had:

- Four kinds of forest, generated each time, with key, gate, shop and boss. A boss every third depth
- It walks and fights by itself when opened, and keys, touch, mouse or a gamepad take over
- All pictures, sounds and pixel lettering made in code, with no external assets and no network requests
- A full check at desktop and phone widths passed, and five minutes without input reached the fourth forest with zero errors

Movement and speed on a real phone had not been checked at that point.

## What was fixed later

| Fix | Why |
|---|---|
| On-screen text in English only | The prompt asked for Japanese and English side by side; after building it we decided on English |
| Polish of pictures, movement, feel and screen | The deep forest crushed to black, hits felt light, and the body seemed to fall apart while rolling |
| Fixed rough edges in play and added a best record | Devices at 30fps never left the coarse picture, the hero got hit on returning to the tab, and so on |

## For the next prompt

- Decide the on-screen language before writing
- Run polish as its own request, separate from the first version
- Writing down what happens when you leave the screen, and on 30fps devices, would likely save later fixes
