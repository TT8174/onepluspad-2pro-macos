<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
# OPD2413 / CN701：Android 64 GiB + macOS 实测记录

[English](OPD2413-701-ANDROID64.en.md)

记录日期：2026-12-07。对象是一台一加平板 2 Pro，16 GB RAM / 512 GB，ColorOS `OPD2413_15.0.1.701(CN01)`、A 槽、已解锁 BL。

本分支保留此次成功安装的源快照：[`a550875`](https://github.com/TT8174/onepluspad-2pro-macos/commit/a550875279acbd6ee6231827b4ae6afca4a9ab7c)，基于上游 [`0feb2c8`](https://github.com/yzddmr6/onepluspad-2pro-macos/commit/0feb2c83a317b6e46d26c70edd964d95b2855f9d)。发布时上游已到 v0.6.0；新版主线在本机的适用性需另行验证。选择新版本前请阅读项目的[安装说明](INSTALL.md)和发布记录。

## 结果与适用范围

| 项目 | 本次结果 |
| --- | --- |
| 正常启动 macOS | 机主确认进入桌面或登录界面 |
| 返回原厂 Android | 正常启动；ADB 实读启动完成、启动动画停止 |
| Android userdata | 原始分区 64 GiB；文件系统 `67106816 KiB`，约 63.998 GiB |
| Android 初始化后可用 | 本次约 60.28 GiB，随设置及应用而变 |
| 最终启动镜像 | 全分区 SHA-256 读回与目标一致 |
| 启动健康标记 | PMIC 请求及 guard 的八字节实际读回全零 |
| NVRAM 保留区 | 完整 8 MiB 读回确认全零 |

这是单台设备的基本安装、双启动和容量验收。完整应用工作流、所有外设、长期稳定性和其他固件/容量机型仍需分别验证。

## 空间分配

| 分区 | 实际物理容量 |
| --- | ---: |
| `userdata` | 64 GiB |
| `macos_esp` | 1 GiB |
| `macos_nvram` | 8 MiB |
| `macos_root` | 48 GiB |
| `macos_data` | 372546449408 字节，约 346.96 GiB |

沿用原项目独立的 Root / Data 设计；没有常驻 Linux 或 exFAT 公共盘。原厂 Android 系统及保护分区保留。

本分支的 `boards/erhai/board.toml` 使用既有 `installer.android_gib = 64`。这是容量选择，不是新的硬件上限。该策略同时参与布局验证和 Data 容量计算。

64 GiB 方案的逻辑 Data 为 **355277 MiB**，旧 16 GiB 方案为 **404427 MiB**。必须构建匹配的完整 `android-macos` 包，包括 BOOT、Data seed、ESP、VERSION 和清单；只改 GPT 或沿用旧大 Data 包会造成不匹配。没有进行在线文件系统搬移或缩扩容。

## 701 加载问题与额外前提

本机此前在临时加载合成的 v4 启动镜像时遇到 `Invalid Parameter`。同版固件静态分析与加载对照支持版本元数据兼容性解释；没有抓取设备 CPU 的完整认证执行轨迹。

成功过程显式使用另行准备并验证的 **701 RAM 镜像（C1）**，通过现有 `tools/installer-build` native 路径和 `tools/boot-hook.py` 的解析/封装函数制备。保留 RAM 载荷、头部和 RAM 的 rollback/flags 元数据，将本机原厂 boot 的 OS/security-patch/fingerprint AVB 属性用于其摘要 footer。它仍是 `Algorithm NONE`，不是 OEM 签名。

C1 已经历本机临时加载、park 后的 v4 加载、原厂返回及 PMIC 协议核验。新完整包内的通用 `installer.img` 与 C1 字节不同；本次始终通过 `--installer-image` 明确指定已验证 C1，未使用 `--next-boot`。其他设备须独立取得匹配的原厂材料并核验自己的 RAM 镜像。

此外，实际操作还使用了**私有主机侧适配层**：将 `check-default-boot` 报告 Base64 无损传回、额外读取保留区完整 SHA，以及绑定单次操作和材料。刷盘仍委托原安装器。此层和 C1 镜像没有随源码公开，本分支不能单独构成完整的已验证安装工具包；没有完成对应核验时应停在准备阶段。

## 实际采用的顺序

构建使用 x86_64 Linux（WSL2 / Docker），USB 安装主机为 Apple Silicon Mac、Fastboot 37。短时 Linux RAM 环境只用于维护，没有为 Linux 创建常驻分区。

1. 先保存本机原始 GPT、启动三件套和校验记录到平板之外，并验证原厂 Android 能正常返回。首次解锁、重分区及恢复都会清除数据，需要事先处理个人资料。
2. 原来的 16 GiB 双系统使用对应的 [`79360a9`](https://github.com/TT8174/onepluspad-2pro-macos/commit/79360a925cf80216b10bc214e874e370a52b90a1) 源配置，读取当前完整分区身份、完整启动分区、内存图及标记；执行原恢复函数的只读预览，再保留当时的备份。
3. 在新 64 GiB 整包及匹配恢复材料准备完毕后，用原 `restore_android` 恢复原厂布局和启动三件套。独立读回通过后，正常启动 701，并再次核验型号、A 槽、解锁、原厂 AVB 摘要及启动完成。
4. 再使用 64 GiB 源配置、自己的内存图、完整匹配包和 C1 进行只读安装预览。确认后，沿用原 `android-macos` 安装事务初始化两个系统；不更换 ABL/XBL，不重新上锁。
5. 原安装器完成临时 macOS 启动健康测试、最终启动镜像写入及完整 SHA 读回；保留区另做完整读回。最后正常启动 macOS，再经 UniXNU 返回 Android，实读其文件系统容量。

**恢复配置必须匹配现场布局。** 16 GiB 工具会拒绝 64 GiB 表，64 GiB 工具也会拒绝原来的 16 GiB 表；两者都接受原厂表。不要删除验证器检查来跨过这个限制。现成 `--android-backup` 应指向本机原厂三件套，当前合成 boot 的备份与原厂备份须分开保存。

## 恢复已验证到哪里

本次实际从有效的 **19 项 / 16 GiB 布局恢复到原厂 15 项布局**：分区身份、主备 GPT CRC、序列化 GPT、完整原厂启动三件套及正常 701 返回均核验通过。

主表另作完整 24 KiB、备表完整 20 KiB 字节核对。主表仅存在已追到 gptfdisk 的保护 MBR 四字节规范化差异；GPT 头、数组及其校验未被忽略。

64 GiB 匹配工具对目标表的恢复预览是主机证据；本机 64 GiB 安装及最终 RAM 解析/验证已通过。**没有实际做过 64 GiB → 原厂恢复，也没有证明主备 GPT 同时损坏、损坏 boot、EDL 鉴权或任意断电后的救援。** 正常恢复依赖可用的 bootloader Fastboot、匹配 RAM 和可解析的受支持 GPT。

原厂系统恢复与个人文件恢复是两件事。恢复会清除 userdata/metadata，不恢复已清除的资料；备份和校准数据只能使用本机自己的。错误发生后保留首次错误与现场状态，按实际布局重新审查恢复，不自动反复刷写。

## 分支的三个既有改动与验证

- `1419a4b`：启动健康要求 guard 六字节为规范的字面零，拒绝撕裂清除或无效编码被解码成零的假阳性。
- `79360a9`：最终 boot SHA 不符时停止，不再自动补刷或重启。
- `a550875`：既有 Android 容量配置改为 64 GiB，调整容量测试，保留显式 16 GiB 的旧布局回归测试。

这些源码提交此前已完成独立审查、对应构建/检查和负例验证；最终 64 GiB 源完成 38 项安装器测试及八组依赖构建产物的主机检查。视频可选厂商固件子检查未运行；这些检查不等于视频硬件或完整日用验收。新文档提交不冒称重新构建或重新上机的工件。

## 尚存问题与公开材料

本机曾出现 macOS 休眠后短按电源无法唤醒，实体强制重启后返回 Android；本次容量调整没有定位或修复它。后续主线的睡眠行为需另测。

公开的是源码与去敏后的实测总结。Apple 系统/内核组件、安装镜像、GPT/启动备份、设备身份及校准、账号和会话日志均留在本地。整理与核对使用 OpenAI Codex（GPT-6）；实际屏幕结果来自机主确认，容量来自设备只读测量。
