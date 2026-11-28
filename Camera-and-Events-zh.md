# 镜头轨道与事件标记

[English](Camera-and-Events)

## 场景镜头

![场景镜头与时间轴轨道](https://raw.githubusercontent.com/kltyton/AnimCue-Studio/main/docs/images/camera-timeline.png)

在合拍面板点击 **添加镜头**（或菜单 `工具 → 合拍 (AnimCue) → 添加镜头`）会创建一个不参与模型导出的 `animcue_camera` 组。

- 镜头的示意方块全部放置在 `z = 0` 后方，预览镜头视角时不会遮挡视口画面。
- 像普通骨骼一样在时间轴上给 `animcue_camera` 的 **位置（position）** 和 **旋转（rotation）** 打关键帧即可。
- 点击镜头卡片上的 **预览镜头视角** 图标（或 `工具 → 合拍 → 预览镜头视角`），可以把 Blockbench 视口直接对齐到当前时间点 `animcue_camera` 的真实世界坐标与朝向。
- 导出时，镜头组不会混入主体骨骼，而是单独写入 `kltyton:interactions.<动画名>.camera`（包含 `position` 与 `rotation` 轨道）。
- 如果某次导出暂时不想带镜头，直接在导出对话框取消勾选 **导出镜头轨道** 即可，无需删除镜头组。

## 事件标记

点击合拍面板工具栏的 **旗标图标**（或 `动画 → 插入事件标记...`），可在当前时间点（默认填充时间轴游标位置）写入事件名称：

- 事件保存在主动画的 `timeline` 特效轨道中。
- Blockbench 在序列化纯事件名时自动附加的尾部分号（如 `grab_handle;`）会在导出时自动清理为 `"0.5": "grab_handle"`，复杂 Molang 语句则原样保留。
- 导出后再导回工程时，事件标记会完整恢复。
