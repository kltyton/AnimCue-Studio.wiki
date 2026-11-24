# Actors, Formats & Vanilla Entities

[简体中文](Actors-and-Rigs-zh)

## Multi-Texture Scene Format (`animcue_scene`)

AnimCue Studio registers a dedicated `animcue_scene` ModelFormat with:

- Multi-texture support (`single_texture: false`, `per_texture_uv_size: true`) so every actor keeps its own texture resolution and UV layout.
- Mixed UV support (`optional_box_uv: true`) so box-UV models (OptiFine CEM vanilla mobs, Bedrock models) and per-face UV models (Java, PAL players) coexist cleanly in the same scene.
- `await_loading: true` so double-clicking a saved `animcue_scene` `.bbmodel` loads cleanly once the plugin is installed.

When you add your first actor to a single-texture project, AnimCue Studio clones your project into a new `AnimCue Scene` tab rather than mutating the original file.

## Supported Actor Sources

### 1. Local `.bbmodel` or Bedrock `.geo.json`
- `.bbmodel`: Preserves all groups, cubes, and embedded textures.
- `.geo.json`: Prompts whether to attach a `.png` texture now or skip. If you pick a texture, it is applied to all imported cubes automatically.

### 2. PAL Bend Player & DragonCore Player
Available directly from `+ Add Actor` when **PAL Bend Player Tools `0.4.2+`** is installed. Imports the complete 64×64 bendable player rig with either standard PAL (`torso_bend`, `right_arm_bend`, …) or DragonCore (`Body_Lower`, `Right_Arm_Lower`, …) bone hierarchy.

### 3. Vanilla Entity Templates
Opens a searchable list of vanilla Minecraft entities (backed by Wynem's CEM template catalog with automatic GitHub / jsDelivr fallback mirrors):

- Type to filter by name or ID, then double-click (or click Confirm).
- Vanilla entity PNG textures are downloaded and bound automatically.
- For `player`, outer skin layers (`headwear`, `jacket`, `*_sleeve`, `*_pants`) are parented to their matching body parts so they move together during animation.

## Actor Fields & Management

Each actor stores four properties on its top-level root group:

| Field | Description |
| --- | --- |
| **Role** | Binding key used in AnimCue runtime code (unique per scene; cannot be `primary`). |
| **Asset Type** | `model`, `entity`, `block`, or `item`. |
| **Asset ID** | Minecraft resource ID in `namespace:path` format (e.g., `minecraft:player`). |
| **Rig Mode** | `Auto`, `Bedrock`, `PAL Bend`, or `DragonCore`. |

### Panel & Outliner Actions
Right-click any actor card (or click `⋮`), or right-click any bone belonging to an actor in the Outliner (`AnimCue` submenu):

- **Move at Frame 0**: Switches to Animate mode at `0s`, selects the actor root, and activates the Move tool.
- **Exact Frame 0 Position**: Opens an X/Y/Z numeric dialog that updates (without duplicating) the `0s` position keyframe.
- **Import Animation onto Actor**: Loads a PAL, Emotecraft (`.emote`), DragonCore, or Bedrock animation directly onto that actor's bones.
- **Edit Actor**: Change role, asset type, resource ID, or rig mode.
- **Move Up / Move Down**: Changes actor order in the exported `participants` array.
- **Duplicate / Remove**: Safely switches out of Animate mode internally before modifying the Outliner and restores your mode, animation, and playhead afterward. Both support full Undo/Redo (`Ctrl+Z` / `Ctrl+Y`).

> Keep every actor root group at the top level of the Outliner. Nesting an actor root inside another group is rejected on export.
