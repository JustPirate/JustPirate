# Vijaygovind Biju

**B.Tech Student at KTU · Systems & Linux Networking Engineer**  
Building low-level networking tools, privilege-separated daemons, and local-first systems software in **C++20** and **Rust**.

[vijaygovindbiju@gmail.com](mailto:vijaygovindbiju@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/vijaygovind-biju-273b17347) &nbsp;·&nbsp; [Portfolio](https://vijaygovindbiju.github.io/portfolio/) &nbsp;·&nbsp; [GitHub (@JustPirate)](https://github.com/JustPirate) &nbsp;·&nbsp; [GitHub (@vijaygovindBiju)](https://github.com/vijaygovindBiju)

---

## Core Focus

| Area | Scope |
| :--- | :--- |
| **Linux Networking** | `SO_MARK` socket steering, Policy-Based Routing (`ip rule` / `rtnetlink`), `nftables` anti-leak rules, `MPTCP` |
| **Privilege Separation** | Unprivileged daemons, `SO_PEERCRED`-verified `AF_UNIX` helpers, Polkit fallbacks, PTY & D-Bus control planes |
| **Fault-Tolerant State** | Write-Ahead Logging (WAL), atomic transaction journals, reversible rollbacks, crash-safe persistence |
| **Edge & Cross-Platform** | USB-C ADB compute offloading, BLE mesh routing, Windows WFP redirection, cross-platform network HALs |

---

## Flagship Systems

### [JumpUp](https://github.com/JustPirate/Jumpup) &nbsp;·&nbsp; `C++20` `Linux` `rtnetlink` `nftables` `libtorrent`
Multi-WAN BitTorrent client for Linux that aggregates Ethernet, Wi-Fi, USB tethering, and 4G/5G without a VPN or VPS.

- **Problem:** Standard BitTorrent clients bind to a single default route, leaving secondary WAN links idle.
- **Architecture:** Marks outgoing peer sockets with `SO_MARK` via an in-process steering shim (`libjumpup_steer.so`) and routes them through per-WAN Policy-Based Routing tables (`libmnl`), enforced by `nftables` anti-leak rules and an unprivileged/privileged split (`jumpup` ↔ `jumpup-nethelper` over `SO_PEERCRED`-verified `AF_UNIX` IPC).
- **Verified Proof:** Controlled dual-WAN download of `debian-13.8.0-amd64-netinst.iso` (`794.8 MB`, SHA-256 verified) finished in **183.23 s** (`42.48 Mbps` avg) vs. **206.27 s** on Wi-Fi alone and **201.64 s** on USB tether alone (~9.1% faster than the best single link); backed by 11 CTest suites and isolated `netns` E2E tests.

### [Nexus Net (`nexius`)](https://github.com/JustPirate/nexius) &nbsp;·&nbsp; `Rust` `Tauri v2` `Netlink` `Windows WFP`
Real-time network optimizer and per-application traffic isolation engine.

- **Problem:** Background downloads and shared OS traffic introduce latency spikes and bufferbloat on active links.
- **Architecture:** Measures per-adapter RTT, jitter, and packet loss via async probes, steers application flows through Linux Netlink routing tables (`nftables`) and Windows WFP ALE redirection without dropping active connections, and enforces a fail-safe watchdog.

### [AgentControll](https://github.com/JustPirate/AgentControll) &nbsp;·&nbsp; `Rust` `Ratatui` `PTY` `SQLite`
Local-first supervisor and terminal control plane for autonomous coding agents.

- **Problem:** Running multiple CLI coding agents across accounts lacks unified lifecycle control, quota visibility, and auditability.
- **Architecture:** Supervises agent processes with raw PTY stream emulation, isolated multi-account profiles, automated quota failover, and an append-only SQLite audit log.

### [PocketBridge](https://github.com/JustPirate/PocketBridge) &nbsp;·&nbsp; `Rust` `C++` `Kotlin` `USB-C ADB`
High-speed USB-C compute and local LLM inference offloader for Android devices.

- **Problem:** Idle mobile NPUs and GPUs sit unused while host laptops run local inference or compute workloads.
- **Architecture:** Bridges Linux hosts to attached Android devices over USB-C ADB localhost sockets to offload GGUF and compute tasks with zero cloud dependency.

---

## Additional Projects

| Project | Stack | Summary |
| :--- | :--- | :--- |
| **[Woderrise](https://github.com/JustPirate/Woderrise)** | `Rust` `Iced` `WAL` | Declarative Linux desktop configuration store streaming targeted assets via Git Trees / Fastly CDN with 4-phase atomic swaps, pre-flight backups, and 1-click LIFO rollbacks. |
| **[Safent](https://github.com/JustPirate/Safent)** | `Flutter` `Dart` `BLE` | Offline-first emergency SOS companion that detects risk via device sensors and propagates encrypted distress packets peer-to-peer over Bluetooth Low Energy mesh. |

---

## Technical Stack

| Layer | Technologies |
| :--- | :--- |
| **Languages** | `C++20` · `Rust` · `C` · `Python` · `Dart` · `TypeScript` · `SQL` |
| **Kernel & Networking** | `rtnetlink` · `ip rule` (PBR) · `nftables` · `libmnl` · `SO_MARK` · `MPTCP` · `D-Bus` · `PTY` · `systemd` |
| **Runtime & Storage** | `Tokio` · `libtorrent` · `SQLite` · `Write-Ahead Logging (WAL)` · `AF_UNIX IPC` |
| **Build & UI** | `CMake` · `Ninja` · `GoogleTest` · `Ratatui` · `Iced` · `Tauri` · `Flutter` |

---

## Engineering Principles

1. **Inspect the kernel boundary first** — Verify `ss`, `ip rule`, `nftables`, and `/proc` behavior directly before layering abstractions.
2. **Design for least privilege and failure** — Keep daemons unprivileged, authenticate IPC peers (`SO_PEERCRED`), and back mutations with rollback journals.
3. **Report only measured evidence** — Separate isolated `netns` gates from real-hardware runs and mark unverified targets explicitly as `NOT TESTED`.

---

## Contribution Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JustPirate/JustPirate/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JustPirate/JustPirate/output/github-contribution-grid-snake.svg" />
    <img alt="Contribution Grid Snake Animation" src="https://raw.githubusercontent.com/JustPirate/JustPirate/output/github-contribution-grid-snake-dark.svg" width="100%" />
  </picture>
</div>

---

<div align="center">
  <sub>Authored and maintained across <b>@JustPirate</b> and <b>@vijaygovindBiju</b></sub>
</div>
