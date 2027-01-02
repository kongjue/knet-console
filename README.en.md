> [!IMPORTANT]
> **Repository Merged & Archived**: Starting with **KNet v0.9.0**, KNet Console has been merged (with full Git history preserved) into **[kongjue/knet](https://github.com/kongjue/knet)** under [`src/console/`](https://github.com/kongjue/knet/tree/main/src/console) (standard MIT license) and is embedded directly into the unified single-binary system image.
>
> Please submit all new Issues, PRs, and follow releases at **[kongjue/knet](https://github.com/kongjue/knet)**. This repository is archived read-only for historical releases.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/mark-dark.svg">
  <img src="docs/assets/mark.svg" width="80" alt="KNet Console">
</picture>

<h1>KNet Console</h1>

<h3>A router dashboard for phones and computers</h3>

<p>
  <img src="https://img.shields.io/badge/version-0.8.2-2563eb?style=flat-square" alt="Version 0.8.2">
  <a href="https://github.com/kongjue/knet/blob/main/README.en.md"><img src="https://img.shields.io/badge/requires_base-kongjue%2Fknet-059669?style=flat-square" alt="Requires base kongjue/knet"></a>
  <img src="https://img.shields.io/badge/UI-desktop_%26_mobile_%C2%B7_light_%26_dark-475569?style=flat-square" alt="Desktop and mobile, light and dark">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MITNC--1.0-0f172a?style=flat-square" alt="MITNC-1.0"></a>
</p>

<p>
  <strong><a href="https://knet-console-demo.kongjue.chatgpt.site">Live Demo</a></strong><br>
  All data is simulated. The demo never connects to or modifies real devices. Check the demo site for the version it runs.
</p>

<p>
  <a href="README.md">简体中文</a> · <strong>English</strong>
</p>

<p>
  <a href="https://github.com/kongjue/knet/blob/main/README.en.md">Companion Base (KNet)</a> ·
  <a href="docs/FEATURES.en.md">Features</a> ·
  <a href="https://github.com/kongjue/knet/blob/main/docs/COMPATIBILITY.en.md">Supported models</a> ·
  <a href="https://github.com/kongjue/knet/blob/main/docs/INSTALL.en.md">Installation</a> ·
  <a href="https://github.com/kongjue/knet/blob/main/docs/INSTALL-WITH-AI.en.md">Install with AI</a> ·
  <a href="https://github.com/kongjue/knet/blob/main/docs/ADAPT-WITH-AI.en.md">AI adaptation guide</a> ·
  <a href="CONTRIBUTING.md">Contribute</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/overview-dark.png">
  <img src="docs/assets/overview-light.png" width="880" alt="KNet Console network overview, port status, live throughput and DNS filtering">
</picture>
<br>
<sub>Network overview, port status, live throughput and DNS filtering at a glance (auto light/dark theme, demo data)</sub>

</div>

<br>

**See your home network in a browser without reflashing your router.**

Follow a connection from a WAN port to an individual device on the network map. If things slow down, open the device to see its traffic and set a limit. After an outage, look back at what happened to each connection.

We’re starting with ZTE routers and have tested the Nebula MAX (ZXSLC SR1010). Help us support more models by checking port layouts, adding device icons or testing the interface on different screens—see the [AI adaptation guide](https://github.com/kongjue/knet/blob/main/docs/ADAPT-WITH-AI.en.md).

> [!IMPORTANT]
> **Requires the KNet base:** This repository is the everyday **web dashboard** and **must run on top of its companion [KNet base (kongjue/knet)](https://github.com/kongjue/knet/blob/main/README.en.md)**. It cannot be installed standalone or on stock firmware. The base provides the capabilities API and 120-second interface trial rollback—always install and update them as a matching pair (**base first, then console**).
>
> **Released: [v0.8.2](https://github.com/kongjue/knet-console/releases/latest).** Hardware testing is currently limited to [one model and firmware version](https://github.com/kongjue/knet/blob/main/docs/COMPATIBILITY.en.md).

---

## What it does

### 🧰 3-Step No-Reflash Toolbox (KNet-Tool) & AI-Guided Setup

- **Stock firmware & hardware offload kept intact:** Does not touch stock system partitions and preserves stock Wi-Fi and hardware forwarding. All changes stay on reversible extension partitions and config tables, so you can uninstall or restore stock at any time.
- **Mandatory cold backup & security hardening:** Enforces a verified cold backup of stock configuration before writing; sets up persistent public-key SSH in one click while disabling plaintext Telnet and silent updates.
- **AI-guided local wizard:** AI assistants can launch the local installer via the zero-argument `knet_open_installer` tool, keeping passwords and write confirmations strictly in the local window.

### 🛡️ Hard to Break: Interface Trial, Auto Snapshots & Built-in Rescue

- **120-second interface trial:** Base and dashboard are separated. A new interface starts in trial mode, is kept once loaded, and rolls back automatically if unconfirmed within 120 seconds—changing the UI cannot lock you out.
- **Automatic pre-change snapshots:** Settings are backed up before every base upgrade, plugin install, or dashboard switch; if backup fails, KNet asks before proceeding.
- **Built-in `/ui/rescue` page:** Even when the main dashboard fails to open, you can log in to the standalone rescue page to check rollback reasons, reinstall or roll back the UI, restore settings, disable all plugins, or revert to the previous base.

### 🌐 Full-Visibility Dashboard (Desktop & Mobile, Light & Dark)

- **See your entire network clearly:** Dedicated desktop and mobile layouts with automatic light/dark themes, including unbranded chassis port mapping, live Dual WAN → main router → sub-routers → client topology, home floor-plan Wi-Fi coverage map, Time Machine history, and an overview showing only unresolved alerts.
- **Honest about capabilities:** Features the hardware or firmware cannot do are hidden automatically, and unavailable ones explain why.
- **Pure LAN, zero telemetry:** Served entirely from the router with no cloud dependency or telemetry, so you can open and manage it even when the internet is down.

### 🎛️ Per-Device Controls & Built-in Dual-WAN Engine

- **Fine-grained device policies:** Per-device upload/download speed limits, scheduled cut-offs, daily data quotas, and one-click 30-minute pass—plus device renaming, notes, live rates, and visit history.
- **Built-in Dual-WAN engine:** Routes traffic by device, port, or weight, configures IPv4 and IPv6 separately, and fails over automatically when the primary line drops.

### 🔒 Encrypted DNS, 16-Slot Ad Blocking & Full Home-Network Toolkit

- **Encrypted DNS & 16-slot ad blocking:** Concurrent DoT/DoH upstream latency testing for best-server selection; 16-slot rule-based ad blocking with IPv6 leak prevention and flash-budget protection, per-device temporary bypass, and custom Hosts.
- **Full-path diagnostics & home network tools:** One-click end-to-end network diagnosis (broadband, DNS, and proxy with clear conclusions) and per-line speed tests, plus firewall & port forwarding, DHCP static leases, Wake-on-LAN (WOL), LAN SideStore auto-refresh, and clock sync.

### 🧩 Hot-Load `.kpkg` Plugins, 3-Part Online Updates & Native AI (MCP)

- **Reboot-free `.kpkg` plugins & optional proxy:** Install or disable plugins without rebooting; add the optional [KNet Proxy](https://github.com/kongjue/knet-proxy/blob/main/README.en.md) plugin to manage routing rules, nodes, and exits in the console.
- **3-part independent online updates & USB archiving:** Update base, console, and proxy separately with Ed25519 signature verification, anti-downgrade protection, and CN mirror fallback; attach USB storage for config backups and log archiving.
- **Native LAN AI (MCP):** Built-in LAN MCP interface for read-only diagnostics and tiered network tuning.

See [Features](docs/FEATURES.en.md) for usage and limits.

---

## Screenshots

### Mobile view

<table>
  <tr>
    <td align="center" width="25%">
      <a href="docs/assets/mobile-overview.png"><img src="docs/assets/mobile-overview.png" alt="Mobile network overview"></a><br>
      <sub>Network overview</sub>
    </td>
    <td align="center" width="25%">
      <a href="docs/assets/mobile-policy.png"><img src="docs/assets/mobile-policy.png" alt="Mobile device speed limits and schedules"></a><br>
      <sub>Device policy</sub>
    </td>
    <td align="center" width="25%">
      <a href="docs/assets/mobile-dns.png"><img src="docs/assets/mobile-dns.png" alt="Mobile encrypted DNS and ad blocking"></a><br>
      <sub>DNS & ad blocking</sub>
    </td>
    <td align="center" width="25%">
      <a href="docs/assets/mobile-topology.png"><img src="docs/assets/mobile-topology.png" alt="Mobile live network topology"></a><br>
      <sub>Topology</sub>
    </td>
  </tr>
</table>

### Desktop highlights

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/topology.png"><img src="docs/assets/topology.png" alt="Live topology with dual WAN, sub-routers and devices"></a><br>
      <sub>Dual WAN, main router, sub-routers &amp; live client topology</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/device-policy.png"><img src="docs/assets/device-policy.png" alt="Per-device speed limit, scheduled cut-off and daily quota"></a><br>
      <sub>Per-device speed limit, schedule &amp; daily data quota</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/dns.png"><img src="docs/assets/dns.png" alt="Encrypted DNS and 16-slot ad blocking overview"></a><br>
      <sub>Encrypted DNS, 16-slot ad blocking &amp; per-device bypass</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/diagnostics.png"><img src="docs/assets/diagnostics.png" alt="One-click network diagnosis results and check details"></a><br>
      <sub>One-click full-path diagnosis &amp; per-line speed test</sub>
    </td>
  </tr>
</table>

<details>
<summary><b>More desktop screenshots (Chassis Ports / Software Updates / Plugins / Time Machine)</b></summary>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/ports.png"><img src="docs/assets/ports.png" alt="Unbranded chassis port mapping"></a><br>
      <sub>Unbranded chassis port mapping</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/update.png"><img src="docs/assets/update.png" alt="Independent 3-part online updates"></a><br>
      <sub>Independent 3-part online updates</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/assets/plugins.png"><img src="docs/assets/plugins.png" alt="Hot-load .kpkg plugin management"></a><br>
      <sub>Hot-load .kpkg plugin management</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/assets/timeline.png"><img src="docs/assets/timeline.png" alt="Time Machine event history"></a><br>
      <sub>Time Machine event history</sub>
    </td>
  </tr>
</table>

</details>

<p align="center"><sub>Devices and figures in the screenshots are demo data; click any image to zoom</sub></p>

---

## How it pairs with the KNet base and proxy

The **KNet base** provides the router services and rescue safety net; **KNet Console** provides the everyday desktop and mobile dashboard. They work as a tightly paired set:

```text
Router stock firmware (kept intact)
  └── KNet base (core service, device controls, dual WAN, DNS, API & rescue page)
        ├── KNet Console (this repo: everyday web dashboard, requires KNet base)
        └── KNet Proxy   (optional proxy plugin: managed inside KNet Console)
```

| Part | Repository | Role & requirement | Depends on & version | License |
| --- | --- | --- | --- | --- |
| **Base** | [kongjue/knet](https://github.com/kongjue/knet/blob/main/README.en.md) | **Required**: core service & rescue page; installed via knet's `companion/` toolbox | Nebula MAX; version **0.8.2** | GPL-3.0 |
| **Console** | [kongjue/knet-console](https://github.com/kongjue/knet-console/blob/main/README.en.md) (**this repository**) | **Required for daily UI**: without it you only have the rescue page; cannot run standalone | Pairs with **KNet base 0.8.x**; version **0.8.2** | MITNC-1.0 (source-available) |
| **Proxy plugin** | [kongjue/knet-proxy](https://github.com/kongjue/knet-proxy/blob/main/README.en.md) | **Optional**: rule-based proxy add-on | Pairs with **KNet base 0.8.x** (ARM64); version **1.0.5** (package ID `zteclash`) | GPL-3.0-only |

Install and update in the order **base → console → proxy plugin**. Match product versions as a batch: base `0.8.2`, console `0.8.2`, proxy plugin `1.0.5`. (Internal plugin compatibility versions inside package manifests are satisfied automatically by the base.)

---

## Contributing: Which repository?

Choose the right repository before opening an Issue or Pull Request:

| What you are changing / reporting | Repository |
| --- | --- |
| UI styling, layouts, mobile responsiveness, chassis/port diagrams, translations, demo/mock data | [kongjue/knet-console](https://github.com/kongjue/knet-console) (**this repository**) |
| Router backend service, capabilities API, dual-WAN engine, speed-limit/cut-off enforcement, DNS & ad blocking, plugin host, signed online updates, built-in rescue page (`/ui/rescue`), installer toolbox (`KNet-Tool`), new model adaptation | [kongjue/knet](https://github.com/kongjue/knet) |
| Traffic-splitting proxy core and automatic rule updates | [kongjue/knet-proxy](https://github.com/kongjue/knet-proxy) |

- **Cross-repository changes:** Update `docs/console-contract/` and the backend implementation in [kongjue/knet](https://github.com/kongjue/knet) first, then open the matching frontend PR in [kongjue/knet-console](https://github.com/kongjue/knet-console) and cross-link both PRs.
- **Not sure where to file?** Open an Issue in [kongjue/knet](https://github.com/kongjue/knet/issues) first and maintainers will triage it. See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.

---

## Compatibility

| Model | Status |
| --- | --- |
| Nebula MAX (ZXSLC SR1010), firmware `V1.0.0.2B7.8000` | Development and test model, with its own chassis view |
| Other models | Untested; generic chassis |

The console follows the base: models the base does not support are not supported here either. See [knet compatibility](https://github.com/kongjue/knet/blob/main/docs/COMPATIBILITY.en.md).

---

## Install

1. Install the companion **[KNet base](https://github.com/kongjue/knet/blob/main/README.en.md)** first following [knet installation](https://github.com/kongjue/knet/blob/main/docs/INSTALL.en.md) (or [Install with AI](https://github.com/kongjue/knet/blob/main/docs/INSTALL-WITH-AI.en.md)).
2. On the base's recovery page, upload `knet-console-0.8.2-any.kpkg` and click "Try and activate". The interface confirms itself once loaded and falls back if not confirmed within 120 seconds.
3. Future updates live under "Panel settings → Updates": **update the base first, then the console**.

---

## What has been tested

On 2026-12-29 the maintainer tested these on one Nebula MAX (ZXSLC SR1010):

- **Passed**: install and trial confirmation, updating to 0.8.1 from the web page, dual WAN status, showing only unresolved alerts on the home page, and download limits and scheduled cut-off for one device.
- **Not tested on hardware**: upload limits, daily quotas, trial timeout rollback and automatic WAN failover.

Other features were tried with demo data or unit tests, and were not tested one by one on hardware.

---

## Recovery

If the interface does not open, change the path to `/ui/rescue` for the base's built-in recovery page, where you can restore the old interface or reinstall. Open `/ui/default` when done. See [knet installation](https://github.com/kongjue/knet/blob/main/docs/INSTALL.en.md#9-when-something-goes-wrong).

---

## FAQ

**Can it run standalone or on stock ZTEPlus?**　Not supported. It pairs tightly with the [KNet base](https://github.com/kongjue/knet/blob/main/README.en.md), requires its capability API and trial mechanism, and has only been tested on the KNet base.

**Why are some pages missing?**　The console shows pages according to the capabilities the base reports. Features the hardware or firmware cannot do are hidden; features that are off show how to turn them on.

**Does it work on a phone?**　Yes. It has its own phone layout.

---

## Build from source

Requires Node.js and pnpm. For a standalone build, run `go build ./cmd/rpkg` in the base's `src/zteplus` and set `RPKG_BIN` to the absolute path of the tool. Development keys live in `.keys/` and packages go to `release/`.

```powershell
pnpm install --frozen-lockfile
pnpm run build
pnpm run pack
```

Layout: `src/features/` holds the pages, `src/engine/` talks to the base, `mock/` and `demo/` hold demo data, and `package/` and `scripts/` do the packaging.

---

## Origins and changes

The interface is based on [HomeLab OS](https://github.com/imetn/homelab-os) (commit `a8f4757`). KNet replaced the backend with the KNet base, wrote new pages for DNS & filtering, diagnosis, firewall, plugins and software updates, rewrote the proxy panel (for ZTEClash), device control and dual WAN, and added the SR1010 chassis and `.kpkg` trials. HomeLab OS's own interface framework, topology, floor plan and time machine are not counted. See the list in [Features](docs/FEATURES.en.md#what-knet-added-or-changed-compared-with-upstream) and section 2 of the [NOTICE](NOTICE.md).

## Acknowledgements

- [HomeLab OS](https://github.com/imetn/homelab-os) by Ethan Zhao and contributors, MITNC-1.0. The console's interface, interactions and most page frameworks come from it.
- ZTEPlus 2.3.7 by MiohalationM and contributors, GPL-3.0. The KNet base the console talks to is a modified version of it; see [knet's acknowledgements](https://github.com/kongjue/knet/blob/main/README.en.md#acknowledgements).
- [Kubai Icons](https://github.com/kubai087/kubai-icons), MIT, interface icons.
- [Liquid Glass UI](https://github.com/bilalgursen/liquid-glass) by Bilal Abdullah Gürşen, MIT, the glass effect component.
- [React](https://github.com/facebook/react), [Vite](https://github.com/vitejs/vite) and [Tailwind CSS](https://github.com/tailwindlabs/tailwindcss), MIT.
- [Natural Earth](https://www.naturalearthdata.com/), public domain, the world map outline on the proxy page.

The layout style is inspired by UniFi OS. This project has no connection with Ubiquiti. The full list of dependencies and assets is in the [NOTICE](NOTICE.md).

## License

This project is released under [MITNC-1.0](LICENSE), inherited from HomeLab OS.

- It is a source-available license, not a general open source license approved by the OSI.
- Its terms are largely those of MIT: you may use, modify and distribute.
- Section 2 excludes Anthropic, PBC and its affiliates, including their automated systems, and grants them no rights.
- Any redistribution or modification must keep the full license text, including section 2.

This is a summary, not legal advice. The [LICENSE](LICENSE) text governs. Third-party sources and licenses are in the [NOTICE](NOTICE.md).

## Disclaimer

Use only on your own equipment. Back up first and restrict management access to trusted networks. A wrong setting can cause outages or lost settings, and you take that risk. This unofficial project is not affiliated with ZTE, Ubiquiti or the upstream authors, and has no authorization or endorsement from them.
