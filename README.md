# iPad Pro 远程桌面（Apollo + Moonlight + Tailscale）

> 这是作者的第一个开源项目 🎉 它记录了把 iPad Pro 当作轻薄本来远程使用 Windows 电脑的真实搭建与踩坑过程——包括黑边、虚拟屏残留、异地连不上这些真实遇到的问题和最终修法。欢迎提 issue 和 PR，一起把这套方案打磨得更好。

## 目标效果

- iPad Pro 11 英寸（M5，原生分辨率 **2420×1668**）远程控制 Windows PC
- 以 iPad **原生分辨率 2420×1668 @ 120Hz** 运行，**无上下黑边**
- 同一局域网可连；不在同一网络时，经 **Tailscale** 组网异地连接，体验与局域网一致
- 断开后电脑物理屏自动恢复单屏，不留拖不到的「幽灵副屏」

以上效果已在作者的设备上实测通过（局域网 + Tailscale 异地均验证）。

## 架构

```text
┌─────────────┐   Moonlight（串流客户端）    ┌──────────────────────────────┐
│  iPad Pro   │ ───────────────────────────▶ │  Windows PC                  │
│  2420×1668  │   局域网直连 / Tailscale 组网 │  Apollo（串流主机，Sunshine fork）│
│  @120Hz     │ ◀─────────────────────────── │  └─ SudoVDA 虚拟显示驱动       │
└─────────────┘        视频流 + 输入回传        │     连接时按客户端分辨率建虚拟屏 │
                                              │     断开时移除虚拟屏           │
                                              └──────────────────────────────┘
```

核心思路：不用物理屏的分辨率硬凑 iPad，而是让 Apollo 在连接时按 Moonlight 请求的分辨率（2420×1668@120）动态创建一块虚拟显示器并设为主屏，捕获这块虚拟屏串流；断开时移除虚拟屏，物理屏恢复原样。比例完全一致，所以没有黑边。

## 硬件与软件环境（作者实测）

| 项目 | 配置 |
| --- | --- |
| 客户端 | iPad Pro 11 英寸 M5，原生 2420×1668，支持 120Hz |
| 主机 | Windows PC，物理显示器 2560×1600 @ 240Hz，NVIDIA 显卡 |
| 串流主机 | Apollo 0.4.6（Sunshine 的 fork，内置 SudoVDA 虚拟屏） |
| 串流客户端 | Moonlight（iOS） |
| 异地组网 | Tailscale（PC 与 iPad 登录同一账号） |

其他 iPad 型号 / 显示器同理，把分辨率换成你的设备原生值即可。

## 搭建步骤

### 1. PC 上安装 Apollo

从 Apollo 项目发布页下载 Windows 安装包（或 `winget install ClassicOldSong.Apollo`），以管理员权限安装。安装后 ApolloService 会自动启动，Web 管理界面在 `https://localhost:47990`，首次打开设置管理员账号密码（自己保管，不要写进任何仓库）。

> ⚠️ 重要：Apollo 官方强烈建议移除/禁用其他虚拟显示方案，避免冲突。作者之前装过 Sunshine + Virtual Display Driver，最终把旧 Sunshine 服务和旧 VDD 设备**禁用**（未卸载）后才稳定。只保留一套机制管理显示拓扑。

### 2. Apollo 关键配置

编辑 Apollo 的 `sunshine.conf`（或在 Web 界面里改对应项），关键项如下，完整脱敏示例见 [`config/sunshine.conf.example`](config/sunshine.conf.example)：

```ini
# 不指定 output_name（留空），捕获主屏
headless_mode = disabled
dd_configuration_option = ensure_primary
dd_resolution_option = auto
dd_refresh_rate_option = auto
dd_config_revert_on_disconnect = enabled
isolated_virtual_display_option = disabled
```

要点：

- `dd_configuration_option = ensure_primary`：连接时把虚拟屏设为主屏，窗口自然开在 iPad 上。
- `dd_resolution_option = auto`：按客户端请求的分辨率建虚拟屏。**注意合法值是 `auto`，写成 `automatic` 会被静默降级为 `disabled`，分辨率匹配直接失效——这是作者踩的第一个坑，详见故障排查。**
- `headless_mode = disabled`：物理屏保持亮着，不黑屏。
- `dd_config_revert_on_disconnect = enabled`：断开后回滚显示配置。

同时在 Apollo 的应用列表里，确保 **Desktop** 入口启用了虚拟屏并在暂停时结束会话，示例见 [`config/apps.json.example`](config/apps.json.example)：

```json
{
  "name": "Desktop",
  "virtual-display": true,
  "terminate-on-pause": true
}
```

`terminate-on-pause: true` 很关键：Desktop 默认是「暂停而非结束」，断开后虚拟屏会残留不卸载，物理屏上留下一块拖得到的幽灵副屏、任务栏组件被挤压。加上这一项后断开即清理。

### 3. iPad 上安装 Moonlight 并设置

App Store 安装 **Moonlight Game Streaming**，设置：

| 设置项 | 值 |
| --- | --- |
| Resolution | **Full**，2420 × 1668 |
| Frame Rate | 120 FPS |
| Optimize Game Settings | **Yes**（必须开，否则分辨率匹配不生效） |
| Bitrate | 局域网可拉高（如 60–70 Mbps）；异地建议 20–30 Mbps（60 Mbps 异网实测偶发握手/视频流失败） |
| Touch Mode | Touchpad（当轻薄本用更顺手） |

> Resolution 有 Safe Area 和 Full 两档。Safe Area 会给系统安全区留边；作者实测黑边的主因不是它，但想要满屏原生请选 **Full**。

### 4. 配对与局域网连接

1. iPad 与 PC 连同一局域网，Moonlight 里应该能自动发现 PC；发现不了就手动添加 PC 的局域网 IP（形如 `192.168.x.x`，在 PC 网络设置里看）。
2. 点 PC 后 Moonlight 显示 PIN 码，在 PC 浏览器打开 `https://localhost:47990/pin` 输入 PIN 完成配对。
3. 在应用列表里选 **Desktop** 连接。日常请用 Desktop 入口，不要用内置的 Virtual Desktop 入口（后者暂停不清理虚拟屏）。

### 5. Tailscale 异地连接

1. PC 和 iPad 都安装 Tailscale，登录**同一个账号**，两边都打开连接开关（iPad 上首次会弹「添加 VPN 配置」，点允许）。
2. 在 Tailscale 里确认 PC 节点在线，记下它的 Tailscale 地址（形如 `100.x.x.x`）。
3. 不在同一网络时，在 Moonlight 里手动添加主机，地址填 PC 的 Tailscale 地址 `100.x.x.x`，连接 Desktop 即可。

> 异地连不上的第一排查项：iPad 上 Tailscale 没开。作者第一次异地连接失败就是这个原因——PC 和 Apollo 都正常，iPad 没开 Tailscale 时手动添加 `100.x.x.x` 会直接报 Could not connect to host。

## 日常使用

- 局域网内：打开 Moonlight，点 PC → Desktop。
- 异地：先开 iPad 的 Tailscale，再用 `100.x.x.x` 地址连接 Desktop。
- 退出：在 Moonlight 里断开连接；PC 物理屏应自动恢复单屏原分辨率。
- 如果断开后物理屏没恢复、还能往右拖到不存在的屏幕，见故障排查里的残留清理。

## 故障排查（真实踩坑）

详细版见 [`docs/troubleshooting.md`](docs/troubleshooting.md)，这里列最关键的几条：

1. **上下黑边，画面比例像物理屏**：先查 `dd_resolution_option` 是不是写成了 `automatic`（无效，静默降级为 disabled）。合法值只有 `auto` / `manual` / `disabled`。Apollo 日志里如果客户端请求 2420×1668、实际捕获却是物理屏分辨率，就是它。
2. **虚拟屏建了但没被捕获**：日志出现虚拟屏创建/取名超时后捕获物理屏。可能与旧虚拟显示方案残留、Windows 旧显示配置记录有关；禁用其他虚拟显示方案、清理旧的克隆显示记录后重启 Apollo 服务再试。
3. **断开后幽灵副屏 / 任务栏组件挤在一起**：Desktop 默认暂停不结束，虚拟屏残留。给 Desktop 加 `terminate-on-pause: true`；已残留的，重启 Apollo 服务并清理旧显示记录，必要时重启资源管理器恢复任务栏。
4. **异地 Could not connect to host**：先确认 iPad Tailscale 已开且 PC 节点在线，再查 PC 端 Tailscale 在线状态和 Apollo 防火墙放行。
5. **物理屏黑屏**：不要轻易试「仅虚拟屏」方案，它会按设计熄灭物理屏。本方案用 `headless_mode = disabled` + 虚拟屏主屏，物理屏保持可用。
6. **断开后物理屏不恢复（2026-12-31 凌晨实测）**：误连了内置 **Virtual Display** 入口——它的 `terminate-on-pause=false` 是运行时硬编码，`apps.json` 改不了，断开只暂停、不释放虚拟屏，物理屏回不来。日常**必须用 Desktop 入口**（已配 `terminate-on-pause: true`）。作者另加了守护：内置入口暂停 15 秒无重连，自动重启 Apollo 释放虚拟屏，误连也能自愈。
7. **异网偶发连接弹窗**：`RTSP handshake failed with error 54`（TCP 48010 / UDP 48000 / UDP 48010）或 `No video received from host`（UDP 47998 / 48000）。退出后等 15–20 秒再连通常恢复；异网码率建议 20–30 Mbps（60 Mbps 作者实测有失败也有成功）。`Connection Terminated`（error -1）可能是守护重启 Apollo 时踢掉了当前会话，重连即可；`Slow connection to PC, reduce your bitrate` 就按提示降码率。

## 已知风险

- 作者环境为 NVIDIA 驱动 + HAGS（硬件加速 GPU 调度）开启，该组合与上游报告的「虚拟屏取名失败」特征相近。目前修复后稳定；若黑边再现，下一步考虑关闭 HAGS 重启验证，或回滚显卡驱动。
- Apollo 与原版 Sunshine / Moonlight 的兼容性在演进中，升级前请看 Apollo 项目说明。

## 引用的他人项目

本仓库只是**配置与经验记录**，不包含以下任何项目的代码。各项目版权与许可证以其原仓库为准，使用时请遵守各自的许可证：

| 项目 | 用途 | 链接 |
| --- | --- | --- |
| Apollo（ClassicOldSong/Apollo） | 串流主机，Sunshine 的 fork，内置 SudoVDA 虚拟屏，按客户端分辨率自动建屏 | https://github.com/ClassicOldSong/Apollo |
| Moonlight iOS（moonlight-stream/moonlight-ios） | iPad 串流客户端 | https://github.com/moonlight-stream/moonlight-ios |
| SudoVDA（SudoMaker/SudoVDA） | 虚拟显示驱动，Apollo 内置 | https://github.com/SudoMaker/SudoVDA |
| Sunshine（LizardByte/Sunshine） | Apollo 的上游；作者曾试用原版 Sunshine + 脚本方案，最终禁用 | https://github.com/LizardByte/Sunshine |
| Virtual Display Driver（VirtualDrivers/Virtual-Display-Driver） | 曾试用的独立虚拟屏驱动，最终禁用，避免与 Apollo 冲突 | https://github.com/VirtualDrivers/Virtual-Display-Driver |
| Tailscale（tailscale/tailscale） | 异地组网，让 iPad 在外网也能直连 PC | https://github.com/tailscale/tailscale |

完整致谢见 [CREDITS.md](CREDITS.md)。

## 许可证

本仓库的文档与示例配置以 [MIT License](LICENSE) 发布（作者 Foneyoung）。上表引用的他人项目各自遵循其原许可证，不受本仓库许可证影响。

## 贡献

这是作者的第一个开源项目，文档难免有疏漏。如果你在自己的设备上复现了这套方案（或遇到了新坑），欢迎提 issue 分享你的硬件组合和结果，也欢迎 PR 补充其他 iPad 型号 / 显示器的参数。
