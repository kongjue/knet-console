> [!IMPORTANT]
> **仓库已合并并归档**：自 **KNet v0.9.0** 起，KNet Console 已完整保留提交历史并合并至主仓库 **[kongjue/knet](https://github.com/kongjue/knet)** 的 [`src/console/`](https://github.com/kongjue/knet/tree/main/src/console) 目录（标准 MIT 许可），并预压缩内置进单一系统安装包。
>
> 后续所有界面开发、Issue、PR 与 Release 发布请统一前往 **[kongjue/knet](https://github.com/kongjue/knet)**；本仓库仅保留历史版本记录与旧版发行资产，已归档为只读状态。

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/mark-dark.svg">
  <img src="docs/assets/mark.svg" width="80" alt="KNet Console">
</picture>

<h1>KNet Console</h1>

<h3>手机和电脑都好用的路由器管理面板</h3>

<p>
  <img src="https://img.shields.io/badge/%E7%89%88%E6%9C%AC-0.8.2-2563eb?style=flat-square" alt="版本 0.8.2">
  <a href="https://github.com/kongjue/knet"><img src="https://img.shields.io/badge/%E9%85%8D%E5%A5%97%E5%9F%BA%E5%BA%A7-kongjue%2Fknet-059669?style=flat-square" alt="配套基座 kongjue/knet"></a>
  <img src="https://img.shields.io/badge/%E9%80%82%E9%85%8D-%E6%A1%8C%E9%9D%A2_%26_%E6%89%8B%E6%9C%BA_%C2%B7_%E6%B7%B1%E6%B5%85%E4%B8%BB%E9%A2%98-475569?style=flat-square" alt="桌面与手机深浅主题">
  <a href="LICENSE"><img src="https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF-MITNC--1.0-0f172a?style=flat-square" alt="MITNC-1.0"></a>
</p>

<p>
  <strong><a href="https://knet-console-demo.kongjue.chatgpt.site">在线演示</a></strong><br>
  全部数据均为模拟数据，不连接或修改任何真实设备。演示版本以站内显示为准。
</p>

<p>
  <strong>简体中文</strong> · <a href="README.en.md">English</a>
</p>

<p>
  <a href="https://github.com/kongjue/knet">配套基座 KNet</a> ·
  <a href="docs/FEATURES.md">功能一览</a> ·
  <a href="https://github.com/kongjue/knet/blob/main/docs/COMPATIBILITY.md">适配机型</a> ·
  <a href="https://github.com/kongjue/knet/blob/main/docs/INSTALL.md">安装教程</a> ·
  <a href="https://github.com/kongjue/knet/blob/main/docs/INSTALL-WITH-AI.md">AI 安装</a> ·
  <a href="https://github.com/kongjue/knet/blob/main/docs/ADAPT-WITH-AI.md">AI 适配指引</a> ·
  <a href="CONTRIBUTING.md">参与开发</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/overview-dark.png">
  <img src="docs/assets/overview-light.png" width="880" alt="KNet Console 网络概览、网口状态、实时吞吐与 DNS 过滤">
</picture>
<br>
<sub>网络概览、网口状态、实时吞吐与 DNS 过滤状态一览（自动跟随深浅主题，演示数据）</sub>

</div>

<br>

**不用刷机，打开浏览器就能看清家里的网络。**

从宽带到网口，再到每一台设备，一张拓扑图就能看清它们怎么连。发现网速变慢，点开设备就能看流量、设限速。遇到断网，还能回看故障前后的线路状态。

我们从中兴路由器开始，目前已在星云 MAX（SR1010）上实测。欢迎开发者一起适配更多机型，补充网口布局、设备图标和不同屏幕下的显示效果，详见 [AI 适配指引](https://github.com/kongjue/knet/blob/main/docs/ADAPT-WITH-AI.md)。

> [!IMPORTANT]
> **必须搭配 KNet 基座使用：** 本仓库是日常使用的 **Web 管理面板**，**必须安装在配套的 [KNet 基座（kongjue/knet）](https://github.com/kongjue/knet) 上运行**，不能单独安装，也不支持原厂固件或其他系统。基座提供底层能力接口与 120 秒界面试用保护，日常请成套安装与升级：**先装/升基座，再装/升面板**。
>
> **已公开发布 [v0.8.2](https://github.com/kongjue/knet-console/releases/latest)。** 安装前请先核对 [机型和固件版本](https://github.com/kongjue/knet/blob/main/docs/COMPATIBILITY.md)。

---

## 能做什么

### 🧰 免刷机三步安装工具箱（KNet-Tool）与 AI 引导

- **保留原厂固件与硬件加速：** 不动原厂系统分区，完整保留原厂 Wi-Fi 与硬件转发；所有改动落在可逆的扩展分区与配置表中，随时可卸载或还原原厂。
- **强制冷备校验与安全加固：** 必须完成原厂配置冷备与校验后才会继续；一键固化持久公钥 SSH，同步关闭明文 Telnet 与静默升级。
- **AI 引导本机向导：** 支持 AI 助手通过无参数 `knet_open_installer` 打开本机向导，密码输入与写入确认留在本机窗口完成，不向 AI 泄露凭据。

### 🛡️ 不怕改坏：界面试用、自动快照与内置救援页

- **120 秒界面试用保护：** 基座与面板分离，新界面先试用，加载成功才算数，120 秒未确认自动退回，换界面不会把自己锁在外面。
- **改动前自动快照：** 升级基座、装插件、换界面前自动备份当前设置，保存不成会先提示确认。
- **内置独立 `/ui/rescue` 救援页：** 面板打不开时也能登录救援页查看退回原因、重装界面、退回上一版、恢复设置或停用全部插件。

### 🌐 全景可视化面板（桌面 & 手机，深浅双主题）

- **全网状态一屏看清：** 提供桌面与手机专属布局及深浅双主题；涵盖无品牌机身网口映射、双宽带 → 主路由 → 子路由 → 终端实时拓扑、家庭户型无线覆盖图与时光机历史回溯，首页只显示未恢复告警。
- **不假装能用：** 根据基座上报的能力动态渲染功能，硬件或固件做不到的自动隐藏，暂时用不了的说明原因。
- **纯局域网零遥测：** 界面与数据全在路由器本地运行，无云端依赖与遥测上报，断外网也能打开管理。

### 🎛️ 精细设备管控与内置双宽带引擎

- **单台设备精细管控：** 支持单台设备上传/下载限速、定时断网、每日流量配额与一键放行 30 分钟；同时支持改名、写备注，查看实时速率与访问记录。
- **内置双宽带引擎：** 支持按设备、网口或权重分流，IPv4 与 IPv6 分开设，主线断网自动故障切换。

### 🔒 加密 DNS、16 槽去广告与全套家庭网络工具

- **加密 DNS 与 16 槽去广告：** DoT/DoH 加密 DNS 多上游并发测速优选；16 槽规则去广告内置 IPv6 防逃逸与闪存预算保护，支持单台设备临时关闭去广告与自定义 Hosts。
- **诊断与常用工具一应俱全：** 一键全链路网络诊断与分线路测速；内置防火墙与端口转发、DHCP 静态分配、远程唤醒（WOL）、SideStore 局域网续签与时钟同步。

### 🧩 热加载 `.kpkg` 插件、三段独立在线更新与原生 AI (MCP)

- **免重启 `.kpkg` 插件与可选代理：** 网页热加载装/停插件，无需重启路由器；按需选装分流代理插件 [KNet Proxy](https://github.com/kongjue/knet-proxy)，在面板里管理节点、出口与规则。
- **三段独立在线更新与 USB 归档：** 基座、面板、代理分开在线更新，支持 Ed25519 签名校验、防降级与国内镜像回退；支持外接 USB 存储备份与日志归档。
- **原生局域网 AI (MCP)：** 内置局域网 MCP 接口，支持 AI 进行只读诊断与分级调优。

每项的用法和限制见 [功能说明](docs/FEATURES.md)。

---

## 界面预览

### 手机端视图

<table>
  <tr>
    <td align="center" width="25%">
      <a href="docs/assets/mobile-overview.png"><img src="docs/assets/mobile-overview.png" alt="手机端网络概览"></a><br>
      <sub>网络概览</sub>
    </td>
    <td align="center" width="25%">
      <a href="docs/assets/mobile-policy.png"><img src="docs/assets/mobile-policy.png" alt="手机端设备限速与定时断网"></a><br>
      <sub>设备管控</sub>
    </td>
    <td align="center" width="25%">
      <a href="docs/assets/mobile-dns.png"><img src="docs/assets/mobile-dns.png" alt="手机端加密 DNS 与去广告"></a><br>
      <sub>DNS 与去广告</sub>
    </td>
    <td align="center" width="25%">
      <a href="docs/assets/mobile-topology.png"><img src="docs/assets/mobile-topology.png" alt="手机端全网拓扑图"></a><br>
      <sub>网络拓扑</sub>
    </td>
  </tr>
</table>

### 桌面端核心页面

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/topology.png"><img src="docs/assets/topology.png" alt="双宽带、子路由与终端实时拓扑图"></a><br>
      <sub>双宽带、主路由、子路由与终端实时拓扑</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/device-policy.png"><img src="docs/assets/device-policy.png" alt="单台设备限速、定时断网与每日流量配额"></a><br>
      <sub>单台设备限速、定时断网与每日流量配额</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/dns.png"><img src="docs/assets/dns.png" alt="加密 DNS 与 16 槽去广告总览"></a><br>
      <sub>加密 DNS、16 槽去广告与单设备临时放行</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/diagnostics.png"><img src="docs/assets/diagnostics.png" alt="一键全链路网络诊断与检查明细"></a><br>
      <sub>一键全链路网络诊断与分线路测速</sub>
    </td>
  </tr>
</table>

<details>
<summary><b>更多桌面端截图（机身网口 / 软件更新 / 插件管理 / 时光机）</b></summary>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/ports.png"><img src="docs/assets/ports.png" alt="机身网口状态映射"></a><br>
      <sub>无品牌机身网口映射</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/update.png"><img src="docs/assets/update.png" alt="基座、面板与代理三段独立在线更新"></a><br>
      <sub>基座、面板与代理三段独立更新</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/plugins.png"><img src="docs/assets/plugins.png" alt="热加载 .kpkg 插件管理"></a><br>
      <sub>热加载 .kpkg 插件管理</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/timeline.png"><img src="docs/assets/timeline.png" alt="时光机历史事件回溯"></a><br>
      <sub>时光机历史回溯</sub>
    </td>
  </tr>
</table>

</details>

<p align="center"><sub>以上截图里的设备和数据均为演示数据，点击图片可查看大图</sub></p>

---

## 与 KNet 基座和代理的关系

**KNet 基座**负责路由器底层能力和安全兜底，**KNet Console** 负责手机和电脑上的日常管理界面，两者紧密配合、按版本成套使用：

```text
路由器原厂固件（保留）
  └── KNet 基座（底层服务、设备管控、双宽带、DNS、能力接口与救援页）
        ├── KNet Console（本仓库：日常管理面板，必需搭配基座）
        └── KNet Proxy  （可选代理插件：按域名/IP 分流，在面板里管理）
```

| 部分 | 仓库 | 定位与必要性 | 依赖与配套版本 | 许可 |
| --- | --- | --- | --- | --- |
| **基座** | [kongjue/knet](https://github.com/kongjue/knet) | **必需**：底层服务与救援页，用 knet 仓库 `companion/` 工具箱安装 | 星云 MAX；版本 **0.8.2** | GPL-3.0 |
| **控制台（面板）** | [kongjue/knet-console](https://github.com/kongjue/knet-console)（**当前仓库**） | **配套必需（日常使用）**：不装只有救援页，不能脱离基座单独安装 | 搭配 **KNet 基座 0.8.x**；版本 **0.8.2** | MITNC-1.0（源码可见） |
| **代理插件** | [kongjue/knet-proxy](https://github.com/kongjue/knet-proxy) | **可选**：按需扩展分流代理 | 搭配 **KNet 基座 0.8.x**（ARM64）；版本 **1.0.5**（包内编号 `zteclash`） | GPL-3.0-only |

按 **基座 → 控制台 → 代理插件** 的顺序安装，更新也按这个顺序。日常只需按产品版本成套搭配：基座 `0.8.2`、控制台 `0.8.2`、代理插件 `1.0.5`。（安装包清单里的内部兼容协议版本由基座自动提供，无需用户关心。）

---

## 参与开发：改哪里，提哪边？

提交 Issue 或 Pull Request 前，请按改动范围选择对应仓库：

| 改动内容 / 问题类型 | 目标仓库 |
| --- | --- |
| 页面样式、布局、手机适配、机身/网口图、翻译、模拟数据 | [kongjue/knet-console](https://github.com/kongjue/knet-console)（**当前仓库**） |
| 路由器后端服务、能力接口、双宽带、限速/断网执行、DNS/去广告、插件宿主、在线更新验签、内置救援页（`/ui/rescue`）、安装工具箱（`KNet-Tool`）、新机型适配 | [kongjue/knet](https://github.com/kongjue/knet) |
| 分流代理核心与规则自动更新 | [kongjue/knet-proxy](https://github.com/kongjue/knet-proxy) |

- **跨仓库改动：** 请先在 [kongjue/knet](https://github.com/kongjue/knet) 更新 `docs/console-contract/` 与后端实现，再到 [kongjue/knet-console](https://github.com/kongjue/knet-console) 提交配套前端 PR 并互贴链接。
- **不确定提哪边：** 统一先在 [kongjue/knet](https://github.com/kongjue/knet/issues) 开 Issue，由维护者协助分流。完整开发约定见 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## 适配

| 机型 | 状态 |
| --- | --- |
| 星云 MAX（ZXSLC SR1010），固件 `V1.0.0.2B7.8000` | 开发和试用机型，有专门的机身图 |
| 其他机型 | 未测试，显示通用机身图 |

控制台跟着基座走，基座不支持的机型控制台也不支持。完整说明见 [knet 适配说明](https://github.com/kongjue/knet/blob/main/docs/COMPATIBILITY.md)。

---

## 安装

1. 先按 [knet 安装说明](https://github.com/kongjue/knet/blob/main/docs/INSTALL.md) 装好配套的 **[KNet 基座](https://github.com/kongjue/knet)**（想让 AI 助手陪你装，见 [AI 安装](https://github.com/kongjue/knet/blob/main/docs/INSTALL-WITH-AI.md)）。
2. 在基座内置的救援页上传 `knet-console-0.8.2-any.kpkg`，点“试用并启用”。界面加载成功后自动确认，120 秒内没确认会自动退回。
3. 后续更新在控制台“面板设置 → 更新”里进行，**先升级基座，再更新面板**。

---

## 验证情况

2026-12-29，维护者在一台星云 MAX（SR1010）上做了真机测试：

- **通过**：安装和试用确认、在网页里更新到 0.8.1、双宽带状态显示、首页只显示未恢复的异常、单台设备下载限速和定时断网。
- **未在真机上测**：上传限速、每日配额、试用超时退回、双宽带自动故障切换。

其余功能用模拟数据或单元测试试过，没有逐项做真机测试。

---

## 救援

界面打不开时，把地址路径换成 `/ui/rescue` 进基座自带的救援页，可以退回旧界面或重装。处理完访问 `/ui/default`。详见 [knet 安装说明](https://github.com/kongjue/knet/blob/main/docs/INSTALL.md#9-出问题怎么办)。

---

## 常见问题

**能不装基座直接用，或装在官方 ZTEPlus 上吗？**　不能。本面板与 [KNet 基座](https://github.com/kongjue/knet) 紧密配套，依赖 KNet 基座的能力接口和试用机制，只在 KNet 基座上运行与测试过。

**为什么有的页面不见了？**　控制台按基座报告的能力显示页面。硬件或固件做不到的功能会隐藏，没打开的会提示怎么打开。

**手机能用吗？**　能，有专门的手机版布局。

---

## 从源码构建

需要 Node.js 和 pnpm。独立打包时，先在基座的 `src/zteplus` 下运行 `go build ./cmd/rpkg`，把环境变量 `RPKG_BIN` 设为生成的工具的绝对路径。开发密钥放在 `.keys/`，包输出到 `release/`。

```powershell
pnpm install --frozen-lockfile
pnpm run build
pnpm run pack
```

源码目录：`src/features/` 是各功能页面，`src/engine/` 对接基座，`mock/` 和 `demo/` 是演示数据，`package/` 和 `scripts/` 用于打包。

---

## 来源与改动

界面基于 [HomeLab OS](https://github.com/imetn/homelab-os)（提交 `a8f4757`）。KNet 把后端换成了 KNet 基座，新写了 DNS 与过滤、网络诊断、防火墙、插件管理、软件更新等页面，重写了代理面板（对接 ZTEClash）、设备管控和双宽带，加了 SR1010 机身图和 `.kpkg` 试用。HomeLab OS 原有的界面框架、拓扑、户型图、时光机等不算在内。清单见 [功能说明](docs/FEATURES.md#和上游相比knet-新增或改了什么)，改动说明见 [NOTICE](NOTICE.md) 第 2 节。

## 致谢

- [HomeLab OS](https://github.com/imetn/homelab-os)，Ethan Zhao 及贡献者，MITNC-1.0。控制台的界面、交互和大部分页面框架来自它。
- ZTEPlus 2.3.7，MiohalationM 及贡献者，GPL-3.0。控制台对接的 KNet 基座是它的修改版，见 [knet 的致谢](https://github.com/kongjue/knet#致谢)。
- [Kubai Icons](https://github.com/kubai087/kubai-icons)，MIT，界面图标。
- [Liquid Glass UI](https://github.com/bilalgursen/liquid-glass)，Bilal Abdullah Gürşen，MIT，玻璃效果组件。
- [React](https://github.com/facebook/react)、[Vite](https://github.com/vitejs/vite) 和 [Tailwind CSS](https://github.com/tailwindlabs/tailwindcss)，MIT。
- [Natural Earth](https://www.naturalearthdata.com/)，公有领域，代理页的世界地图轮廓。

界面布局风格受 UniFi OS 启发，本项目与 Ubiquiti 没有任何关系。依赖和素材的完整清单见 [NOTICE](NOTICE.md)。

## 许可

本项目按 [MITNC-1.0](LICENSE) 发布，这是从 HomeLab OS 继承的许可。

- 它属于“源码可见”许可，不是 OSI 认可的通用开源许可。
- 条款大体和 MIT 相同，可以使用、修改和分发。
- 第 2 节把 Anthropic, PBC 及其关联方（包括它们的自动化系统）排除在外，不向它们授予任何权利。
- 再分发或修改时，必须完整保留许可全文，包括第 2 节。

以上是概括，不是法律意见，以 [LICENSE](LICENSE) 原文为准。第三方来源和许可见 [NOTICE](NOTICE.md)。

## 免责

只在自己的设备上使用。安装前备份，管理入口只对可信网络开放。配置错误可能造成断网或设置丢失，风险由使用者承担。本项目是非官方项目，与中兴、Ubiquiti 及各上游作者都没有关联，也没有得到他们的授权或认可。
