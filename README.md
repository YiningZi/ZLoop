# ZLoop · Blender 环线周长测量与缩放

**选中一条闭合边环**，测量周长并局部缩放。想在没有边环的位置画线测量？用 [ZLM](https://github.com/YiningZi/ZLM)。

Measure a closed edge loop in Blender and resize it to a target circumference with local falloff. To measure between loops, draw a cross-section with [ZLM](https://github.com/YiningZi/ZLM).

**[下载插件 · Download ZIP](https://github.com/YiningZi/ZLoop/releases/latest)** · [中文说明](#中文说明) · [English quick start](#english-quick-start) · [反馈 · Issues](https://github.com/YiningZi/ZLoop/issues)

![ZLoop 功能示意：测量闭合环线，输入目标周长，进行局部平滑调整。 / Measure and resize a closed edge loop](docs/images/feature-overview.png)

上图按操作顺序展示测量、目标周长缩放和局部衰减。图中 60 → 66 mm 是示例尺寸，模型为原理示意。详细说明见 [功能图解](docs/FEATURES.md)。

## 中文说明

### ZLoop 环线工具

为 Blender 网格建模提供中文环线测量与周长调整。适合调整手指指围、管状网格截面等需要精确周长的局部位置。

当前插件版本：**2.2.1**。最低声明版本：**Blender 4.4**。网格回归测试已在 **4.4.3 / 5.1.1** 通过。

## 安装

1. 从 [Releases](https://github.com/YiningZi/ZLoop/releases/latest) 下载 `ZLoop_Addon_2.2.1.zip`。GitHub 的“Source code”ZIP 是整个开发仓库，安装时应选择带 `ZLoop_Addon_` 前缀的插件包。
2. 在 Blender 的“编辑 → 偏好设置 → 插件”菜单选择“从磁盘安装”，选择该 ZIP 并启用插件。
3. 在 3D 视图按 **N**，打开 **ZLoop** 标签页。

更新时先禁用旧版，再安装新版并启用。插件使用同一个 `zloop_addon` 模块名。注册、注销会清理本插件的 RNA 类和 Scene 属性；这不能替代 Blender 对所有旧模块的加载管理。

## 使用

1. 选择网格物体，进入编辑模式，选择一条完整闭合环线。
2. 点击 **测量当前环线**，在 Blender 状态栏查看总长度、边数和平均边长。
3. 输入 **目标周长**，设置衰减参数，点击 **应用环线缩放**。需要撤销时按 **Ctrl + Z**。

面板始终显示；缩放需要处于网格编辑模式并选中有效闭合环线。当前版本每次调整一条环线。

### 用圆柱体试一次

1. 新建公制场景，单位比例设为 1。添加半径 1 m、高 2 m、顶点数为 32 的圆柱体，保持默认朝向和缩放。
2. 进入编辑模式，在竖边上用 `Ctrl+R` 添加 9 条等距水平环切线，右键取消滑移。切到边选择模式，取消全选，再用 Alt + 左键单击正中间的一条水平边，确保只选中这一圈。点击 **测量当前环线**。
3. 预期周长约为 **6.273 m**，因为截面是正 32 边形。将 **目标周长** 设为 `6 m`，开启 **自动衰减**，点击 **应用环线缩放**，复测并检查两端是否保持原状。

## 局部影响控制

| 选项 | 行为 |
| --- | --- |
| 自动衰减 | 按环线转角、边长和相邻网格间距估算影响半径；属于局部几何启发式，不是曲面重建算法。 |
| 仅影响相连项 | 默认开启，沿网格连接计算比例编辑距离，避免仅因空间靠近就带动其他手指。 |
| 衰减半径 | 关闭自动衰减后手动设置影响范围。 |
| 衰减类型 | 选择平滑、球形、线性等 Blender 比例编辑曲线。 |

调整指围建议同时开启 **自动衰减** 和 **仅影响相连项**。手指通过掌部相连，过大的半径仍可能传到其他手指。

![关闭与开启仅影响相连项的对比：开启后沿网格路径限定局部影响，靠近的邻指不会仅因空间距离受到调整。](docs/images/connected-falloff.png)

更多说明：[插件使用说明](zloop_addon/README_CN.md)、[已知限制与改进计划](docs/KNOWN_ISSUES.md)。

## 版本与维护

- [版本更新日志](CHANGELOG.md)：按版本记录新增、修复、行为变化及验证情况。
- [贡献与修改指南](CONTRIBUTING.md)：修改代码、运行验证与提交问题的方法。
- [维护与发布流程](docs/MAINTENANCE.md)：版本号、打包、标签和 Release 的管理。
- [历史版本记录](docs/VERSION_HISTORY.md)：各版本的来源与归档范围。

## 许可证

Copyright (C) 2026 YiningZi (SeventhSlice)。

本仓库的源码、文档和原创示意图采用 **GNU GPL v3 或更新版本**（`GPL-3.0-or-later`），另有声明的部分除外。你可以使用、修改和分发，也可以用于商业用途；分发插件或修改版本时，须按 GPL 提供对应源码并保留版权与许可证声明。软件不附带担保。

许可证完整条款见 [LICENSE](LICENSE)。从 **2.2.1** 起，安装包内包含 `zloop_addon/LICENSE`；旧版安装包的内容保持原样。

## 本地构建

打包只使用 Python 标准库，不需要 Blender：

```bash
python build_release.py
python -m unittest discover -s tests -p "test_package.py" -v
```

安装包与校验文件输出到 `dist/`。脚本自动读取插件版本号，可在 Windows、Linux 和 macOS 上运行。

网格行为测试需要 Blender，且必须在独立后台进程执行：

```bash
blender --background --factory-startup --disable-autoexec --python-exit-code 1 --python tests/test_connected_blender.py
```

[GitHub Actions](https://github.com/YiningZi/ZLoop/actions) 对代码提交运行打包检查及 Blender 4.4.3 / 5.1.1 网格测试。推送与插件版本一致的 `vX.Y.Z` 标签后，通过验证的安装包和该版本说明会发布到 Releases。

逐版变化见 [版本说明索引](docs/version-notes/README.md)。历史测试仅适用于其注明的版本和环境。

## English quick start

1. [Open the latest release](https://github.com/YiningZi/ZLoop/releases/latest) and download the asset named `ZLoop_Addon_<version>.zip`. Skip GitHub’s source archives.
2. In Blender 4.4 or later, open **Edit → Preferences → Add-ons → Install from Disk** from the menu, select the ZIP and enable ZLoop. Press **N** in the 3D Viewport and open **ZLoop**. The controls are in Chinese. See the [English control guide](docs/INTERFACE_EN.md).
3. In Edit Mode, select one closed edge loop. Click **测量当前环线** and check the perimeter in the status bar.
4. Enter the target circumference (**目标周长**), enable automatic falloff (**自动衰减**) and click **应用环线缩放**. Measure again and inspect nearby geometry. Use **Ctrl+Z** to undo.

### Try it on a cylinder

Use metric units at unit scale 1. Add a vertical cylinder with 32 sides, radius 1 m and depth 2 m. In Edit Mode, add 9 evenly spaced horizontal loop cuts with **Ctrl+R**. Deselect everything, switch to Edge Select and Alt-click a horizontal edge at mid-height to select the center loop.

Expect **6.273 m** for the 32-sided perimeter. Try a target of **6 m** with automatic falloff and check both ends after resizing. Connected falloff can reach nearby regions through shared geometry, including other fingers through the palm.

[Report a problem](https://github.com/YiningZi/ZLoop/issues) · [Contributing (中文)](CONTRIBUTING.md) · [GPL-3.0-or-later](LICENSE)
