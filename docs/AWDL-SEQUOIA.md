# AX201 / Sequoia AWDL

2026-11-14，机主在内置 Sequoia 15.8.1 / 24H32、Tiger Lake i5-1135G7 / AX201 上安装候选后反馈：「测试成功了」。这条用户实测反馈支持保留该无线方案；本次没有附带安装后日志，也没有说明传输方向、文件大小或速度，不能写成双向大文件、长期稳定或睡眠已通过。

## 驱动来源

最初按 [laobamac/itlwm PR #53](https://github.com/laobamac/itlwm/pull/53) 的 `ff8db434cace0bf71d3b2991d07db8473378bbbd` 构建。源码排除了 Sequoia 的 AWDL 核心，生成的 Sequoia 包也没有对应类实现，故本机使用的是另一个已有 Sequoia 适配的公开项目，不是直接安装 PR #53。

- 上游：[retropineaple/ForbiddenItlwm v0.5.4-beta.2](https://github.com/retropineaple/ForbiddenItlwm/tree/v0.5.4-beta.2)，源码 `69e88fa0fdb0ef7122f2aee81111651c32260a62`。
- [源码重建提交](https://github.com/Ryanma-YX/ForbiddenItlwm/commit/e75a174dc032ef67c13c6f51772919586f0292f3)：只增加 CI 和离线检查入口，驱动功能源码未改。
- [macOS CI](https://github.com/Ryanma-YX/ForbiddenItlwm/actions/runs/43553903670)：Sequoia Wi-Fi 与配套插件编译通过，离线 host checks 通过，AWDL ABI 槽位审计563/563。系统 bluetoothd 字节匹配未在CI执行；安装前实机只读检查中，四组特征各唯一匹配一次。
- Wi-Fi 版本 ForbiddenItlwm0.5.4，构建标记 `forbidden-0.5.4-beta.2-sequoia`；BTLEAdvFixup0.9.1。

| 可执行文件 | SHA256 | Mach-O UUID |
| --- | --- | --- |
| ForbiddenItlwm | `248bab300f08d00aab76a015ed836b7ac5c845437361663c3b014b8bc993bee8` | `B6F2FBCA-1641-3FB1-BC78-C3B1E4449BFC` |
| BTLEAdvFixup | `7009aa69ff654e5128d9c3be12af615f8a5ad437f5d2744b229a67aae9b05166` | `EF705B8A-9952-3E59-8F49-AD4AB437E070` |

许可证分别见 [Wi-Fi GPL-2.0](../licenses/ForbiddenItlwm-LICENSE.txt) 与 [BTLEAdvFixup GPL-3.0](../licenses/BTLEAdvFixup-LICENSE.txt)；完整对应源码在上述固定提交中。原文件保留各自版权说明。

## 配置

两份 `profiles/config-sequoia-*.plist` 同步了这次无线变更，其他设置仍基于原公开归档；不是本机当前图形/ACPI状态的完整快照。请保留自己的工作配置和原有身份，仅合入需要的无线改动，优先从可独立启动的 USB EFI 测试。不要将空身份模板覆盖到实际EFI。

1. 禁用 `AirportItlwm-Sequoia.kext`、`AirportItlwm.kext` 和 `IntelBTPatcher.kext`。旧文件保留用于回退。IntelBTPatcher 与 BTLEAdvFixup 会挂接相同USB路径，同时启用可能导致Lilu panic。
2. 顺序为 Lilu → IntelBluetoothFirmware → BlueToolFixup → BTLEAdvFixup → ForbiddenItlwm。两个新增包限定Darwin24。
3. 保留现有参数并追加以下上游候选参数组，保留NVRAM Delete中的boot-args：

```text
-btleadv -itlawdlcoexprobe -itlawdliface -itlawdlnativeup -itlawdlcoexrx -itlawdlcoextx -itlawdlcoexmulti -itlawdlcoexdata -itlawdlmitx -itlawdlelicit -itlawdlcaps -itlawdlsvcmerge -itlawdlawsync itlawdlintcoal=4 -itlawdlcoexbatx -itlawdlcoexpeerpause -itlawdlcoexbatrace itlawdltxqueue=4096
```

本机保留Lilu1.7.3、IntelBluetoothFirmware2.5.0、BlueToolFixup2.7.3。编译用Lilu1.7.2 SDK不代表需要降级运行时Lilu。

安装全程在Windows进行，备份后仅修改实际config并新增两个kext共四文件，其他受检EFI文件一致，ocvalidate1.0.8通过，分区布局及固件启动项枚举保持一致。私人config、机器身份、BCD与原始报告不进入公开仓库。

## 验证与回退

安装后先确认普通Wi-Fi和蓝牙，再分别记录AirDrop两方向的发现、接收和发送结果。当前「测试成功」尚未包含具体方向、速度及运行日志。此方案不修复本机睡眠黑屏；不为无线验证重复睡眠实验。

当前普通Wi-Fi位于149/80MHz，上游有同信道Mac→iPhone较慢等已知反馈；本次未更改路由器。更新macOS前，上游要求先去掉 `-btleadv` 启动一次，再更新，以免bluetoothd内存页补丁干扰增量更新。

回退时在Windows恢复此次备份config及原驱动启用状态，移除新增两个包和相关启动参数。若按上面的USB副本试装，也可直接回原内置EFI启动。不要混用图形实验回退。
