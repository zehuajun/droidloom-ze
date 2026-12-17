# droidloom-ze

这是 [denialwm/droidloom](https://github.com/denialwm/droidloom) 的 fork，目标是让 Droidloom 在 **NixOS x86_64 + Intel Arc（DG2 / Alchemist，Xe KMD）** 上可用。

本仓库本身不是完整的源码树：它保存 Nix 开发环境和一组 [StGit](https://stacked-git.github.io/) 补丁。

## 仓库布局

| 路径 | 作用 |
| --- | --- |
| `flake.nix` / `flake.lock` | `x86_64-linux` 开发 shell；提供 `stgit`、`gcc`、`rustc`、`cargo`、`rsync`、`podman`。 |
| `patches/` | StGit 补丁系列 |
| `droidloom/` | 本地上游源码检出 |

## 快速开始

```bash
# 进入开发环境
nix develop

# 检出上游基线；受限网络可改用
# https://v4.gh-proxy.org/https://github.com/denialwm/droidloom.git
git clone https://github.com/denialwm/droidloom.git droidloom
git -C droidloom checkout -b ze-base \
  7fc42b50a3d3395e761d0786dc3d0cc9d4268b0b

# 导入补丁栈
cd droidloom
stg init
stg import -S -t "$(pwd)/../patches/series"
stg series
```

`stg series` 应显示 4 个已应用补丁，最上层是第 4 个。若不在这个基线或已有本地改动，先处理干净再导入，避免把无关变更卷进补丁。

## 补丁系列

| 序号 | 补丁 | 内容 |
| --- | --- | --- |
| 02 | `minigbm-xe-支持-DG2.patch` | `xe` 后端加入 DG2 设备 ID，按 Gen12 选择 modifier order；同时注册 AOSP patch。 |
| 03 | `x86_64-支持-Intel-Vulkan.patch` | 构建并打包 `vulkan.intel`；CellSpec 增加 `vulkan_hal`；setup/更新按 renderer vendor 推导 HAL，supervisor 按 cell 覆盖 `ro.hardware.vulkan`。 |
| 04 | `x86_64-临时禁用-HWUI-Vulkan.patch` | 设置 `ro.hwui.use_vulkan=false`，让 HWUI 走 GLES；保留 `ro.hardware.vulkan=intel` 给显式 Vulkan 应用。 |

## 修改补丁

在 `droidloom/` 中操作补丁栈，修改后回写外层仓库的 `patches/`：

```bash
# 修改当前顶层补丁
stg refresh

# 新建补丁
stg new -m '简短的补丁名'
# ...编辑文件...
stg refresh

# 查看补丁栈和工作区
stg series
stg diff
git status --short

# 导出到外层仓库
stg export -n -p -d "$(pwd)/../patches"
```

同步上游时先在 `droidloom/` 中 fetch，再用 `stg rebase <new-commit>` 重放补丁；解决冲突后 `stg refresh`，重新导出并更新 `series` 里的基线提交。

## 构建与验证

构建命令和受限网络预取细节见上游 [`docs/BUILDING.md`](droidloom/docs/BUILDING.md)。本补丁集使用同一套流程，在 `droidloom/` 目录执行：

```bash
cargo run --locked -j 1 -p droidloom-package -- build
```

快速检查契约测试：

```bash
cargo test --locked -p droidloom-contracts
```
