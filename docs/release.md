# ra9fael.bright 发布与安装流程

## 构建

参照 volume 架构：单个 `bright.exe`（Win32 浮层 + 低级鼠标钩子 + 工作线程，MinGW 静态链接 C++ 运行时），无 Qt 依赖、无附带 DLL。Ninja Release。

```powershell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build
```

产物落在仓库根（与 plugin.json 同目录）。MinGW（GNU 分支）静态链接 C++ 运行时；MSVC 亦可构建。内存上限 `memoryMB: 256`。打包前确认 `brb_tests` 全绿。

## 打包（.wsplugin）

1. 确认 `plugin.json` 的 `version` 与发布 tag 一致
2. `dist/ra9fael.bright-<ver>.wsplugin` = zip，包含且仅包含：
   - `plugin.json`
   - `bright.exe`
   - `README.md`
   - `README.en.md`
   - `LICENSE`
3. 计算 SHA-256：`Get-FileHash dist\ra9fael.bright-<ver>.wsplugin`

## 发布

1. 先手动运行 `release.yml`，指定源码 `ref` 且 `publish=false`；通过后创建并单独推送 `v<ver>` 标签：`git tag -a v<ver> -m "Release v<ver>"`、`git push origin v<ver>`
2. GitHub Actions 自动创建 Release `v<ver>` 并上传 `.wsplugin`；release notes 写变更点、SHA-256、构建命令与硬件要求（外屏需支持 DDC/CI，内屏需驱动提供 WMI 亮度类）
3. 声明为社区原生包（`unreviewed-native`）

## 安装（用户）

- 方式 A（宿主界面）：Win顺 → 插件管理 → 本地安装 → 选择 `.wsplugin` → 确认（unreviewed-native 提示）→ 停用再启用插件（或重启宿主）
- 方式 B（手动）：解包到 `%LOCALAPPDATA%\WinShun\plugins\ra9fael.bright\`（`plugin.json` 必须在目录根部）→ 重启 Win顺
- 首次启用弹权限确认（窗口/钩子、系统设置）；eager 启动，宿主启动即常驻
- 注意：若插件目录是 Junction 指向 worktree（开发机场景），切换主目录分支会影响已装插件——发布机不要用 Junction

## 升级

- 覆盖安装新版 `.wsplugin`，或替换目录内文件后停用/启用插件
- `state.json`（warmRemember）跨版本保留，无需迁移

## 卸载

- 宿主中停用 + 删除，或直接删除插件目录后重启宿主
- 残留：暖色滤镜若开着，卸载前请先关闭滤镜（进程退出时也会恢复原始 ramp 兜底）；`state.json` 随目录删除

## 回滚

- GitHub Release 保留历史版本；下载旧 `.wsplugin` 覆盖安装即可


当前发布入口仅为新版本 tag 与手动运行。新 tag 会自动构建、测试、打包并发布；已有 tag 更新/删除、分支 push 和 PR 不触发。手动发布须指定已有版本 tag 并设置 `publish=true`，不得覆盖已有 Release 附件。完整参数见 [WORKFLOWS.md](../WORKFLOWS.md)。
