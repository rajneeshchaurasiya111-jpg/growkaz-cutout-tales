---
name: "growkaz-cutout-tales"
description: "Make narrated 2.5D layered cutout/puppet-style Hindi folklore horror, rules-horror, mystery, true-crime, and cultural story videos (Python + pycairo + Pillow + ffmpeg) locked to the exact Indian rural folklore reference style: moody lighting palettes, anti-sticker character blending, 1080p Gaussian DoF blur, dynamic camera cuts, expressive faces, Hindi Devanagari overlays, and synced Horror SFX/BGM."
---

# GrowKaz Cutout Tales (Folklore Horror Reference Master Edition)

A code-driven 2.5D flat-vector **layered cutout / puppet animation** engine (Python + pycairo + Pillow + ffmpeg) locked to a low-key **Indian rural folklore horror** cinematic standard. Characters are layered parametric rigs composited over painterly-textured 2D sets with deep Gaussian DoF blur, anti-sticker lighting tint, volumetric light beams, and synced horror audio.

*(Note: Custom PNG Character Kit integration is reserved for the next upgrade. Currently use `engine.py` parametric rigs strictly governed by the Reference Style Locks below.)*

---

## 1. Bundled Files & Master Output Lock
Use these bundled modules instead of writing from scratch:
- `scripts/engine.py`: Core cinematic engine (`CAST`, `POSES`, `EXPR`, `character(..., rim=..., rim_side=..., ground_shadow=...)`), alive eyes, Indian wardrobe (`kurta`, `nehru`, `saree`, `bindi`, `sindoor`, `tikka`, `jhumka`, `gajra`, `mojari`, `laal_diary`), DoF `blur_layer()`, `fg_silhouette()`, `cam_transform()`, `SHOT_PRESETS`, `shake_offset()`, `flash()`, `god_rays()`, `fog()`, `hindi_text()` (Pillow + `libraqm` Devanagari shaping), and overlays (`tag`, `stamp`, `bubble`, `caption`, `parchi`, `rule_banner`, `card`, `counter`, `bigword`, `arrow_label`, `icon`).
- `scripts/indian_sets.py`: Reusable Indian cultural & dark mystery sets (`set_haveli`, `set_dark_corridor`, `set_village_night`) and props (`draw_arch`, `draw_marigold_garland`, `draw_diya`, `draw_rangoli`).
- `scripts/align.py`: `python3 align.py script.txt part1.mp3 [part2.mp3 ...]` builds `timing.json` from audio pauses when Whisper is unavailable.
- `scripts/audio_kit.py`: Real Horror/Cinematic SFX & BGM mixer (`AudioTimeline`, `PRESETS`, `find_audio`, `resolve_audio`) backed by 2,296 audio files in `assets/audio/` with automatic voice-over sidechain ducking and `loudnorm=I=-14`.
- `scripts/sfx.py`: Procedural NumPy fallback SFX generator (`sfx.wav`) for UI ticks/pops.
- **Requirements:** `pycairo`, `numpy`, `pillow` (with `libraqm`), `ffmpeg`.

**Master Output Lock:**
- **Resolution & FPS:** `1920x1080` (`16:9`), constant `30 fps` (`33.33 ms/frame`) for puppet/camera tweens; stepped `2–4 frame` holds for viseme/eye/hand sprite swaps.
- **Encode:** H.264 CRF 18, `-preset veryfast`, `yuv420p`. (For `9:16` Shorts/Reels, set `W=1080, H=1920` and frame character at ~60% height.)

---

## 2. Reference Colour Palette & Lighting Blueprint (1080p)

### Strict Visual Bans (DO NOT USE)
- **No neon or oversaturated colours (`S > 65%` prohibited):** NEVER use neon cyan (`#4cc9f0`) or harsh `#FF0000` rim lights. Only small practical flames (`#F6F1D7`) and muted crimson UI accents (`#984149`) may exceed muted saturation.
- **No pure white (`#FFFFFF`)** on sclera or clothing in Evening/Night scenes (cap max luminance at `#D2C9C6` / `82%`).
- **No heavy comic cross-hatching** (`hatch_clip` disabled on faces), no 3D PBR specular highlights on skin, no anime sweat drops, and no squash-and-stretch rubber-hose limb deformation.

### Exact Scene Mood Table (1080p)

| Scene Mood | Ambient (Wall / Floor) | Key Light | Rim Light (1080p) | Practical Glow / Bloom | Shadow (Multiply) | Radial Vignette |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Day (Courtyard)** | `#D8C7A6` / `#B5C2CC` | `#FFF3D6`, Top-Left `35°`, `85%` | `#F2E4C6`, `1.5 px` | None (`0%`) | `22%`, `#4A3820` | `15%`, feather `45%` |
| **Evening / Dusk** | `#3C2D25` / `#302F3B` | `#D99B58`, Top-Left `45°`, `65%` | `#E6A96C`, `2.0 px` | Lantern/Diya `#FFAE42` / `#F6F1D7`, `42 px` blur, `Screen`, `48%` | `35%`, `#1C120E` | `48%`, feather `38%` |
| **Indoor Warm Bulb** | `#4E4D52` / `#2B170E` | `#F6F1D7`, Top-Right `60°`, `78%` | `#EBCB99`, `2.5 px` | Bare bulb `#F6F1D7` / `#E8A84B`, `65 px` blur, `Add/Screen`, `62%` | `45%`, `#140B07` | `55%`, feather `35%` |
| **Night Indoor (Room)** | `#0E1624` / `#060A12` | `#2F3C59`, Top-Left `32°`, `42%` | Moon `#5B7399` (`2.0 px`) + Diya `#D9822B` (`1.5 px`) | Window beam `#5A7099` (`36 px` blur, `Screen`, `28%`); Diya `#FF9D33` (`48 px`, `Screen`, `35%`) | `55%`, `#04070E` | `68%`, feather `30%` |
| **Night Exterior** | `#090E1A` / `#151E33` | `#262F4B`, Top-Down `15°`, `35%` | `#4E628A`, `1.5 px` | None (or torch cone `#D6D4CC`, `18 px` blur, `Screen`, `40%`) | `68%`, `#010305` | `72%`, feather `28%` |

---

## 3. Character Styling, Anti-Sticker Blending & Micro-Animation
- **Original Characters Only:** Use `vikram`, `meera`, `investigator`, `pandit`, `tantrik`, `dadi`, or original names. Never draw copyrighted characters.
- **Proportions & Linework Lock (at 1080p):**
  - Adult/Teen head-to-body ratio `1:4.8` (Child `1:4.0`); elongated neck (`32%–38%` of head height).
  - Use `face_style='illustrated'` with **clean uniform vector strokes** (no tapered brush strokes, no heavy cross-hatching): outer silhouette `#14100E` uniform `3.0 px` (`stroke-linecap: round`); inner folds/facial details `#1E1714` uniform `1.5 px`.
  - **Shading:** Flat earthy base fill + 1-step soft linear gradient shadow along non-key side (`Multiply` `20%–28%`, `#3B2314`) + under-chin cast shadow (`#6E452B` at `35%`).
  - **Clothing & Hair:** Minimal fold density (`1–3` simple curved lines per garment), desaturated earthy palette (`S = 22%–48%`, `L = 20%–68%`), solid dark hair (`#151721`–`#232634`) with `2–3` subtle parting lines (`#3A3A46` at `40%`).
- **Anti-Sticker Lighting Blend (MANDATORY — Alpha-Masked at Z-Index 95 over Character Group):**
  - *Evening / Dusk:* Multiply tint `#3C2218` at `32%` + Left Rim `#E6A96C` (`2.0 px`).
  - *Night Indoor:* Multiply tint `#0D1930` at `56%` + Left Moon Rim `#5B7399` (`2.0 px`) + optional Right Diya Rim `#D9822B` (`1.5 px`).
  - *Night Exterior:* Multiply tint `#081024` at `65%` + Top-Left Rim `#4E628A` (`1.5 px`).
  - Darken character outlines to `#0B0908` in night scenes; never leave bright un-tinted whites.
- **Expressions, Lip-Sync & Alive Micro-Motion:**
  - Match every dialogue beat with `EXPR` (`neutral`, `happy`, `worried`, `angry`, `sly`, `think`, `sad`, `shock`, `fear`, `suspicion`, `intense`, `dread`, `smirk`).
  - **Fear / Shock Cue:** Shrink pupil from `38%` to `24%` of eye width (exposed sclera) + `+14°` inner-brow lift + subtle `#2B1B17` under-eye shadow crescent (`25%`).
  - **Lip-Sync:** Snappy hard-cut viseme swaps every `2–4 frames` (`66–133 ms`), zero jaw morphing, returning to closed mouth on pauses `>= 150 ms`. Cavity `#3B1518`, tongue `#8C3B3E`, teeth `#DDD6CE`.
  - **Blinks & Idle:** Blink every `3.2–4.8 s` (`5 frames` total at 30 fps: `1f` half -> `2f` closed -> `1f` half). Gesture easing `cubic-bezier(0.45, 0.05, 0.55, 0.95)`. Idle breathing `torso scaleY 1.000 -> 1.012` over `3.2 s` + head bob `±2.5 px` Y (`+0.3 s` offset).

---

## 4. Depth of Field, Grounding, Textures & Post-FX
- **Strict Z-Index Stack (Back -> Front):**
  `10` BG Wall/Sky -> `20` BG Props/Doors -> `30` MG Floor/Rug -> `40` Ground Contact Shadow -> `50–90` Character Rig (Back Arm -> Legs -> Torso -> Head/Face -> Front Arm) -> `95` Anti-Sticker Lighting/Rim -> `100` FG Prop/Silhouette -> `110` Light Beams/Fog/Dust -> `120` Radial Vignette & Film Grain -> `130` Typography/UI.
- **Depth of Field Gaussian Blur (at 1080p):**
  - *Wide Shots:* BG `0–2 px`, MG `0 px`, FG `0–3 px`.
  - *Medium / Close-Up Shots:* Wrap BG in `blur_layer(c, bg_fn, radius=14.0–18.0)` (MG `8–10 px`), keep Character `0 px` razor sharp, and add `fg_silhouette(c, kind='doorframe'|'pillar'|'branch'|'bars'|'table', blur_r=4.0–6.0)` on tension shots.
- **Grounding & Surface Textures:**
  - Floor contact shadow (`ground_shadow=True`): soft ellipse directly under feet/props (`#0B0908`, `10 px` blur, `scaleY: 0.22`, opacity `45%` day / `65%` night) + `40 px` wall-to-floor ambient occlusion gradient (`#000000`, `35% -> 0%`).
  - Add `8%–12%` mottled plaster/grunge overlay + thin vector wall cracks (`1.2 px`, `#2A1F18`, `65%`) on flat walls/floors so sets never look plastic.
- **Film Grading, Particles & Typography:**
  - Saturation `78%–85%` (Day/Dusk), `62%–72%` (Night); Contrast `+8%` S-curve; Black lift `#100B0B` (Evening) / `#040301`–`#010305` (Night); pure `#000000` only on title cards & torch masks.
  - Monochrome film grain `2%–4%`; Supernatural glitch/ghost reveal chromatic aberration `2.5 px` horizontal R/B split.
  - Particles: Sweeping dust/atmosphere specks `2–4 px` `#DCD7CE` (`55%–75%` opacity).
  - **Hindi / Devanagari Text:** NEVER pass Devanagari to Cairo's `show_text()`. Always route via `hindi_text()` (Pillow + `libraqm` + `Noto Sans Devanagari Bold`): main title `#EDDDD5` + subtle outer glow `#984149` (`8 px`, `30%`), subtitle `#984149`, `450 ms` fade + scale `0.96 -> 1.00`.

---

## 5. Camera Framing, Anti-Repetition & Script-Action Rules (MANDATORY)
1. **Framing Ratios & Camera Motion:**
   - Never place characters tiny/far away. Target frame-height ratios: Wide `52%–62%` (`scale >= 1.50`, brief `2–3 s`), Medium `55%–68%` (waist-up), Medium Close-Up `78%–88%` (chest-up, head `36%–42%`). Spend **75%+ of the episode** in `medium`, `medium_close`, `closeup`, and `ecu`.
   - Dialogue Ken Burns push-in: `scale 1.00 -> 1.06` over `4.0–6.0 s` (`easeOutSine`). Establishing horizontal pans: `35–55 px/s`.
   - **Controlled Scare Shake:** `shake_offset(t, amp=6, decay=4.5, t0=hit_t)` (`±6 px` at `15 Hz` for `0.4–0.8 s`) + `flash(c, t, hit_t)`.
   - **Cuts & Transitions:** Avg shot `3.5–5.5 s` (`1.2–2.2 s` during climax/scares). `85%` Hard Cuts (`0 ms`), `10%` Dip-to-Black (`400 ms` fade-out, `200 ms` hold, `400 ms` fade-in), `5%` Cross-dissolve (`500 ms`) for flashbacks/time jumps.
2. **Anti-Repetition Camera Angle Lock:**
   - Never repeat the same background composition for >2 consecutive shots. Film every location from **3–4 distinct angles** (Front, Side/Profile, Over-Shoulder, Low-Angle, POV, ECU Prop Insert).
   - No character may stay at the same `(cx, scale, angle)` across two consecutive cuts.
3. **Script-Action Illustration Rule (No Skipping Physical Actions):**
   Every specific physical action in the voiceover MUST have a dedicated illustrated shot (never substitute a talking head):

   | Script Action | Required Visual Shot |
   | :--- | :--- |
   | Phone / walkie-talkie | `ecu` or `closeup` with prop at ear |
   | Writing / pen drop | Insert shot of hand + pen + register page |
   | Running (corridor / village) | Side-view running pose with motion blur / speed lines |
   | Crouching / hiding | Low-angle shot, character crouched under desk/bed |
   | Matchstick / diya lighting | `ecu` flame insert (each attempt a separate cut) |
   | Cold breath / frost / window glow | `ecu` breath puff or over-shoulder blurred window POV |
   | Ritual circle / bhasm / rangoli | Top-down/angled `ecu` of floor pattern |
   | Torch beam hits ghost face | Oval torch mask iris-open (`350 ms`) + ghost illuminated + `±6 px` shake |
   | Clock / time mention | Dedicated `ecu` insert of clock face |

4. **Beat Diversity (Per 5-Min Episode):**
   - `>= 8` distinct background compositions, `>= 4` POV/prop inserts, `>= 2` movement/running shots, `>= 1` supernatural/ritual shot.
   - Avoid talking-head sequences >15s straight; insert 1 action/environment/prop cut after every 2 dialogue shots.

---

## 6. Audio-Visual Sync & Hindi Storytelling Playbook
- **Audio Blueprint (`AudioTimeline` + `loudnorm=I=-14`):**
  - Night room tone: low sub-drone (`55–80 Hz`, `-24 LUFS`) + distant crickets (`-32 LUFS`). Shift BGM mood at scene changes (never loop same cue >60s).
  - **Pre-Scare Silence Gap (MANDATORY):** Drop BGM completely for **`0.4–0.7 s`** immediately before every sudden horror reveal/stinger.
  - **Frame-Exact Triggers:** Power cut = 1-frame hard cut to `#0A101D` synced to relay click; Rule-break red slash = `180 ms` draw + deep sub-hit + `4 px` 3-frame shake; Broom/footsteps = dust burst on contact frame 1.
- **Channel Identity Formula:**
  - Anchor episodes around 1–2 recurring characters (e.g., `investigator` / `vikram` + signature **Laal Diary** prop).
  - Use 2nd-person POV (`"Aap"`, `"Tum"`) in grounded Indian locations (Haveli, Sarkari Hospital, Village Courtyard, Night Train) with 3 layers: **Rules/Hook (`rule_banner` / `parchi`) -> Investigation/Decoding -> Psychological/Emotional Plot Twist**.

---

## 7. Core API Quick Reference (Locked to Folklore Spec)
```python
# Character with folklore moon/diya rim light, contact shadow & expression:
character(c, 'vikram', t, pose='hold', expr='suspicion',
          rim=hexc('5b7399', 0.85), rim_side=1, ground_shadow=True)

# 1080p Cinematic DoF blurred background + sharp character + blurred FG frame:
blur_layer(c, lambda ctx: set_dark_corridor(ctx, t, mood='horror'), radius=16.0)
character(c, 'meera', t, pose='idle', expr='fear', rim=hexc('d9822b', 0.85), ground_shadow=True)
fg_silhouette(c, kind='doorframe', blur_r=5.0)

# Controlled horror shake + smooth camera push-in:
shk = shake_offset(t, amp=6, decay=4.5, t0=2.0)
c.save(); cam_transform(c, lt, dur, depth=1.0, zoom=(1.00, 1.06), focus=(960, H*0.42), shake=shk)
# ... draw world / character + anti-sticker night tint overlay ...
c.restore()

# Hindi Devanagari overlays:
rule_banner(c, t, 0.5, 4.5, "NIYAM #1", "आठवें फेरे पर हाथ छोड़ देना")
parchi(c, t, 1.0, 1450, 480, "पुरानी पर्ची", ["1. आधी रात को बाहर मत देखना", "2. दिया बुझने मत देना"])

# Synced Horror BGM + Pre-Scare Silence + Voice-Over Ducking:
from audio_kit import AudioTimeline
ax = AudioTimeline(dur=30.0)
ax.add_bgm("bgm_horror", vol=0.22)  # mute 0.4-0.7s before jumpscare at t=8.0
ax.add_sfx("door_creak", t=1.2, vol=0.75)
ax.add_sfx("riser_2s", t=5.4, vol=0.70)
ax.add_sfx("jumpscare", t=8.0, vol=0.85)
ax.render("final_audio.m4a", voice_path="voiceover.mp3", duck_bgm=True)
```

---

## 8. Coding Agent Execution Discipline (NON-NEGOTIABLE)
1. **Modular Edits & Auto-Save:** Keep scene layout, lighting/grading, camera/timeline, and audio cleanly separated. Save files to disk immediately after every edit. Never write `// ...rest of code` or `# ...same as before` shortcuts.
2. **QC First + Strict Quality Gate (Max 3 Auto-Fix Rounds):**
   - Always render a 2x2 QC contact sheet (`qc` mode) or 2–3 sample stills before full MP4 encode.
   - Audit rendered stills against Sections 2–5: verify zero neon colours, proper `14–18 px` BG blur on close-ups, dark anti-sticker tinting on characters, visible floor contact shadows, and zero overlay overlaps.
   - If ANY check fails, immediately patch the code, save, and re-render QC (up to **3 auto-fix rounds**) before replying with a short PASS/FAIL checklist.
3. **`DIFF_LOG` & `NEVER_REPEAT.md`:**
   - When given an external visual `DIFF_LOG` (`D1, D2, D3...`), fix 100% of listed items without breaking working scenes.
   - After every confirmed fix, append a 1-line permanent rule to `NEVER_REPEAT.md` so the same visual or coding bug never happens again.