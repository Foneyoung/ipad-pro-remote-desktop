# 致谢 / 引用的他人项目

本仓库只是作者的**配置与经验记录**，不包含以下任何项目的源代码或二进制文件。方案能成立，靠的是这些开源项目；各项目的版权与许可证以其原仓库为准，使用、修改、分发时请遵守各自的许可证。

| 项目 | 在本方案中的用途 | 链接 |
| --- | --- | --- |
| Apollo（ClassicOldSong/Apollo） | 串流主机。Sunshine 的 fork，内置 SudoVDA 虚拟显示，连接时按 Moonlight 客户端请求的分辨率/刷新率自动创建虚拟屏并设为主屏，断开时移除——这是无黑边原生分辨率的核心 | https://github.com/ClassicOldSong/Apollo |
| Moonlight iOS（moonlight-stream/moonlight-ios） | iPad 上的串流客户端，负责请求 2420×1668@120 分辨率、解码视频流与回传触控/键鼠输入 | https://github.com/moonlight-stream/moonlight-ios |
| SudoVDA（SudoMaker/SudoVDA） | 虚拟显示适配器驱动，由 Apollo 内置调用，实际创建/移除虚拟显示器 | https://github.com/SudoMaker/SudoVDA |
| Sunshine（LizardByte/Sunshine） | Apollo 的上游项目。作者最初试过原版 Sunshine + Virtual Display Driver + 脚本切换主屏的方案，因 Desktop 常驻导致断开触发不可靠而放弃，现已禁用 | https://github.com/LizardByte/Sunshine |
| Virtual Display Driver（VirtualDrivers/Virtual-Display-Driver） | 曾试用的独立虚拟显示驱动，现已禁用，避免与 Apollo 内置虚拟屏冲突（Apollo 官方也建议移除其他虚拟显示方案） | https://github.com/VirtualDrivers/Virtual-Display-Driver |
| Tailscale（tailscale/tailscale） | 异地组网。PC 与 iPad 登录同一账号后，iPad 在外网也能通过 `100.x.x.x` 地址直连 PC 上的 Apollo | https://github.com/tailscale/tailscale |

## 说明

- 本仓库的文档与示例配置以 MIT License 发布（见 [LICENSE](LICENSE)），仅覆盖作者自己写的内容。
- 上表项目的名称与商标归其各自所有者；引用链接仅为致谢与指引，不代表其作者对本仓库的背书。
