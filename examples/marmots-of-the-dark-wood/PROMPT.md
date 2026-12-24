# MARMOTS OF THE DARK WOOD (まっくら森のマーモット): prompt

> **Source:** this prompt is based on [a prompt published by @loktar00](https://x.com/loktar00/status/2135188099550601454), and what it asks for, and in what order, largely follows that one.
> **Edited:** some wording has been changed from the version actually used to build the game.

Make MARMOTS OF THE DARK WOOD (Japanese title: まっくら森のマーモット), an isometric 3D action adventure built with three.js. It plays on its own without anyone touching it, and a person can grab the controls whenever they like. The hero is a small, stout marmot gripping a lit torch and a whittled wooden sword, pushing through a forest at night, one glade after another, ever deeper, lit by fire. **Every character in the game is a marmot**: the hero, every rival, the boss and the shopkeeper. No humans, no skeletons, no other animals as characters, no dungeon.

## 1. A marmot at first glance (the most important thing)

Anyone who sees one still frame must say "marmot" within a second, not "bear", "hamster" or "brown blob".

- **Shape:** a heavy pear-shaped body with a low belly, almost no neck, a broad flat-topped head, a short blunt muzzle with pale fur around the mouth, full cheeks, two big front teeth that catch the light, a dark leathery nose, small round ears set wide and low, short thick arms with dark paws and little claws, stubby hind legs with long dark feet, and a short bushy tail with a dark tip.
- **Built as one continuous sculpted form,** never as a stack of boxes or visible spheres: blend the volumes into each other (for example a smooth-union distance field turned into a mesh), then break the outline with short fur tufts so the silhouette is furry against the firelight.
- **Coat:** grizzled back, darker cap over the head, warm tawny chest and belly. The colour boundaries are soft. Fur is matte.
- **Eyes:** dark, round, wide apart, with one crisp glint. Rivals also carry a faint amber glow in the eyes.
- **Size on screen:** make the hero large for this kind of game, roughly a sixth of the view from top to bottom, because a face that cannot be read is not a character. Check the hero from the front, side and back: ears, cheeks and tail must read from behind too.
- **Movement:** a rolling, bottom-heavy waddle upright; a low bounding gallop on all fours; sitting up to look around; the sharp whistle marmots are known for.

## 2. The cast

- **Hero:** tawny marmot with an acorn-cap helmet and a red scarf with trailing ends, torch held high in the left paw, wooden sword in the right. It needs a convincing walk, a sword chain of three strikes whose sweeps are easy to follow, a dodge in which it tucks up and rolls like a ball, a flinch, and a flame that bobs as it goes. A torch swing makes Scamps and Puffs recoil.
- **Shieldmarmot** (slow telegraph and frontal guard): big, grey, upright, with a round shield cut from a log, growth rings showing, and a knobbly club. Winds up a slow, obvious swing. Blows from the front bounce off the shield; go around, or strike during and after its swing.
- **Scamps** (fast pack): small, lean, russet young marmots on all fours with their tails up. They come in threes and fours, dart in, nip and dart out.
- **Puff** (splits when beaten): almost spherical, cream coloured, bundled in a mantle of leaves. Hops slowly. When bonked enough, the bundle bursts in a cloud of leaves and two little Puffs tumble out: it was two marmots all along.
- **Old Grumblemound** (boss, every third depth): two and a half times the hero's size, charcoal fur with a silver mantle, a crown of twigs and glowing mushrooms, a log mallet. Telegraphed ground slam, rolling charge, and a whistle that calls Scamps. Has a health bar.
- **The keeper:** a sleepy, white-muzzled old marmot with a lantern, minding a stump shop between depths.

They must be told apart by size, coat, gear and movement even in shadow, without labels.

**No gore.** Hits throw fur tufts, leaves and sparks. A beaten marmot sits down with stars circling its head, then drops to all fours and scurries off into the bushes. Leaves and tufts stay on the ground for a while. When the last heart is gone the hero plops down, dizzy. A small summary tells how far it got and how many marmots it bonked, and soon another journey begins without being asked.

## 3. The forest

There is no masonry anywhere: no walls, tiles, doors or stairs. The places are made of the forest itself.

- **Rooms are glades** with organic, curved edges closed in by thick trunks, roots, bushes, ferns, boulders and fallen logs. **Corridors are trodden paths.** Keep the near edge of each glade low (ferns, stumps, logs); whatever still hides the hero from view thins out in a fine dither.
- **Ground:** trodden earth, moss, fallen leaves, twigs, roots, pebbles, grass and ferns that lean away as marmots push past. A brook with a moving surface that catches the firelight.
- **Fire:** two to four burning lights in every glade: campfires ringed with stones, torches on stakes, lanterns on branches. Each has a visible flame and throws its own warm pool. Cold accents: moonlight falling through the canopy, glowing mushrooms, fireflies.
- **The locked door is a gate of brambles** that untangles when the hero brings the **root key**. **The stairs are the mouth of a burrow** under a great tree: the hero dives in and comes out in deeper forest.
- **Chests are hollow-stump caches. Gold is acorns.** Potions are jars of berry juice. **The shrine is the keeper's stump shop:** extra hearts, a keener blade, a stronger flame.
- **Traps** are just as dangerous to rivals: thorn patches that spring up, and a log swinging on ropes.
- **Going deeper changes the scenery,** and the further down, the dimmer, chillier and busier it gets: MOONLIT GROVE (broad old trunks, grass, moonbeams) → BROOK HOLLOW (water, ferns, willows, fireflies) → MUSHROOM DEEP (huge black trunks, blue-green glowing caps) → EMBER WOOD (autumn red leaves, charred trunks with live embers in the cracks). Then around again, darker.

## 4. Light and picture

EVERYTHING HANGS ON THE LIGHT. The torch the hero carries wavers like real fire, and trunks, ferns and marmots all cast shadows from it that shift as it moves.

- **Contrast comes first.** Keep the ambient light low and blue, and let fire do the lighting. Judge it by eye: if the unlit ground looks grey, or the whole frame has one brightness, the ambient light is too strong. No haze, no fog, no grey veil, no glow wash. Darkness must not swallow forms: shadows are deep blue-green and still show trunks and ground.
- **Outline every marmot with a fine edge of brightness** to lift it off the night.
- **Camera:** a long-lens three-quarter view from above, following smoothly. A single clearing takes up the bulk of the view, whether the screen is wide or tall.
- **Finish:** draw at a lower resolution so it looks a bit blocky and handmade, though faces must stay readable. Then one full-screen pass: a faint ordered (Bayer) dither over many tonal levels, noticeable only where tones blend, a tilt-shift that keeps a wide band around the hero razor sharp and blurs just the upper and lower margins, gentle darkening at the corners and a touch of film noise. It should look like a tiny diorama. Keep colour: blue-green night, amber fire. No plastic gloss, no bloom smear, no heavy screen-door pattern.
- Embers rise from every flame, and leaves drift down through the light.

## 5. Play

- **Self-playing from the first frame,** and a viewer should believe someone good is at the controls: it moves, attacks and dodges by the very rules a human gets, with no warping and no shortcuts; walks real paths around trunks and logs; circles behind shields; dodges telegraphed blows; opens caches; drinks when hurt; finds the root key, opens the gate, shops, and dives into the burrow, forever. It commits to a target instead of dithering between two. A watchdog switches to something else after 6 seconds without progress. A seeded generator makes each run different. Every core mechanic shows within about the first 60 to 90 seconds; clearing a depth should last a minute or two.
- **Always playable:** steer with WASD or the arrows, strike with Space, roll with Shift; support gamepads, and touch (drag to move, buttons for attack and dodge that appear only while someone is playing by touch). The first input only hands over control where the hero stands and does not itself attack. About four seconds after the last input the hero plays on by itself.
- **Rivals are present and active** in every glade and on most paths. They notice, approach and attack. Expect combat to fill the majority of the viewing time.
- **Feel:** each blow that connects freezes the action for an instant and gives a little jolt, a pale flash, a shove, flying tufts and leaves, and a sharp smack. Acorns scatter and then fly into the hero's pouch.
- **Solid world:** nobody walks through trunks, logs, the gate or each other.

## 6. Interface and sound

- A small HUD of icons and numbers: hearts, acorns, depth, marmots bonked, berry juice. Short lines only when something happens (key found, gate open, a new forest), then gone. The title appears briefly at the start. No other text stays on screen. All text in Japanese and English, pixel lettering that stays legible on a phone.
- Synthesised Web Audio: steps on leaves, crackling torch, swings, thumps, marmot whistles and chirps, acorns, the gate untangling, the burrow, running water, night insects over a low hush. Browsers need a gesture for sound, so a tiny speaker icon is the only prompt; the game never waits for it.
- Take up the whole window and cope with resizing, work on phones in portrait and landscape, aim for 60 fps, log no errors on load, and make no network requests beyond the page's own files.
- For testing, put `window.__game` on the page: `state()` reports the hero's place and hearts, depth, acorns, bonked count, AI goal, mode, watchdog count and fps, and `act(name, args)` triggers actions.
- The title lives in one constant that feeds the screen, the page title and the share image.
- All shapes, textures and sounds are made in code.
