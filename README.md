# OpenWrt-BBRv3

[Google TCP BBRv3](https://github.com/google/bbr/commit/90210de4b779d40496dee0b89081780eeddf2a60) 的 OpenWrt 移植补丁。保留原版 BBRv1（`bbr`），新增独立模块 `tcp_bbr3.ko`（`bbr3`）。两种算法可同时加载，新增的 `kmod-tcp-bbr3` 不修改系统默认拥塞控制算法。

## 适配范围

| 源码与分支 | 平台 | Linux 内核 | 补丁目录 | 编译验证 |
| --- | --- | --- | --- | --- |
| [padavanonly/immortalwrt-mt798x-mtwifi · openwrt-24.10-6.6](https://github.com/padavanonly/immortalwrt-mt798x-mtwifi/tree/c377f2a9263b499a6656a290481e19a9824629ea) | MediaTek MT798x · `mediatek/filogic` | 6.6.133 | [patches/6.6](patches/6.6) | 内核、两个模块、IPK 和固件 |
| [LiBwrt/LibWrt · 25.12-nss](https://github.com/LiBwrt/LibWrt/tree/edada9f7a9b588b066cc22884c1dfba21a22d190) | Qualcomm IPQ60xx · `qualcommax/ipq60xx` | 6.12.122 | [patches/6.12](patches/6.12) | 内核、两个模块、APK 和固件 |

**ImmortalWrt MT798x** 使用 [mt7981-ax3000.config](https://github.com/padavanonly/immortalwrt-mt798x-mtwifi/blob/c377f2a9263b499a6656a290481e19a9824629ea/defconfig/mt7981-ax3000.config) 启用 BBRv3 后完成编译。产物包含 12 个设备配置，涵盖 ABT ASR3000、CMCC RAX3000M NAND、小米 AX3000T 和 WR30U 等。已抽查 ASR3000 的 sysupgrade 镜像，确认包含两个 BBR 模块。

**LibWrt** 使用京东云 RE-SS-01（`jdcloud_re-ss-01`）配置完成编译，已核对 sysupgrade 镜像中的两个 BBR 模块。

以上结果仅覆盖表中链接的源码提交和构建配置，均未实机测试。其他分支、机型和内核小版本需要单独验证。

## 补丁说明

每个内核目录包含一套完整补丁。请从同一目录选取以下三个文件。

| 文件 | 作用 |
| --- | --- |
| `openwrt-integration.patch` | 在 OpenWrt 构建系统中注册 `kmod-tcp-bbr3` 并补齐对应的内核配置项 |
| `960-tcp-core.patch` | 补齐 TCP 速率采样、丢包反馈、ECN、TSO 回调和诊断接口，保留 BBRv1 使用的旧回调 |
| `961-bbr3.patch` | 在 960 的基础上加入 `tcp_bbr3.c`、Kconfig 和 Makefile 项，注册算法 `bbr3` |

6.6 版针对该内核的 TCP 位域布局、双参数 `cong_control` 回调和 BTF 接口做了适配。6.12 版使用四参数回调。两套补丁不能混用。

在 OpenWrt 源码根目录应用 `openwrt-integration.patch`。确认编号未被占用后，仅将 960 和 961 放入 `target/linux/generic/hack-6.6/` 或 `target/linux/generic/hack-6.12/`，由内核准备流程按顺序应用。同时编译两个模块时启用以下配置。

```text
CONFIG_PACKAGE_kmod-tcp-bbr=y
CONFIG_PACKAGE_kmod-tcp-bbr3=y
```

补丁改变了 TCP 公共数据结构，内核和相关模块需要使用同一套源码及配置重新构建。不要跨内核构建混用 IPK、APK 或 `.ko` 文件。

上游版本为 `bbrv3-2025-03-18`，基于 Linux 6.13.7。算法保留原始版权和 Dual BSD/GPL 声明。
