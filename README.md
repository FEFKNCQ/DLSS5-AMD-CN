> **分支声明**
> 本仓库是 [danielblnc/DLSS-NR-on-AMD](https://github.com/danielblnc/DLSS-NR-on-AMD) 的 fork（分支），作为原作者删除后的镜像备份。
> 版权归原作者所有；`LICENSE` 与 `THIRD_PARTY.txt` 原样保留、未作修改，二进制文件未作修改。
>
> **国内 / 网络不佳下载备选**：可直接使用 [本 fork 的 Releases](https://github.com/FEFKNCQ/DLSS5-AMD-CN/releases/latest) 下载。
> 本仓库暂未配置夸克 / 百度网盘链接；如后续提供，将补充到此处。
>
> 已镜像上游最新版 `v0.9.0`：
>
> - [NeuralHub_v0.9.0_setup.exe](https://github.com/FEFKNCQ/DLSS5-AMD-CN/releases/download/v0.9.0/NeuralHub_v0.9.0_setup.exe)
>
> 注意：上游 LICENSE 禁止再分发软件与重新上传 Release。本镜像按用户明确确认保留，使用前请自行确认是否符合上游许可。

# DLSS 5 神经网络渲染 for AMD

在 AMD Radeon RX 9000（RDNA4）、7000（RDNA3）和 6000（RDNA2）显卡上，让你在任意使用 FSR、DLSS 或 XeSS 的 DirectX 12 游戏中运行 DLSS 5 神经网络渲染。

**0.8.0 新特性**：主要 DLSS 功能现已完整移植。DLSS 超分辨率、DLSS 光线重建、DLSS 帧生成，以及 DLSS 神经网络渲染，现可在所有 RDNA4 和 RDNA3 GPU 上运行。RDNA2 正在测试中，目前支持 NR，后续大版本会补齐大多数缺失功能。FSR 超分辨率也已包含，FSR 帧生成与光线重生成将在后续构建中加入。

加入 [Discord](https://discord.gg/5gCwc6mskc) 获取支持、抢先体验新版本和参与测试。

## 下载

从[本 fork 的最新 Release](https://github.com/FEFKNCQ/DLSS5-AMD-CN/releases/latest) 下载 `NeuralHub_vX.X.X_setup.exe`。

## 安装

1. 运行 `NeuralHub_vX.X.X_setup.exe`，按步骤完成安装。
2. 准备一份 `nvngx_dlssnr.dll`（DLSS 5 神经网络渲染，310.8.0.0 或更高版本，可从支持 DLSS 5 的游戏中获取），并导入 NeuralHub。
3. 可选：导入 `nvngx_dlssg.dll`、`nvngx_dlss.dll` 和 `nvngx_dlssd.dll`，以启用 DLSS-FG、DLSS-SR 和 DLSS-RR 功能。FSR 已随管理器内置，可直接使用。
4. 打开 NeuralHub，让它扫描游戏。
5. 在你想使用的每款游戏中安装 mod loader，并配置所需的 DLSS 或 FSR 功能。
6. 启动游戏并**启用 DLSS、FSR 或 XeSS**（任意画质 / 原生抗锯齿均可）。目前 DLSS 帧生成需要 spoofing 和 DLSS-FG 输入。按 **End** 打开游戏内悬浮窗。

## 实际表现

输出画质与 DLSS 在原硬件上的表现非常接近，但仍有少数效果可能无法 100% 正常工作。

性能已达到可玩水平：RX 9070 XT 在 1080p 下使用完整 HT 模型可达 90-100 FPS。作者正在持续提升性能，目标是接近 5070 Ti。请关注新版本。

## 游戏内悬浮窗

按 **End** 打开。使用方向键调整，**Enter** 切换，**PgUp / PgDn** 切换上一个 / 下一个标签页。

## 系统要求

- Windows 11，支持 DLSS、FSR 或 XeSS 的 DirectX 12 游戏。Vulkan 与 Linux 支持计划在未来版本加入。
- AMD Radeon RX 9000、7000 或 6000 系列显卡。
- 已安装 Adrenalin 26.1.1 或更高版本驱动。
- 自备上述 DLL 文件。
- 带反作弊的游戏会拦截 DLL；请仅在关闭反作弊时使用。

## 如何帮助

两种方式：

- 捐赠。令牌和测试硬件成本都很高。捐赠地址：[ko-fi.com/danielblnc](https://ko-fi.com/danielblnc)
- 测试并反馈。在你的游戏中尝试，遇到问题时提交 issue 并附上 `dlssnr_on_amd.log`。可加入 Discord 更快沟通。

## 常见问题

- **这是兼容层吗？** 不是。这是对 AMD GPU 架构上每一套 DLSS 神经网络运行时的完整重新实现，包括 HIP 内核、内存布局和游戏集成，全部从零编写。不包含或在运行时翻译任何 NVIDIA 代码。

## 法律声明

本项目与 NVIDIA 或 AMD 无隶属关系，也未获其背书。DLSS 是 NVIDIA Corporation 的商标，DLSS 程序的所有荣誉归其所有。本项目不包含 NVIDIA 代码或数据，需要用户自行合法获取 DLSS DLL。本软件按“原样”提供，不附带任何保证，使用风险自负。

## 许可

上游 `LICENSE` 为自定义许可，明确禁止再分发软件与重新上传 Release。本 fork 仅按用户明确要求保留镜像，二进制文件未作修改；使用前请确认符合上游许可条款。第三方说明见 `THIRD_PARTY.txt`。
