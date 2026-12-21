---
name: editing-assets
description: Use when editing a video, reel, short, YouTube video, wedding film, or graphic design and you need assets — transitions, overlays, light leaks, film burns, VHS/glitch, LUTs/color grades, motion backgrounds, VFX (fire, smoke, sparks, explosions, lightning), cartoon/emoji/hand animations, viral meme PNGs, SFX, music, fonts, DaVinci .drfx presets, Premiere .prproj/.mogrt/.prfpset packs, or print templates (visiting cards, banners, logos, Lagn Patrika, Shraddhanjali, festival posts). Maps an editing need to the exact folder in the user's three Google Drive editing bundles, then explains how to import and apply it in Premiere Pro, DaVinci Resolve, Final Cut Pro, After Effects or CapCut.
---

# Editing assets (Drive bundles)

The user has three Google Drive bundles of editing assets. This skill is the map. It tells you
**which folder holds the asset for a given edit**, and **how to apply it** in the editor.

- `references/catalog.md` has every top-level and second-level folder, each with its Drive ID and link.
- `references/recipes.md` maps editing styles (vintage, hype reel, cinematic, horror, wedding and so on) to folders.
- `references/apply.md` covers how to import each file type into each editor (blend modes, LUT paths, .drfx install and the rest).

## Workflow

1. **Pin down the need.** Ask for, or infer: the editor (Premiere, DaVinci Resolve, Final Cut Pro, After Effects, CapCut),
   the aspect ratio (9:16 reel or 16:9), the look or style, and the specific moment (a cut, an intro, a title, a beat drop).
2. **Choose folders.** Start from `recipes.md` for a style, or `catalog.md` for a specific asset type.
   Give 1–3 concrete folders, not the whole library.
3. **Drill down if needed.** The catalog goes 2 levels deep. To list a folder's files, use the Google Drive
   connector's `search_files` with `query: "parentId = '<FOLDER_ID>'"`, `excludeContentSnippets: true`,
   and a small `pageSize` (20–40). Page with `nextPageToken`. Give the user file names and `viewUrl` links.
4. **Get the files local.** The user downloads them from the link, or uses Drive for desktop. Don't try to
   pull large media (100 MB+ MOV, multi-GB ZIP or RAR) into context. Never run or extract archives yourself.
5. **Apply.** Follow `apply.md`. Give the exact blend mode, layer order, LUT intensity and placement on the timeline.
   If the edit is code-driven (ffmpeg, Remotion, HyperFrames), the same blend logic applies.
   For example, ffmpeg `blend=all_mode=screen` for black-background overlays, and `lut3d=file.cube` for LUTs.

## Quick picker

| Need | Go to (see catalog for IDs) |
|---|---|
| Cut transition, fast or hype | 2026 › transition pack latest › FLASH / GLITCH / LIGHT / Vertical Transitions |
| Cinematic or film cut | 2026 › ALL IN ONE BUNDLE › Vintage Film Burns, 16mm Pack, Super 8 Pack, Light Leaks |
| Premiere drag-in transitions | 2026 › premiere-pro assets (.prproj packs, Smooth Zoom .prfpset); 4000 Deluxe › 1500+ PREMIUM TRANSITIONS › Premiere Pro |
| Final Cut transitions | 4000 Deluxe › 1500+ PREMIUM TRANSITIONS › Final Cut Transitions |
| DaVinci transitions and titles | 2026 › Davanci Plugins and transitions (.drfx: MagicZoom, MagicAnimate, MrBeastTitle, EasyFX lite, SWIFT 76 pack) |
| Color grade / LUT | 4000 Deluxe › 1947+ PREMIUM LUTS (by mood); 2026 › LUTS / LUTS and Tittles (film-look LUTs, Cyber LOG, Vintage LOG) |
| Light leaks and flares | 4000 Deluxe › 700+ LIGHTS & FLARES; 2026 › Overlay collection › LUZES / SHINE |
| VHS, retro, old TV | 2026 › overylay collection-2 (VHS-*, Old-Film-*), Overlay collection › OLD TV / RETRO, ALL IN ONE › VHS Texture |
| Glitch | 4000 Deluxe › 700+ › Glitches; 2026 › transition pack latest › GLITCH TRANSITIONS; Production crate › Glitch Transition |
| Fire, smoke, sparks, explosions, blood, muzzle flash | 2026 › VFX Assets (01–20 numbered); Production crate (lightning, fire, aura, speedlines) |
| Anime or comic hit FX | Production crate › anime landing smoke, comic speedlines, VS style; transition pack latest › COMIC BALLONS |
| Animated emoji, hands, arrows, likes, money | 2026 › Animation kit (Spanish folder names, see catalog) |
| Viral meme cutouts and characters | 2026 › Viral things, Bully Face (PNGs) |
| Holograms and HUD | 2026 › holograms (6 ZIPs of about 2 GB each) |
| Neon frames and social icons | 2026 › Neon FX |
| Motion backgrounds | 2026 › 300+ Motion Backgrounds, background Kit |
| SFX | 2026 › ALL IN ONE › SFX Collection; transition pack latest › SOUND EFFECTS; VFX Assets › Bonus_Sound_FX |
| Music beds | 2026 › music library (M.P.O. action and rhythm tracks, KillerHertz) |
| Fonts | GRAPHICS › ALL GRAPHICS BUNDLE › 10K_Fonts; 2026 › ALL IN ONE › Fonts Bundle |
| Print and social design (Marathi/Indian occasions) | GRAPHICS › ALL GRAPHICS BUNDLE (Aabhar, Birthday, Hardik Shubhechya, Shraddhanjali, Lagn Patrika, Nivrutti, Festival, visiting cards, banners, logos, CDR/PSD) |

## Rules

- **Licensing.** Many packs are commercial products that were redistributed (FootageCrate/ProductionCrate, CGC, Envato-style packs).
  Remind the user once that published or client work needs a valid license for each asset.
- **After Effects plugins folder.** It holds archives of paid plugins (Twixtor, Mocha Pro, Magic Bullet,
  Element 3D, RSMB, Plexus and others) that are almost certainly unlicensed copies. Don't help install, crack or activate them.
  Point to the official vendor or a free built-in alternative instead (see `apply.md` › Built-in alternatives).
- Skip junk entries: `__MACOSX`, `.DS_Store`.
- Movie-named LUT folders (Interstellar, Godfather and so on) are "inspired-by" grades. Describe them that way, not as official studio LUTs.
