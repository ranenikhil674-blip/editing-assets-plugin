# Applying each asset type

## 1. Choose the blend mode from the overlay's background

| What the clip looks like | Blend mode | Notes |
|---|---|---|
| Bright element on **black** (light leaks, flares, sparks, fire, lightning, dust, particles, film burns, shine) | **Screen** (or Add / Linear Dodge for punchier results) | Black drops out. Lower opacity (40–80%) for subtlety. |
| Texture on **mid-gray** (grain, scratches, VHS noise, film damage) | **Overlay** or **Soft Light** | Gray goes neutral. |
| Dark element on **white** (paper, ink, sketches) | **Multiply** | White drops out. |
| **.mov with alpha** (most FootageCrate/Production crate files, ProRes 4444) | **Normal** | Already transparent. Check that the alpha channel is interpreted as straight or premultiplied. |
| **Green screen** (e.g., infinity-portal-greenscreen) | Normal + keyer | Premiere: Ultra Key. Resolve: 3D Keyer / Delta Keyer. FCP: Keyer. CapCut: Chroma key. |
| **Full-frame transition clip** (paper rip, glass crash, burning paper) | Normal or Screen | Place on the track above the cut, centered on the edit point. Ones that come with a matte use Track Matte. |

Layer order, bottom to top: footage → adjustment layer with the LUT → textures (Overlay) → light FX (Screen) → frames/letterbox → titles/graphics.
Match the frame rate. The cartoon pack is 25 fps, so for 24/30 projects either conform it or accept frame blending. Use the **Vertical Transitions** pack for 9:16 work, or scale and reposition the 16:9 ones.

## 2. LUTs (.cube / .3dl)

Apply LUTs to an **adjustment layer** above the clips, not to each clip. Correct white balance and exposure first, then add the LUT.
"LOG" LUT folders (Cyber LOG, Vintage LUTS (log)) expect log footage (S-Log, V-Log, C-Log). On Rec.709 footage they look crushed, so use the creative/709 folders for that.

- **Premiere Pro.** Lumetri Color › Creative › Look › Browse… (one-off). To install permanently, copy the files to
  macOS `/Library/Application Support/Adobe/Common/LUTs/Creative/` (Technical/ for log conversions), or
  Windows `C:\Program Files\Adobe\Common\LUTs\Creative\`. Restart. The LUT's strength is the Creative › Intensity slider.
- **DaVinci Resolve.** Project Settings › Color Management › Open LUT Folder (macOS
  `~/Library/Application Support/Blackmagic Design/DaVinci Resolve/LUT/` or `/Library/Application Support/Blackmagic Design/DaVinci Resolve/LUT/`),
  drop in a subfolder, then **Update Lists**. Apply on a serial node (right-click › LUTs) and set the node's Key Output Gain for strength.
- **Final Cut Pro.** Effects › Color › **Custom LUT** › Choose Custom LUT…. Use Mix for strength. See the "Final Cut Pro LUT Installation Tutorial.mp4" in the 1947+ folder.
- **After Effects.** Effect › Utility › Apply Color LUT, or Lumetri Color › Creative › Look.
- **CapCut desktop.** Adjust › LUT › Import.
- **ffmpeg.** `-vf lut3d=file='look.cube'`. For partial strength, blend with the original: `split[a][b];[b]lut3d=look.cube[g];[a][g]blend=all_mode=normal:all_opacity=0.7`.

## 3. Editor-specific packs

**DaVinci Resolve**
- `.drfx` (MagicZoom, MagicAnimate, MrBeastTitle, EasyFX lite, ShapeCircle, SleevelessRays): in Resolve 18+, drag the .drfx onto the Resolve window and restart.
  Manual install: copy to `~/Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Templates/` (macOS) or
  `%AppData%\Blackmagic Design\DaVinci Resolve\Support\Fusion\Templates\` (Windows). They appear in Effects › Titles/Transitions/Effects.
- `.drb` (Essential Motion): Media Pool › right-click › Import Bin.
- `.setting` macros: Fusion › Templates › Edit folder, or drag them into the Fusion node editor.

**Premiere Pro**
- `.prproj` packs (Reels & Stories Transitions, Film Pack Transitions, QR Code Reveal): File › Import the .prproj into your project, or open it, copy the
  adjustment-layer transition and paste it over your cut. Keep the pack's media folders next to the .prproj so nothing goes offline.
- `.prfpset` / `.prfpset.xml` (10 Smooth Zoom Transitions): Effects panel › right-click Presets › Import Presets…. Apply to an adjustment layer over the cut.
- `.mogrt` (PREMIERE PRO TRANSITIONS MOGRT): Essential Graphics › Browse › "+" Install Motion Graphics template, then drag it onto the timeline.

**Final Cut Pro**
- Transition packs (`.moti` / Motion templates): copy into `~/Movies/Motion Templates/Transitions/` (Titles/, Effects/, Generators/ as appropriate) and restart FCP.

**After Effects**
- `.aep` packs: File › Import, then replace placeholders.
- `.ffx` presets: copy to the After Effects `Presets/` folder, or use Animation › Apply Animation Preset.

**Photoshop / Illustrator / CorelDRAW (GRAPHICS bundle)**
- `.psd`: replace smart-object contents (double-click the layer). `.asl` styles: Styles panel › Import. `.abr` brushes: Brushes panel › Import. `.atn` actions: Actions panel › Load.
- `.cdr`: CorelDRAW (match the template's version). `.ai` / `.eps`: Illustrator.
- Fonts: install only what the design needs (Font Book on macOS, right-click › Install on Windows). Installing all 10K fonts slows every app.

## 4. Timing rules of thumb
- Transitions: 6–12 frames for hype edits, 12–24 frames for cinematic ones. Center the transition on the cut and hit the music beat at its peak frame.
- Light leaks: let them peak at the cut or on emotional beats; 1–3 s long; fade the ends.
- SFX: place a whoosh 2–4 frames before a transition's peak, and impacts on the exact frame.
- Hits and impacts: add 2–4 frames of camera shake (Transform/position keyframes) on the frame the FX lands.

## 5. Built-in alternatives (instead of the unlicensed plugin archives)
| Plugin in the archive folder | Built-in or free alternative |
|---|---|
| Twixtor (slow-mo) | Premiere: Time Interpolation › Optical Flow. Resolve: Retime Process › Optical Flow / Speed Warp. FCP: Optical Flow. |
| RSMB (motion blur) | Resolve: Motion Blur (Studio) or Fusion Vector Motion Blur. After Effects: Pixel Motion Blur. |
| Mocha Pro (tracking) | After Effects: built-in Mocha AE (bundled free). Resolve: planar tracker in Fusion/Color. |
| Magic Bullet Suite (look) | The LUT folders in these bundles, plus Lumetri or Resolve color. |
| Deep Glow / Glow | Resolve: Glow OFX. After Effects: built-in Glow (stack two). |
| Element 3D / Plexus | Resolve Fusion 3D, Blender (free). |

Buy the real plugin from its vendor if it's genuinely needed.
