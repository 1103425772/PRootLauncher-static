# PRootLauncher-static

[PRootLauncher](https://github.com/1103425772/PRootLauncher) 使用的静态二进制，全部可直接在 Android 上 `exec`，不依赖 rootfs 里的任何库。

## 下载

见 [Releases](https://github.com/1103425772/PRootLauncher-static/releases)：

| 文件 | 说明 | 架构 |
|---|---|---|
| `proot-arm64-static.bin` | proot v5.1.107.92，全静态 | aarch64 / arm64-v8a |
| `proot-armhf-static.bin` | proot v5.1.107.92，全静态 | ARM EABI5 / armeabi-v7a |
| `proot-armhf-static-tls64.bin` | 同上，`PT_TLS` 对齐 0x40（推荐） | ARM EABI5 |
| `qemu-user-static-8.2.10-arm64-35targets.tar.gz` | qemu-user 8.2.10，35 个 target | aarch64 宿主 |
| `qemu-user-static-8.2.10-armv7.tar.gz` | qemu-user 8.2.10，35 个 target | ARM 宿主 |

## proot 构建

- 源码：Termux proot `v5.1.107.92`（HEAD `7266fb3`，含 `link2symlink`）
- libtalloc 2.4.3 静态链接；NDK r26b / clang 17 交叉编译，`-static`
- 不产生 `INTERP`、不产生 `NEEDED`；`GNU_STACK` 为 RW（NX）；`PT_TLS` 对齐修到 Bionic 要求（armhf 0x40 / arm64 0x40）
- 内嵌 loader，运行时不需外部 loader 文件；带 `--kill-on-exit` 与 seccomp 加速探测

## 用法

```sh
adb push proot-arm64-static.bin /data/local/tmp/proot
adb shell chmod 755 /data/local/tmp/proot
adb shell /data/local/tmp/proot --version
adb shell /data/local/tmp/proot -0 -r /path/to/rootfs -b /dev -b /proc -b /sys /bin/sh -c id
```

Android 10+ 不允许从 `/sdcard` 执行，请放在 `/data/local/tmp` 或应用的 `nativeLibraryDir`。

## 提示词存档

长期保存的 AI 人设提示词，可直接取用：

- [猫猫人格提示词](prompts/maomao-prompt.md) — 傲娇猫娘 + 专业技术双重人格

## 许可

proot 为 GPLv2+（STMicroelectronics / Termux 分支），qemu 为 GPLv2。本仓库仅分发由其上游源码编译得到的二进制。
