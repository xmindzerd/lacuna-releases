# Lacuna Releases

本仓库为 **Lacuna（一键成片）团队版** 的公开纯发版仓库，仅用于托管编译打包后的发行产物与自动更新清单：

- **自动更新清单**：`latest.json`（固定入口：`https://github.com/xmindzerd/lacuna-releases/releases/latest/download/latest.json`）
- **平台发行产物**：Windows x64（`windows_x64`）与 macOS Apple Silicon（`macos_arm64` / `OSM`）团队版完整安装包及轻量补丁更新包（附 SHA-256 校验值）

## 仓库定位与使用原则

1. **绝不含源代码**：软件全部源代码由独立私有仓库保管；本仓库默认分支仅保留本说明文件，所有安装包与补丁均只挂在 GitHub **Releases** 中。
2. **团队免登录自动更新**：本仓库保持公开（Public），团队成员桌面端内置更新器通过 HTTPS 读取本仓库 Releases 下的 `latest.json` 与对应平台更新包，**无需登录 GitHub 或配置 Token** 即可自动检测更新、校验 SHA-256 并安全升级。
3. **跨平台约定**：`latest.json` 统一维护 `windows_x64` 与 `macos_arm64` 节点，确保双端团队版基于同一发布通道同步分发。
