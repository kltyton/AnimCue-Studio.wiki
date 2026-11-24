# 常见问题排查

[English](Troubleshooting)

## 提示「角色根组必须在大纲顶层」
检查右侧大纲，把对应的角色根文件夹拖回最外层目录，不要嵌在其他骨骼或文件夹内部。

## 提示「请先安装并启用 PAL Bend Player Tools」
内置 **PAL 弯曲玩家 / 龙核玩家** 预设和 `.emote` 导入依赖 **[PAL Bend Player Tools](https://github.com/kltyton/Pal-bend-player-tools)（`0.4.2+`）**。在 Blockbench 中安装并启用后，合拍面板会自动识别，无需重启。

## 原版实体模板加载失败或无网络
原版实体模型与贴图从 Wynem CEM 模板库拉取（自动回退 GitHub 与 jsDelivr 镜像）。离线或网络受限时，可改用「模型文件」导入本地 `.bbmodel` 或 `.geo.json` + `.png`。

## 提示「角色轨道只支持数值关键帧」
AnimCue 运行端解析 `kltyton:interactions` 下的角色和镜头轨道时仅支持数值 `[X, Y, Z]` 关键帧。请把角色或镜头轨道上的 Molang 表达式改为具体数值（主体骨骼上的 Molang 不受限制）。

## 打开保存的 `animcue_scene` `.bbmodel` 提示格式不识别
请先确认已安装并启用 **AnimCue Studio**。插件自 `0.3.0` 起声明了 `await_loading: true`，保证双击 `.bbmodel` 启动 Blockbench 时先完成 `animcue_scene` 格式注册再打开文件。

## 问题反馈
欢迎到 [GitHub Issues](https://github.com/kltyton/AnimCue-Studio/issues) 提交反馈，附上你的 Blockbench 版本、插件版本、是否安装了 PAL Bend Player Tools 以及复现步骤即可。
