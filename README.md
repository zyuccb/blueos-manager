# BlueOS Manager（vivo WATCH GT 2）

一个 KSU 风格的手表端管理器，面向 **vivo WATCH GT 2 / BlueOS 3 / 432×514 方屏**。

## 功能

- 首次打开显示“未安装”
- 点击“安装”后初始化管理器本地核心，进入 KSU 风格主界面
- 主界面底部有「超级用户」「模块」「设置」三个标签（KSU 风格；超级用户为本地模拟，不是实际 Root）
- 「模块」页：本地界面模块，可安装/卸载；模块只修改管理器自己的界面
- 「超级用户」页：Root 状态说明 + 本地授权模拟（BlueOS 无内核 Root）
- 「设置」页：管理器核心状态、设备信息、卸载管理器核心

**重要：这个“安装”只安装管理器自己的本地核心，不写分区、不修改系统、不涉及内核 Root。模块也是本地界面模块，不改系统和其他应用。**
BlueOS 没有内核源码和 Root 权限，无法实现 KernelSU 的驱动/模块注入；这个应用只是本地管理器流程和 KSU 风格界面。

## 安装到手表

1. 在手机安装 **OrbitV / 蓝河助手**
2. 打开 **本地安装**
3. 选择构建出的 `.rpk`，推送到手表
4. 手表应用列表里会出现 **BlueOS Manager**

## 构建

构建使用官方 BlueOS Studio 自带的 `blueos-pack` 工具链（本项目用 `tools/fetch-toolchain.sh` 从官方 dmg 提取，不依赖桌面 IDE）。

GitHub Actions 会自动：

- 下载 BlueOS Studio 2.2.1
- 提取 `blueos-pack` 和 Linux 原生依赖
- 执行 `jax build`
- 上传 `.rpk` 到 Artifacts 和 Release

本地构建（x86_64 Linux）：

```bash
bash tools/fetch-toolchain.sh
~/.blueos-toolchain/bin/jax build
```

## 目录

```
package.json
src/
  manifest.json
  app.ux
  assets/preview.png
  pages/Home/index.ux
  pages/Dashboard/index.ux
tools/fetch-toolchain.sh
```

## 致谢

- 工具链提取脚本参考 [halyfuAWA/blueos-watch-starter](https://github.com/halyfuAWA/blueos-watch-starter)（MIT）
- `blueos-pack` 来自 vivo 官方 BlueOS Studio，不在仓库内分发
- 部分 BlueOS 工程结构参考 [cewnhai/vivo-watchfaces](https://github.com/cewnhai/vivo-watchfaces) 和 [yhc7scorpio/gt2-watchfaces](https://github.com/yhc7scorpio/gt2-watchfaces)

## 限制

- debug 包使用工具链内置调试签名，通过 OrbitV 本地安装
- 不同 BlueOS 版本的 API/签名策略可能不同；本工程在 WATCH GT 2 的 `watch-square / 432×514` 配置下构建
- 没有内核 Root，管理器不具备 KernelSU 的系统级能力
