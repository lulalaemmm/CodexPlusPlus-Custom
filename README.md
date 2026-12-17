# Codex++ 定制版 · Windows x64

基于 [BigPizzaV3/CodexPlusPlus v2.9.13](https://github.com/BigPizzaV3/CodexPlusPlus/releases/tag/v2.9.13) 的非官方修改版，2026-12-17 发布。

**[下载 Windows x64 替换包](https://github.com/lulalaemmm/CodexPlusPlus-Custom/releases/download/v2.9.13-custom.1/CodexPlusPlus-Custom-2.9.13-win-x64.zip)** · [SHA-256 校验值](SHA256SUMS.txt)

**[下载完整程序包](https://github.com/lulalaemmm/CodexPlusPlus-Custom/releases/download/v2.9.13-custom.1/CodexPlusPlus-Custom-2.9.13-win-x64-full.zip)**：解压整个文件夹，双击 `codex-plus-plus.exe`。与替换包的主程序相同，不含安装器和 Codex 客户端。程序仍读取当前用户配置。

## 替换与回退

1. 确认已安装 Windows x64 版 Codex++ **2.9.13**。其他版本未验证。等待任务结束，从系统托盘彻底退出 Codex++。
2. 打开安装目录，将原 `codex-plus-plus.exe` 改名为 `codex-plus-plus.exe.bak`，已有备份请另取名。
3. 解压下载包，只将 `codex-plus-plus.exe` 复制到原位置，然后按原方式启动。无需编译或导入配置。`notices/` 为许可说明。

回退时退出程序，移走定制 EXE，将备份改回原名。官方更新可能覆盖修改。包内没有账号、密钥、供应商配置或个人扩展；DSH 和模型渠道需自行配置。

## 主要改动

- 订阅按额度重置时间排序，调整额度刷新和并发会话分流。
- 调整 Windows 重启流程、模型上下文档位和 DSH 会话工具记录展示。
- 硅基流动国内站改为打开官方控制台，国际站保留余额查询。

## 获取对应源码并构建

仓库只维护相对上游的累计差异（39 个文件，测试样例路径已泛化）。GitHub 自动生成的 Source code 压缩包只包含此补丁仓库。将 `custom.patch` 放在当前目录，使用 Git、Rust 和上游要求的 Windows 构建环境：

```powershell
git -c core.autocrlf=false clone --branch v2.9.13 --depth 1 https://github.com/BigPizzaV3/CodexPlusPlus.git upstream
cd upstream
git rev-parse HEAD
# 应为 fbae25c0063137b4707da27446305824e3c8ba9b
git apply --check ../custom.patch
git apply ../custom.patch
cd apps/codex-plus-manager
npm ci
npm run vite:build
cd ../..
cargo build --release
```

上游代码 Copyright © 2026 BigPizzaV3。修改版沿用 [AGPL-3.0-only](LICENSE)，第三方内容见 [声明](THIRD_PARTY_NOTICES.md)。
