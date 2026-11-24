# PAL & MoreRotation Integration

[简体中文](PAL-and-MoreRotation-zh)

AnimCue Studio integrates directly with **[PAL Bend Player Tools](https://github.com/kltyton/Pal-bend-player-tools) (`0.4.2+`)** through the versioned `PalBendPlayerToolsAPI` bridge.

## Automatic Detection

- When **PAL Bend Player Tools `0.4.2+`** is installed, the AnimCue panel footer shows a green dot and `PAL 0.4.2`.
- You can install or reload either plugin in any order — both listen for load/unload events and link dynamically.
- If the PAL plugin is **not** installed, AnimCue Studio falls back to **Built-in Bend** mode: it still detects `*_bend` helper bones (`torso_bend`, `right_arm_bend`, `left_arm_bend`, `right_leg_bend`, `left_leg_bend`) and exports 3-axis `bend` vectors, though built-in player presets and `.emote` import require the PAL plugin.

## Working Together with the PAL Player Panel

When both plugins are active in an AnimCue scene:

1. Select any **PAL** or **DragonCore** actor (or any bone inside it) in the AnimCue panel or Outliner.
2. The right-hand **PAL Player** panel automatically scopes itself to that specific actor (showing e.g. `driver (PAL Rig)` in its footer):
   - Click any limb or dashed blue bend joint on the Steve diagram to select that actor's bone immediately.
   - Click **Skin** to load a custom 64×64 `.png` skin onto **only that actor** without affecting the subject or other players in the scene.
   - Use **Mirror L↔R**, **Reset Bone**, and **Reset All** at any timestamp (all undoable).
   - Watch the live status badge switch automatically between `PAL Original` (X-axis bend only) and `MoreRotation (3-Axis)` (when Y/Z bend rotation is used).

## How Bend Conversion Works on Export

- **Actor child bones**: Keyframes on `*_bend` helper bones are compiled from raw Blockbench values and passed through PAL conversion once (preventing double X/Y mirroring).
- **Strict 3-Vector Output**: AnimCue's runtime curve parser expects 3-element numeric vectors `[x, y, z]` on `bend` channels (never scalars or nested objects). AnimCue Studio enforces strict `[x, y, z]` output for every participant `bend` keyframe.
- **Primary Subject PAL Support**: If your scene's primary subject is itself a PAL / DragonCore player rig (for example, a two-player interaction), the Export dialog offers **Convert subject with PAL / MoreRotation** to convert primary bones as well.

## Importing Existing Animations onto an Actor

Click `⋮ → Import Animation onto Actor...` on any actor card to load:

- PAL Original or MoreRotation `.animation.json`
- Emotecraft `.emote` files (requires PAL Bend Player Tools)
- DragonCore player-model animations
- Standard Bedrock `.animation.json`

If the imported file contains a single clip and you already have an animation selected, AnimCue Studio merges the actor's tracks into the currently selected animation so you can combine existing motions into one multi-actor scene.
