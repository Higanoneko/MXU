# Rust feature

后端 (`src-tauri`) 用 Cargo feature 承载可选行为。以下功能默认关闭。

## `require_privilege`

Windows 默认继承启动者权限。运行声明了 `permission_required: true` 的控制器时，若当前权限不足，MXU 会在任务开始前提示提权。仅使用普通控制器的项目无需额外配置。

如果项目希望在启动时就请求管理员权限，可以在构建时启用 `require_privilege`。已提权的进程不会重复请求。取消 UAC 后，MXU 继续以普通权限启动，运行任务时仍检查控制器要求。该选项不改变其他平台的启动行为。

```bash
pnpm tauri build --features require_privilege
cd src-tauri && cargo test --features require_privilege
```

- 使用仓库的 [GitHub Actions 构建](../.github/workflows/build.yml) 时，在项目仓库的 **Settings → Secrets and variables → Actions → Variables** 中设置 `REQUIRE_PRIVILEGE`。值为 `true` 时，Windows x64 和 ARM64 构建都会添加上述参数。设为 `false` 或删除变量即可停止添加。
- 如需将选择保存在源码中，可在项目的 `src-tauri/tauri.windows.conf.json` 中配置 `build.features`。Tauri 在本地和 CI 构建时都会读取该文件。命令行和配置文件启用的 feature 会合并，建议只选一种方式。恢复按需提权时，确保两处均未启用该 feature。

```json
{
  "build": {
    "features": ["require_privilege"]
  }
}
```

上述配置在编译时生效。更换启动方式需要重新构建 MXU。使用预编译客户端的项目应选择对应的程序包，修改 `interface.json` 无法改变程序的启动方式。

## `xdg-data-dir`

Linux 数据目录改为 `$XDG_DATA_HOME/{项目名}`（未设置时 `~/.local/share/{项目名}`）。默认关闭，此时与 macOS/Windows 一样按 exe 所在目录存放，旧版 Linux 数据（`config/`、`debug/`、`cache/`）因此无需迁移。

```bash
pnpm tauri build --features xdg-data-dir
cd src-tauri && cargo test --features xdg-data-dir
```

- 项目名取 exe 目录下 `interface.json` 的 `name`（JSONC，缺失时 `MXU`），必须是单段目录名，否则报错。
- `XDG_DATA_HOME` 非绝对路径时被忽略；`HOME` 也无效时报错。
- 开启后配置、日志、缓存、更新包下载目录都会改变，切换构建方式后需重启客户端。

实现见 `src-tauri/src/commands/utils.rs` 的 `get_app_data_dir` / `linux_data_dir`，单测随 feature 条件编译。
