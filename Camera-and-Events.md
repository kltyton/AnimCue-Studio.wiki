# Camera & Event Markers

[简体中文](Camera-and-Events-zh)

## Scene Camera

![Scene Camera and Timeline Tracks](https://raw.githubusercontent.com/kltyton/AnimCue-Studio/main/docs/images/camera-timeline.png)

Click **Add Camera** in the AnimCue panel (or `Tools → AnimCue → Add Camera`) to create a non-exported `animcue_camera` group.

- The visual camera guide mesh is positioned behind `z = 0`, so previewing through the camera origin is never obstructed by the guide cubes.
- Keyframe the camera's **position** and **rotation** just like any other bone on the timeline.
- Click the **Look Through Camera** (focus) icon on the camera card — or `Tools → AnimCue → Look Through Camera` — to snap the Blockbench viewport camera to the exact world position and forward direction of `animcue_camera` at the current playhead time.
- On export, the camera group is excluded from primary bones and written to `kltyton:interactions.<animation>.camera` with `position` and `rotation` channels.
- Uncheck **Include camera track** in the Export dialog if you want to omit the camera temporarily without deleting it.

## Event Markers

Click the **Flag** icon in the AnimCue panel toolbar (or `Animation → Add Event Marker...`) to insert a named event at the current time (defaulting to the playhead position):

- Events are written to the primary animation's `timeline` effect track.
- Trailing semicolons added by Blockbench's Molang timeline serializer on plain event names (e.g. `grab_handle;`) are stripped cleanly on export (`"0.5": "grab_handle"`), while complex Molang lines are preserved.
- Events survive full export and re-import round trips.
