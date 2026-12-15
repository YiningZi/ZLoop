# English interface reference

The current release uses Chinese controls. This reference helps English-speaking users follow the existing workflow without changing Blender's language or installing an unofficial build.

| Chinese control | English meaning |
| --- | --- |
| 测量当前环线 | Measure current loop |
| 目标周长 | Target circumference |
| 缩放方向 | Scaling orientation |
| 自动衰减 | Automatic falloff |
| 仅影响相连项 | Connected only |
| 衰减半径 | Falloff radius |
| 衰减类型 | Falloff type |
| 应用环线缩放 | Apply loop scaling |

## Before adjusting a mesh

- Save a copy of your model and verify its physical scale and scene units.
- Use Edit Mode and select one complete closed edge loop.
- Start with a small falloff radius. Connected falloff may still propagate through connected geometry.
- Inspect the result and use Ctrl+Z if needed.

## Reporting a problem

Include Blender and add-on versions, operating system, scene units, steps to reproduce, expected and actual results, and a minimal non-sensitive mesh if possible. Do not upload confidential client scans.

[Download](https://github.com/YiningZi/ZLoop/releases/latest) · [Report an issue](https://github.com/YiningZi/ZLoop/issues)
