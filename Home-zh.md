# AnimCue Studio 中文文档（Wiki）

[English](Home)

欢迎查阅 **AnimCue Studio（合拍创作插件）** 使用文档。本插件让你可以在 Blockbench（`5.0.0+`，桌面版与网页版）同一条时间轴里，把主体模型、多个参与角色、镜头与时间轴事件放一起编排，再导出成一份可直接交给 [AnimCue](https://github.com/kltyton/AnimCue) 运行端播放的 `.animation.json`。

![AnimCue Studio 多角色合拍场景](https://raw.githubusercontent.com/kltyton/AnimCue-Studio/main/docs/images/overview-scene.png)

## 目录

1. **[快速上手](Getting-Started-zh)** — 安装方式、界面功能说明与 5 步做出第一条合拍动画。
2. **[角色导入、多贴图场景与原版实体](Actors-and-Rigs-zh)** — 导入 `.bbmodel` / `.geo.json` / 原版实体模板、自动多贴图转换与角色管理。
3. **[PAL 与 MoreRotation 弯曲联动](PAL-and-MoreRotation-zh)** — 搭配 PAL Bend Player Tools（`0.4.2+`）、龙核玩家骨骼、三轴 `bend` 导出与 `.emote` 导入。
4. **[镜头轨道与事件标记](Camera-and-Events-zh)** — 场景镜头 K 帧、随时预览镜头视角与 `timeline` 事件标记。
5. **[导出格式与坐标约定](Export-Format-zh)** — 导出的 `kltyton:interactions` 结构、校验规则与双向导入对称性。
6. **[常见问题排查](Troubleshooting-zh)** — 常见报错原因与对应处理办法。

## 推荐搭配插件
- **[PAL Bend Player Tools](https://github.com/kltyton/Pal-bend-player-tools)**（`0.4.2+`）— 标准 PAL 与龙核可弯曲玩家骨骼。
- **[ParticleCue Studio](https://github.com/kltyton/ParticleCue-Studio)** — 支持 LumenFX / Photon / Snowstorm / KBR 3D、KilaGraph 节点着色器与合拍多角色定位点粒子预览。
