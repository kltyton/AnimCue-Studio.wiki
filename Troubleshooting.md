# Troubleshooting

[简体中文](Troubleshooting-zh)

## "Actor root groups must stay at the top level"
Move the actor's root folder back to the top level of the Outliner (not nested inside another bone or group).

## "Install PAL Bend Player Tools..."
Built-in **PAL Bend Player** / **PAL DragonCore Player** presets and `.emote` import rely on **[PAL Bend Player Tools](https://github.com/kltyton/Pal-bend-player-tools) (`0.4.2+`)**. Install and enable it in Blockbench — AnimCue Studio detects it automatically without restarting.

## Vanilla Entity Templates Fail to Load Offline
Vanilla templates and skins are fetched from Wynem's CEM catalog (with GitHub and jsDelivr mirrors). If you are offline or behind a blocked network, import a local `.bbmodel` or Bedrock `.geo.json` + `.png` instead.

## "Actor tracks only support numeric keyframes"
AnimCue's runtime evaluator requires numeric `[X, Y, Z]` keyframes on `kltyton:interactions` participant and camera tracks. Replace Molang expressions on actor/camera tracks with numeric keyframes (Molang on the primary subject remains supported).

## Opening a Saved `animcue_scene` `.bbmodel` Shows an Unknown Format
Make sure **AnimCue Studio** is installed and enabled before opening the file. From version `0.3.0`, the plugin sets `await_loading: true` so Blockbench waits for the `animcue_scene` format to register when opening `.bbmodel` files directly.

## Reporting Bugs
Open an issue on [GitHub Issues](https://github.com/kltyton/AnimCue-Studio/issues) with your Blockbench version, plugin version, whether PAL Bend Player Tools is installed, and steps to reproduce.
