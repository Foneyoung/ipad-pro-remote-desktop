# 故障排查

本文记录作者在真实搭建中遇到的问题、证据与修法。排查顺序建议：先看 Apollo 日志里「客户端请求分辨率」与「实际捕获分辨率」是否一致，再动配置。

## 1. 上下黑边，画面比例像物理屏

**现象**：Moonlight 已设置 Full 2420×1668、120 FPS、Optimize Game Settings = Yes，连接 Desktop 后仍有上下黑边，内容比例是物理屏的比例（作者为 2560×1600 的 16:10），而不是 iPad 的 2420×1668。

**根因（实测）**：`sunshine.conf` 里写的是

```ini
dd_resolution_option = automatic
dd_refresh_rate_option = automatic
```

Apollo 只识别 `auto` / `manual` / `disabled`，`automatic` 是非法值，会被**静默降级为 `disabled`**，分辨率自动匹配根本没生效。日志证据：客户端两次都请求了 2420×1668×120，但虚拟屏保持 2560×1600，Apollo 最终捕获了物理屏。

**修法**：

```ini
dd_resolution_option = auto
dd_refresh_rate_option = auto
```

改完重启 Apollo 服务再连接。

**顺带排除**：Moonlight 的 Safe Area / Full 两档作者都试过，黑边主因不是 Safe Area；但想要满屏请选 Full。

## 2. 虚拟屏创建了，却没被选为捕获屏

**现象**：日志显示虚拟屏已被驱动创建，但 Apollo 在等待虚拟屏命名/就绪时超时（作者日志约 620ms），随后改去捕获物理屏，画面仍是物理屏比例。

**可能因素**：

- 系统里还有其他虚拟显示方案残留（旧 Sunshine 服务、独立 VDD 驱动、其他远控软件的虚拟适配器），与 Apollo 内置 SudoVDA 冲突。Apollo 官方强烈建议移除其他虚拟显示方案。
- Windows 显示配置里留有旧的克隆/扩展记录，指向已不存在的虚拟屏。

**修法（作者实测）**：

1. 禁用旧 Sunshine 服务与旧 VDD 设备（不必卸载，禁用即可），只让 Apollo 一套机制管理拓扑。
2. 停止 Apollo 服务，清理指向旧虚拟屏的克隆显示记录（Configuration / Connectivity 各一条）。
3. 重启 Apollo 服务，确认空闲状态仅物理屏一块、活动显示路径只有一条，再重新连接验证。

> 清理 Windows 显示记录属于系统级操作，动手前先备份；不要一上来清空整套显示记录。

**已知风险**：作者环境为 NVIDIA 驱动 + HAGS 开启，与上游「虚拟屏取名失败」报告特征相近。修复后稳定；若黑边再现，下一步考虑关闭 HAGS 重启验证，或回滚显卡驱动。不要在没证据时先改驱动/HAGS。

## 3. 断开后幽灵副屏、任务栏组件挤在一起

**现象**：右滑断开 Moonlight 后，PC 分辨率看似正常，但鼠标还能往右拖到一块不存在的屏幕，任务栏几个组件挤在一起。

**根因**：Desktop 入口默认「暂停而非结束」，断开后会话暂停、虚拟屏不卸载，Windows 仍保留指向虚拟屏的活动显示路径。

**修法**：

1. 给 Desktop 入口加 `"terminate-on-pause": true`（见 `config/apps.json.example`），断开即结束会话并移除虚拟屏。
2. 已经残留的：重启 Apollo 服务清理虚拟屏与旧显示记录；任务栏仍异常时重启资源管理器（Explorer）恢复。
3. 日常使用 Desktop 入口，不要用内置 Virtual Desktop 入口（它同样暂停不清理）。

**验证断开恢复**：断开后 Apollo 日志应出现 Desktop 会话终止、虚拟屏移除成功、数秒后显示配置回滚；PC 回到仅物理屏原分辨率/刷新率，任务栏正常，鼠标拖不出物理屏。

## 4. 异地连接 Could not connect to host

**现象**：同一局域网连接成功；不在同一网络时，在 Moonlight 手动添加 PC 的 Tailscale 地址 `100.x.x.x`，提示 Could not connect to host。

**排查顺序**：

1. **iPad 上 Tailscale 开了没有**（作者第一次失败就是这个原因）。打开 Tailscale App，登录与 PC 相同的账号，开关打开并允许 VPN 配置，确认 PC 节点在线。
2. PC 端 Tailscale 是否在线、地址是否仍是添加的那个 `100.x.x.x`。
3. Apollo 服务是否在运行、防火墙是否放行 Apollo（Tailscale 接口在 Windows 上通常被识别为专用网络，确认规则覆盖）。
4. 以上都正常仍连不上，再看 Apollo 日志有没有连接尝试记录，区分「请求没到 PC」还是「到了被拒」。

## 5. 物理屏黑屏 / 键鼠像失效

**现象**：尝试「仅虚拟屏」类方案时物理屏变黑；或窗口都在虚拟屏上，物理键鼠操作像没反应。

**说明**：仅虚拟屏会按设计熄灭物理屏，不要在没准备好恢复手段时试。本方案使用 `headless_mode = disabled` + `ensure_primary`，物理屏保持亮着、虚拟屏为主屏。

**恢复**：先恢复物理单屏再排查。断开 Moonlight 会话通常会触发回滚；若虚拟屏残留，按第 3 条重启 Apollo 服务清理。

## 6. 先试过但放弃的方案（供参考）

作者在 Apollo 之前试过原版 Sunshine + Virtual Display Driver + 脚本切换主屏/迁移窗口/断开守护的拼凑方案，真实连接时问题包括：

- Desktop 入口常驻，连接/断开的 prep-cmd 触发不可靠，断开后虚拟屏残留；
- iPad 变成第二块副屏，要手动拖应用过去；
- 仅虚拟屏测试时物理屏黑屏。

最终迁移到 Apollo（内置虚拟屏、按客户端分辨率建屏、断开自动移除）后闭环。教训：**只让一套机制管理显示拓扑**，不要脚本与内置功能互相打架；脚本手动测通不等于真实客户端路径测通，一定要用 iPad 真连一遍验证。

## 7. 断开后物理屏不恢复：误连内置 Virtual Display 入口（2026-12-31 凌晨实测）

**现象**：异地连接断开后，PC 物理屏没有恢复单屏，虚拟屏（2420×1668@120）仍残留、物理屏不在活动桌面。

**根因（日志实测）**：这次连的是 Apollo 内置的 **Virtual Display** 入口，不是 Desktop 入口。内置入口的 `terminate-on-pause=false` 是**运行时硬编码**，在 `apps.json` 里写 `"terminate-on-pause": true` 也覆盖不了。断开时日志只有会话暂停（Session pausing）和显示回滚，**没有 Virtual Display removed**，虚拟屏不释放，物理屏自然回不来。

**修法**：

1. 日常**只用 Desktop 入口**连接（它配了 `"terminate-on-pause": true`，断开即终止会话、移除虚拟屏）。应用列表里看到 Virtual Display 入口不要点。
2. 作者加了守护兜底：检测到内置 Virtual Display 入口进入暂停状态、15 秒内无重连，就自动重启 Apollo 服务释放虚拟屏，物理屏随之恢复。误连一次也能自愈，不用手动上 PC 处理。
3. 已经残留时：重启 Apollo 服务即可释放虚拟屏并恢复物理单屏。

**验证**：修复后作者实测异网与同网连接均正常，断开后物理屏正常恢复。

## 8. 异网偶发连接弹窗（2026-12-31 凌晨实测）

异地（Tailscale）连接时偶尔出现以下弹窗，退出后重新连接通常就能正常控制：

| 弹窗 | 含义与处理 |
| --- | --- |
| `Connection Failed — RTSP handshake failed with error 54`（提示查 TCP 48010 / UDP 48000 / UDP 48010） | RTSP 握手没走通，多为异网 UDP 通道偶发不通或上一会话未清理干净。退出后等 15–20 秒再连。 |
| `Connection Error — No video received from host`（提示查 UDP 47998 / 48000） | 没收到视频流，同样先退出等 15–20 秒重连；反复出现再查防火墙 UDP 放行与 Tailscale 是直连还是中继。 |
| `Connection Terminated — Error code: -1` | 会话被主机端终止。作者这次是守护任务重启 Apollo 释放虚拟屏时踢掉了当前会话，属于预期副作用，重连即可。 |
| `Slow connection to PC, reduce your bitrate` | 顶部横幅提示带宽吃紧，按提示降低码率。 |

**码率经验**：异网建议 20–30 Mbps。作者实测 60 Mbps 异网有失败也有成功，码率不是唯一因素；降到 20–30 Mbps 后更稳。局域网可继续用 60–70 Mbps。

**通用处理顺序**：先退出、等 15–20 秒、重连 Desktop 入口；仍失败再查 iPad Tailscale 是否在线、PC 节点是否直连、Apollo 服务与防火墙 UDP 47998–48010 放行。
