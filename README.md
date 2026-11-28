# shuck for TerraMaster TOS

运行 shuck，检查或格式化 NAS 文件整理和运维用的 Zsh 脚本。上游开发者为 Eric Hauser，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-shuck/releases)

```sh
shuck format --check --dialect zsh organize.zsh
```

示例只检查脚本格式。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/ewhauser/shuck/releases/tag/v0.2.11) · [对应版本源码](https://github.com/ewhauser/shuck/tree/v0.2.11)
