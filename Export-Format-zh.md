# 导出格式与坐标约定

[English](Export-Format)

## 导出文件结构

AnimCue Studio 导出标准的基岩 `1.8.0` 动画 JSON，并在顶层附加 `kltyton:interactions` 块：

```json
{
  "format_version": "1.8.0",
  "animations": {
    "animation.example.enter": {
      "animation_length": 1.4,
      "bones": {
        "door": {
          "rotation": { "0.4": [0, 0, 0], "1.05": [0, -63, 0] }
        }
      },
      "timeline": {
        "0.5": "grab_handle"
      }
    }
  },
  "kltyton:interactions": {
    "animation.example.enter": {
      "participants": [
        {
          "role": "driver",
          "type": "entity",
          "id": "minecraft:player",
          "bones": {
            "kltyton:root": {
              "position": { "0": [34, 0, -6] },
              "rotation": { "0": [0, 90, 0] }
            },
            "right_arm": {
              "rotation": { "0": [0, 0, 0], "0.5": [-65, 0, -8] },
              "bend": { "0": [0, 0, 0], "0.5": [-42, -18, -12] }
            }
          }
        }
      ],
      "camera": {
        "position": { "0": [-56, 30, -64] }
      }
    }
  }
}
```

## 导出校验规则

- **角色名唯一**：每个角色必须拥有唯一的 `role`（不能为 `primary`，单条动画最多 64 个角色）。
- **根组位于顶层**：角色根组必须直接在大纲根目录，不能嵌套在其他组内。
- **数值关键帧**：参与者轨道和镜头轨道只接受数值关键帧（`[X, Y, Z]` 向量）；主体骨骼轨道仍可使用 Molang 表达式。
- **插值模式**：参与者轨道支持 `linear` 与 `catmullrom`（并保留 `pre` / `post` 阶跃帧）。
- **禁止全局旋转**：参与者骨骼不能启用 `relative_to` 全局旋转，请改用局部旋转或调整 `kltyton:root`。
- **时长自动补齐**：若参与者或镜头的关键帧晚于 `animation_length`，导出时会自动拉长 `animation_length` 覆盖最晚关键帧。
- **包含静止可见角色**：导出弹窗可勾选「包含无关键帧的可见角色」，为静止站立的可见角色写入第 0 帧 `kltyton:root` `[0, 0, 0]`。

## 坐标对称与双向导入

- 非 PAL 轨道（主体骨骼、`kltyton:root`、镜头、普通基岩/原版生物角色）沿用 Blockbench 基岩坐标约定（位移反 X、旋转反 X/Y），导回时自动做逆符号换算。
- PAL / 龙核角色轨道在导出与导入时各经过一次 PAL 南北镜像换算，来回导入导出保持 1:1 对称。
- 可通过面板导入图标、`文件 → 导入 → 合拍动画` 或 Blockbench 原生基岩动画导入把合拍 `.animation.json` 导回场景。如果文件里包含当前场景尚未添加的角色名，已匹配的角色仍会正常导入，并在弹窗中提示缺失的角色列表。
