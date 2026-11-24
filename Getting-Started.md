# Getting Started

[简体中文](Getting-Started-zh)

## Requirements

- **Blockbench `5.0.0` or newer** (Desktop or Web).
- Optional, recommended for player animations: **[PAL Bend Player Tools](https://github.com/kltyton/Pal-bend-player-tools) `0.4.2+`**.

## Installing the Plugin

- **Blockbench Plugin Store**: Open `File → Plugins...`, switch to **Available**, search for **AnimCue Studio**, and click **Install**.
- **Local File**: Open `File → Plugins... → Load Plugin from File` and pick `dist/animcue_studio.js`.

The UI switches automatically between English, Simplified Chinese, and Traditional Chinese based on Blockbench's language setting (`File → Preferences → Settings → General → Language`).

## Interface Overview

After loading the plugin, an **AnimCue** panel appears in the left sidebar:

- **Top Toolbar**:
  - `+ Add Actor`: Opens the import menu (Model File, PAL Bend Player, PAL DragonCore Player, Vanilla Entity).
  - Flag icon (`Add Event`): Inserts a `timeline` event marker at the current time.
  - Timeline icon (`Show Active Tracks`): Brings all actor roots, camera, and keyed bones onto the timeline.
  - Import icon: Loads an existing AnimCue `.animation.json` into the open scene.
  - `Export` button: Opens the export dialog.
- **Scene Cards**:
  - **Subject**: The project's primary model (non-participant bones).
  - **Actors**: Numbered cards with role name, resource ID, optional `PAL` / `DragonCore` badge, quick Frame-0 placement, visibility toggle, and `⋮` menu.
  - **Camera**: Add, select, move, preview (`Look Through Camera`), or remove the scene camera.
- **Footer**: Displays the live link status (`PAL 0.4.2` when linked, or `Built-in Bend` in standalone mode) and current actor count.

## Your First Scene in 5 Steps

1. Open your subject `.bbmodel` (for example, a vehicle or boss mob), or create an empty scene from `File → New → AnimCue Scene`.
2. Click **`+ Add Actor`** and choose a model, a PAL player, or a vanilla entity.
   - If the subject uses a single-texture format (such as Bedrock Entity), AnimCue automatically opens a multi-texture `AnimCue Scene` copy (`<Name> · AnimCue`) so textures do not overwrite each other.
3. Double-click the new actor card to jump to **Frame 0** in Animate mode with its root selected, and drag it into its starting position.
4. Animate the subject, actor roots, actor child bones, and optional camera on the same timeline.
5. Click **`Export`** to save a single `.animation.json` containing both the primary animation and the `kltyton:interactions` block.
