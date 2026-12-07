# DisplayBrightness — Win顺屏幕亮度插件

通过搜索框和鼠标手势调节屏幕亮度：按住 `Ctrl+Alt` 滚动鼠标滚轮，调整鼠标所在的显示器；也可以在插件设置中改用其他修饰键，或选择一次调整全部显示器。内屏使用 WMI，外接显示器使用 DDC/CI；两种硬件通道都无法使用时，可以用软件遮罩模拟变暗。按住 `Ctrl+Alt` 点击鼠标左键可切换暖色滤镜。插件关键词是 `bright` 或 `亮度`。

英文文档：[README.en.md](README.en.md)

## 远程桌面

在 RDP / mstsc 会话中，Windows 通常只向插件暴露一块虚拟显示器。WMI、DDC/CI 和 gamma ramp 都无法到达物理显示器，插件会在 `bright` 列表中明确说明原因，不会把物理屏误报为“不支持”。默认开启的 `remoteDim` 会在远程会话中使用软件遮罩变暗；如果遮罩影响使用，可以在设置中关闭它。

## 使用方法

### 鼠标手势

手势修饰键可配置。默认组合是 `Ctrl+Alt`；普通 `Ctrl` 的滚轮交给音量插件，其他组合、模拟输入和未识别事件都会原样透传。

| 手势 | 作用 |
| --- | --- |
| 修饰键 + 滚轮 | 按 `gestureTarget` 调整鼠标所在屏幕或全部显示器的亮度，浮层显示新值 |
| 修饰键 + 鼠标左键 | 开关暖色滤镜；需要将 `warmStrength` 设为大于 0 |
| 已识别但没有可用目标 | 吞掉事件，并通过浮层说明原因 |
| 其他输入 | 原样透传 |

### 搜索框命令

在 Win顺 搜索框输入 `bright` 或 `亮度`。留空会列出每台显示器的名称、类型、当前亮度和通道（WMI / DDC/CI）；输入 `bright 70` 会把所有可调显示器设为 70%，超出 0–100 的值会自动限制，并在结果行中说明。

选中某台显示器后可使用以下动作：

- `Enter`：增加 10%
- `Ctrl+Enter`：降低 10%
- `Shift+Enter`：设为 100%

查询本身只读，只有执行动作后才会改变亮度。

### 全局快捷键和浮层

可选的 `hotkeyUp`、`hotkeyDown`、`hotkeyMax` 分别用于提高、降低和设为 100%。宿主支持 `register_hotkeys` 时由宿主注册，否则插件自行注册。亮度变化时会显示一个不激活窗口的浮层，展示当前值和进度条；可以通过 `overlayAnchor`、`overlayOffsetX` 和 `overlayOffsetY` 调整位置，浮层会自动消失。

## 设置

| 设置 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `percentPerStep` | 数字 | 5 | 每格滚轮调整的百分比，范围 1–10 |
| `gestureEnabled` | 布尔 | `true` | 开关鼠标手势 |
| `gestureModifiers` | 选项 | `ctrl+alt` | 滚轮或点击使用的修饰键组合 |
| `gestureTarget` | 选项 | `monitor-under-mouse` | 调整鼠标所在显示器，或一次调整全部显示器 |
| `softwareBrightness` | 选项 | `off` | 关闭、仅模拟不支持的显示器，或总是叠加软件变暗 |
| `remoteDim` | 布尔 | `true` | 是否在远程会话中启用软件遮罩 |
| `softwareMaxDark` | 数字 | 60 | 软件遮罩的最大变暗程度，范围 0–90 |
| `mushroomEgg` | 布尔 | `true` | 开关蘑菇彩蛋 |
| `hotkeyUp` / `hotkeyDown` / `hotkeyMax` | 快捷键 | 空 | 可选的亮度快捷键 |
| `showOverlay` | 布尔 | `true` | 显示或隐藏亮度浮层 |
| `overlayMs` | 数字 | 600 | 浮层停留时间，范围 300–3000 毫秒 |
| `overlayAnchor` | 选项 | `bottom-center` | 浮层锚点：九宫格、鼠标所在显示器或目标显示器 |
| `overlayOffsetX` / `overlayOffsetY` | 数字 | 0 | 浮层像素偏移，范围 ±4000 |
| `warmStrength` | 数字 | 0 | 暖色滤镜强度，范围 0–100；0 表示关闭 |
| `warmRemember` | 布尔 | `false` | 是否在重启后保留暖色滤镜状态 |
| `gestureDebug` | 布尔 | `false` | 是否把手势诊断写入插件日志 |

非法设置会回退到默认值，不会使插件报错。

## 软件亮度模拟

对于电视、投影仪、经过 AV 接收器的显示器或 RDP 虚拟显示器等无法通过 WMI/DDC 调节的屏幕，打开 `softwareBrightness` 后，插件会在该屏幕上覆盖一个半透明遮罩，并通过手势调整遮罩透明度。遮罩不会获取焦点，不会出现在任务栏或 Alt+Tab 中，也不会拦截鼠标点击；插件退出时遮罩会消失。

`softwareBrightness: always` 会在硬件亮度之上继续叠加遮罩；`softwareMaxDark` 控制最暗程度。100% 时遮罩完全透明，不创建遮罩窗口。

## 暖色滤镜和彩蛋

暖色滤镜使用 gamma ramp 调整颜色，不修改 Windows 系统夜灯。开启时保存原始 ramp，关闭或进程退出时恢复；启用 `warmRemember` 后，状态和强度保存在 `WS_DATA_DIR\state.json`。

蘑菇彩蛋默认开启：在同一显示器上持续向上滚动约 4 秒后触发全屏动画。动画只覆盖触发手势所在的显示器，不改变亮度、不抢焦点、不拦截鼠标；点击鼠标左键停止。关闭 `mushroomEgg` 可禁用彩蛋。

## 要求

- Windows 10/11。
- Win顺 0.22.0 或更高版本。本插件是社区原生包（`exe`），插件库会标记为 `unreviewed-native`。
- 宿主运行此常驻插件，`bright.exe` 必须与 `plugin.json` 位于同一目录。
- 内屏需要驱动提供 `WmiMonitorBrightness`；外接显示器需要启用 DDC/CI，并且线材或扩展坞能够传递 DDC/CI。两种通道都无响应的显示器会被标记为不可调，或在软件模拟开启时使用遮罩。

## 构建

需要 CMake、Ninja 和 C++17 编译器（MinGW-w64 或 MSVC）：

```powershell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build
```

构建产物 `bright.exe` 位于仓库根目录，与 `plugin.json` 并列；测试程序 `brb_tests.exe` 位于构建目录。

## 权限与数据

插件声明的权限只有：

- `ui`：安装全局低级鼠标钩子并显示亮度浮层。
- `system:settings`：访问 WMI、DDC/CI 和 gamma ramp 等系统设置接口。

插件不请求 `elevated`、`processes`、`network` 或剪贴板权限，也不会注入输入。

默认不持久化数据。只有开启 `warmRemember` 时，暖色滤镜开关和强度才会写入 `WS_DATA_DIR\state.json`。插件不保存密钥、不联网、不收集遥测。

## 失败处理

- RDP 会话：列表和浮层会说明当前只有虚拟显示器；开启 `softwareBrightness` 或保持 `remoteDim` 开启即可使用软件变暗。
- WMI 不可用：插件会尝试 DDC/CI；仍无法读写时，结果和浮层会说明具体原因。
- `bright 70` 没有可调显示器：返回提示行，不伪造成功结果。
- DDC/CI 写入失败：明确报告失败，不掩盖硬件错误。
- 热插拔或显示器变化：重新建立显示器列表和 DDC 句柄，并重新应用暖色滤镜。
- 其他程序接管 gamma ramp：遵循最后写入者生效的系统行为，插件不会持续争抢。
- 低级鼠标钩子被系统移除：每 10 秒尝试重新安装；连续失败会写入日志。

## 测试与验证

```powershell
ctest --test-dir build
```

纯逻辑单元测试覆盖手势判定、修饰键解析、按屏选择、滚轮累计、亮度和 VCP 数学、软件遮罩、暖色 LUT、彩蛋、查询解析和设置校验。真实进程的 JSON-RPC 往返也已验证，包括初始化、查询、设置变更、快捷键和关闭流程。

硬件亮度、暖色滤镜视觉效果、锁屏恢复、双屏选择和热插拔等项目需要在 Windows 11 双屏控制台会话中按 [docs/tests.md](docs/tests.md) 的手动 E2E 清单验证。远程桌面只能验证虚拟显示器和软件遮罩路径。

## 发布与来源

`v0.1.0` 是仓库首个发布包的源码标签；当前清单版本为 `v0.9.0`。发布构建使用 CMake、Ninja 和 MinGW-w64，程序静态链接运行库，不需要额外的 `libstdc++`、`libgcc` 或 `winpthread` DLL。

这是社区原生插件，需要 Win顺 0.22.0 或更高版本。安装和每次更新都需要用户确认；源码、构建命令和 SHA-256 用于说明来源，不代表代码审查结论。发布与安装流程见 [WORKFLOWS.md](WORKFLOWS.md)。

## 相关文档

- [功能规格](docs/spec.md)
- [测试规格](docs/tests.md)
- [发布与安装](docs/release.md)
- [图标验证](docs/icon-validation.md)

## 许可证

MIT，见 [LICENSE](LICENSE)。
