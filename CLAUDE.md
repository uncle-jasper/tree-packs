# tree-packs: notes for Claude

This repo is Dan's pack studio and the shelf the apps install from. Theme packs for **Tree**, **Ginkgo** and the **Tree Obsidian plugin** live here as data files. Sessions in this repo are for designing and publishing packs, nothing else.

## Rules

- **Never touch the app repos from here** (`tree`, `ginkgo`, `tree-obsidian`). A pack must never need an app change. If a pack idea needs an effect the apps don't have, write it under "Effect requests" below and tell Dan. Don't build it here.
- **A pack file is data only.** Colors, names and effect settings, exactly as `FORMAT.md` describes. Never code, CSS, HTML or links.
- **IDs never change.** Pack and theme IDs are what people's saved settings point at. Rename the `name`, never the `id`. Removing a theme from a published pack breaks anyone using it, so retire themes only with Dan's say-so.
- **Run `node scripts/check.mjs` before every commit.** It must say "All good." Treat its warnings as real: text should be 7:1 against the background for long writing, links 4.5:1. Loud themes may stay below 7:1 if Dan accepts it: HUD's red (`#ff5a48`, 6.5:1) is his choice, after comparing it with a brighter `#ff6a56`. Its checker warning is expected.
- **Show before you publish.** Dan decides by looking. Build a preview (an Artifact page with Tree-style windows, like the Rain and Judgment Day study pages) and iterate there. The pack file is written once the look is agreed.
- Dan isn't a programmer. Talk about looks and choices, not code. He has strong aesthetic instincts: treat "this feels off" as a requirement.

## Files

| Path | What |
|---|---|
| `FORMAT.md` | The pack format, version 1. The contract with the apps. Changing it means changing the apps, so don't, without Dan and an app plan. |
| `packs/<id>.tree-pack.json` | One file per pack |
| `index.json` | The shelf listing the apps read. Every pack in `packs/` is listed, with matching name, version, description and swatches. |
| `scripts/check.mjs` | Checks every pack and the index against the format. No dependencies. |
| `drafts/` | Packs in progress. Not on the shelf: `index.json` and the apps never see this folder. Move a pack to `packs/` when Dan approves it. |

## Making a pack

1. Talk it through with Dan: the mood, the source, 2–6 themes, which one is the everyday theme (first opened, and the one most people would write in).
   Also its description: one short line naming what's in it, like Judgment Day's "Cold steel blue, chrome, molten iron and machine vision." Every pack needs one.
2. Preview it as an Artifact page. Every theme shown as a Tree window (editor and preview side by side), with working effects and switches.
3. Iterate until Dan is happy.
4. Write `packs/<id>.tree-pack.json`, add the pack to `index.json` (swatches = each theme's `bg`, in order).
5. `node scripts/check.mjs`. Fix every problem; raise warnings with Dan.
6. Commit on a branch, push, and open a pull request for Dan. Merging it to `main` publishes the pack; the apps see it the next time their Packs screen is opened.

## Updating a pack

Change the file, raise `version` (patch for color tweaks, minor for new themes or effects, major only if Dan accepts that something visibly changes for people), update `index.json` to match, check, and publish the same way. The apps offer the update to anyone who has the pack.

## Design notes from Dan

- **Readable first.** Effects sit behind the text or at the edges, never over the writing. The writing area stays calm.
- **One accent per theme.** Two accent colors in the text got busy (tried in Wet Neon). Put a second color in the light, not the text.
- **Subtle motion.** Rain and light should feel ambient. Dan loves falling rain; he also wanted a way to turn it off for others, which is why motion goes behind a `switch` unless it's part of the theme's identity.
- **Not every theme needs an effect.** Every pack should have plain themes: palette only, no light or glow. Use background light only where it's the theme's identity (a sunset, a city glow, a mill's heat), not by default. Judgment Day used it well because it wasn't on everything. Too much and it feels superfluous.
- **Light as edge gradients, not splotches.** Background light should be a broad wash rising from the bottom edge or falling from the top, full width or close to it, like cyberdyne (light from above) and steel mill (heat from below). No small spots popping up mid-page or in corners, and no narrow glows jutting up from the bottom: they distract. Several colors are fine, as long as each is a broad edge wash (orange from the top, gold from the bottom, colors layered or blending). Make an exception only with a good reason, and raise it with Dan first.
- **The teal shift.** The Rain pack's greys all lean slightly toward sea-grey/teal. Dan liked it; a pack's themes should share a family tint like that.
- Inspired by films and places is fine: palettes and moods. No logos, characters, artwork or quoted dialogue in packs.

## Packs

| Pack | Themes (everyday first in bold) | Effects | Status |
|---|---|---|---|
| Rain `rain` | overcast, **rain**, downpour, wet street, wet neon | falling rain on all five (on for downpour, wet neon); wet neon: crossed magenta and cyan light, lit rain, link glow | 1.0.0, launch pack |
| Judgment Day `judgment-day` | **cyberdyne**, liquid metal, steel mill, hud | cyberdyne: cold light from above; liquid metal: chrome sheen on headings; steel mill: heat glow (12%, raised from 7% in 1.0.1), glowing cursor and links; hud: red glow, scanlines, red vignette | 1.0.1, launch pack |
| Noir `noir` | late edition, **nitrate**, smoke room, wet asphalt, alley | all greyscale, faint warm-silver tint, accent is the brightest white. late edition and nitrate plain; smoke room: faint text bloom; wet asphalt: lamplight wash from the top, reflection from the bottom, falling rain (on), like downpour; alley: black vignette | 1.0.0 |
| Los Angeles `los-angeles` | june gloom, griffith park, dodger blue, malibu sunset, **downtown skyline**, century city | Dan's LA, morning into night, most palettes from his photos. june gloom, griffith park, dodger blue plain (dodger blue is #004B85, a step darker than the official #005A9C, Dan's pick); malibu sunset: red sky wash from the top, gold from the bottom; downtown skyline: amber city glow from the bottom; century city: tungsten glow from the top | 1.0.0 |
| Pacific `pacific` | low tide, sea glass, shallows, **open water**, kelp forest, the deep | Beach to the deep, every grey leaning aqua. low tide is the one warm theme, tied back by its sea-glass accent. sea glass took four tries: Dan found the first too close to Classic's sage; bluer steps read as sky; final is the original nudged half a step toward green-blue. shallows: sunlight wash from the top; the deep: marine snow (tiny, faint, slow `snow` particles, off by default). Others plain | 1.0.0 |

**In progress:** Desktop '95 `desktop-95` (`drafts/`), '90s Windows and Mac desktops, waiting on the bevel, title bar and screensaver effects. Yokosuka '86 `yokosuka-86` (`drafts/`), Dan's Shenmue pack, set aside to pick up again. Quiet `quiet` (`drafts/`), minimal plain themes, on hold. See "Drafts" below.

Built into the apps, not here: **Classic** (parchment, paper, ash, sage, dark, moss, slate, custom 1–3) and, for now, **Retro** (game boy, moonwalker, terminal with crt, amber crt, doogie journal). Retro moves here once the effects can do everything its themes need.

## Effect requests

Effects the apps don't have yet. Each needs one app update, after which any pack can use it.

Retro's looks are drawn by each app's own code today. These effects would let Retro move here as an ordinary pack (PACKS-PLAN.md, phase 6), and any other pack use them too. Each must match the Retro themes exactly against the baseline screenshots in Tree's `baseline/` before Retro moves.

- **Screen flicker**: the CRT's flicker over the whole screen or the text, not only colored light behind it (`light` already has `flicker`). For terminal with crt, amber crt and doogie journal.
- **CRT screen shape**: the curved-screen edges and brighter rim of the CRT look.
- **Phosphor bloom**: a softer, wider glow than `glow`, for moonwalker and the CRT themes. May turn out to be `glow` with a larger range.

For Desktop '95 (Dan: "so good", wants it requested):

- **Bevels**: hard Windows 95-style 3D edges on the app's frame, never on the writing. Raised: the window frame and the bar buttons (save, open, split). Sunken: each writing pane, sitting in a surface-colored frame a few pixels wide; the file tab; the status bar, split into small sunken fields. Square corners while it's on. Each edge is 1px, two deep. A theme gives three colors: `light` (the top-left edge), `shadow` (inner bottom-right) and `dark` (outer bottom-right). Possible shape: `{ "type": "bevel", "light": "#ffffff", "shadow": "#808080", "dark": "#000000" }`. Mock-up (bevels switch): https://claude.ai/artifact/96ddy8QSQsX14odXnkKni5
  - **Chunky scrollbars** go with it (Dan asked): wide grey scrollbars with a raised thumb, raised arrow buttons at each end and the checkered track, in the bevel's colors. Today a pack can only mark a theme `light` for light scrollbars.
  - **Grey scrollbars**: optional scrollbar colors (face, the three edges, arrows) for a theme whose frame color would hide them. desktop and title bar use the classic grey set, behind a switch, on.
  - Defaults for Desktop '95: bevels on for the four Windows themes, off for periwinkle and stickies (System 7 was flat; keeps the pack's plain themes).
  - Needs a `FORMAT.md` addition and one update in each app. May also help Retro later.
- **Title bar**: the top bar (file name, save, open, split) becomes a window title bar, with its own colors so the theme's palette stays as it is. Dan loves it. Two styles: **Windows**, the file name bold white on the bar color, save, open and split as small raised grey buttons like the window controls; **Mac**, horizontal pinstripes in a darker shade of the bar color, the file name centered on a plain patch. The status bar stays as it is. Windows themes offer a choice, **off / '95 flat / '98 fade**, '95 flat by default (Dan's pick) (fading left to right into a second color, `#1084d0` on all four); Dan wants that choice. That needs a choice switch, which the format doesn't have yet (switches are on/off). Mac themes: off / on. Colors in the preview: navy `#000080` (title bar: `#00006a`) for Windows, stripes `#a9a9b4` (periwinkle) and `#c9c27a` (stickies) for Mac.
- **Starfield screensaver**: Dan loves it. When nobody has typed, tapped or moved the mouse for a while, the screen fades to black and white pixel stars fly out from the center. Any key or touch brings the writing back; that first key shouldn't type. It must be **switchable**, with a **delay the person sets** before it starts (an app setting, say 1, 2, 5, 10 or 15 minutes). Probably a `stars` style for `particles` plus an "only when idle" setting. Holds still under reduced motion. It covers the writing, but only while nobody is writing: an exception to "never over the writing" that Dan approved. Runs at a **chunky 15 frames a second**, like the old PCs (Dan asked for the stutter; the preview compares 10 and smooth). Desktop '95: on by default, on all six themes (one shared switch), 5 minutes by default.

Not an effect, but app behavior Dan wants:

- **"Update for the full look" note**: when a theme uses an effect the app doesn't know, the app says so once per pack, in one quiet line on the Packs screen or under the theme row ("This pack has effects from a newer version of Tree. Update to see them."), not a dialog. The theme still loads with its colors, as today. An app can only do this from the version that adds it, so it should ship in the same update as the effects above; it then covers every future effect too.

- **Background light switch**: one switch in each app's settings that turns off every `light` effect (spots and streaks) in every pack, whatever the pack says. Backgrounds only: text glow, particles, sheen and overlays stay as they are, since the distracting ones already have their own switches. No pack or format change needed.

## Drafts

### Desktop '95 (`drafts/desktop-95.tree-pack.json`)

'90s windowed desktops: Windows 95/98 and Mac OS 7/8. Text-mode screens and CRTs stay in Retro, so no DOS blue or green-on-black here. Colors sampled from Dan's screenshots at full strength. The first round, with softened greys, "didn't scream 90s". Description: "Window grey, teal desktops, title-bar navy and sticky notes." Preview: https://claude.ai/artifact/96ddy8QSQsX14odXnkKni5 (uses a free Fixedsys recreation; packs don't set fonts, Dan uses his DOS font).

- **notepad** (everyday): white page, `#c0c0c0` bars, navy `#000080` links.
- **dialog**: window grey as the page, `#dfdfdf` bars.
- **desktop**: true wallpaper teal `#008080`, navy bars, pale yellow links. White text is 4.8:1; Dan chose the true teal over a deeper `#005f5f` (7.5:1). Its checker warning is expected.
- **title bar**: navy page, sky-blue `#a6caf0` links (the Windows 98 bar fade). Replaced simpletext, which was too close to notepad. Open: an optional broad blue wash from the top (light, `#1084d0`), not yet decided. Check it against Retro's doogie journal.
- **periwinkle**: the Mac wallpaper `#8a9ce8` as the page, platinum bars, black lines.
- **stickies**: note yellow `#ffffcc`, black lines.

Windows themes draw lines in bevel grey, Mac themes in black. Dropped: platinum (too close to Classic), eggplant (not from the screenshots), simpletext. Waiting on the **Bevels**, **Title bar** and **Starfield screensaver** effect requests: notepad and dialog only really work with bevels, so the pack waits for them. Each theme's bevel and title-bar colors are in the preview. Title bar defaults to '95 flat (Mac themes: pinstripes on). Screensaver: on, all six themes, one shared switch, 5-minute default delay (Dan agreed).

### Yokosuka '86 (`drafts/yokosuka-86.tree-pack.json`)

Dan's favourite game, Shenmue (Dreamcast): the mood of a 1986 December in a harbor town, not the story. No characters, quotes or the game's title (Dan's rules for film and game packs). Description: "Paper walls, grey skies, shop signs, first snow."

Themes and where they stand with Dan:
- **sakuragaoka**: the house's paper walls. Rebuilt from his stills of the interior (grey-taupe plaster, near-black beams, red-lacquer window frames, light through shoji). Not yet reviewed after the rebuild.
- **leather**: the earlier, browner sakuragaoka. Dan liked it for looking like the jacket, so it stayed under this name.
- **dobuita**: the shopping street at dusk. Dan liked it.
- **harbor**: three tries. Too green twice; Dan wants grey. Latest: neutral warehouse greys, grey-violet sky light above, a faint dark-green sea band at the bottom, forklift orange accent, falling rain switch. Not yet reviewed; the sea band may need to go.
- **neon night**: jazz-bar red and convenience-store white-green signs. From memory, not stills.
- **arcade**: Dan liked it.
- **first snow**: snow is ready (`style: "snow"` on `particles`, in all three apps once the 2.0.2 / Just Write pull requests are merged). From memory, not stills.

Dan's picture of Shenmue: a lot of grey, old quaint shops, grey skies; at night, neon from the jazz bar and convenience store signs. His stills (house interior, harbor by day and in rain) helped far more than memory: ask for stills of Dobuita by day and night, and of snow, before tuning those. Everyday theme is still open: sakuragaoka is dark now; dobuita, or a light paper theme, are the options to put to him.

### Quiet (`drafts/quiet.tree-pack.json`)

Minimal pack: plain themes, no effects, easy on the eyes for long sessions. Text kept near 8:1 (softer than Classic, above the 7:1 floor), links about 5:1. Working name, not settled. Description: "Stone, fog, dusk, graphite and ink. Soft contrast, no effects." On hold at Dan's request; preview page: https://claude.ai/artifact/MWBBP3MpTS8PTAQdypwUZ3

- **stone** (everyday): dimmed warm greige light theme. Started as **linen**, a warm off-white; Dan found it too close to Classic's parchment.
- **fog**: dimmed blue-grey light theme. The first, paler fog was too close to Classic's paper. Both light themes were dimmed (about 30% darker than parchment) to stand apart from Classic. Not yet reviewed after the change. Fallback idea if dimmed feels heavy: bright but clearly tinted (pale celadon, faint dusty rose).
- **dusk**, **graphite**, **ink**: mid-dark warm grey (clay accent), soft charcoal (sage), blue-black (brass). Not yet commented on.
- Open: the family tint (stone, dusk, graphite lean warm; fog, ink cool), and the name.

