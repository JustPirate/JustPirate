# Vijaygovind Biju

**B.Tech Student at KTU · Systems & Linux Networking Engineer**  
Building low-level networking tools, privilege-separated daemons, and local-first systems software in **C++20** and **Rust**.

[Email](mailto:vijaygovindbiju@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vijaygovind-biju-273b17347) · [Portfolio](https://vijaygovindbiju.github.io/portfolio/) · [GitHub (@JustPirate)](https://github.com/JustPirate) · [GitHub (@vijaygovindBiju)](https://github.com/vijaygovindBiju)

---

### Focus

- **Linux Networking & Kernel Interfaces:** `SO_MARK` socket steering, Policy-Based Routing (`ip rule` / `rtnetlink`), `nftables` anti-leak rules, and `MPTCP`.
- **Privilege Separation & IPC:** Unprivileged daemons paired with `SO_PEERCRED`-verified `AF_UNIX` helpers, Polkit fallbacks, and PTY/D-Bus control planes.
- **Fault-Tolerant State:** Write-Ahead Logging (WAL), atomic transaction journals, and reversible rollbacks for system-level mutations.
- **Edge & Cross-Platform Systems:** USB-C ADB compute offloading, BLE mesh routing, and cross-platform network HALs.

---

### Selected Systems Work

#### 1. [JumpUp](https://github.com/JustPirate/Jumpup) — Multi-WAN BitTorrent Client for Linux (`C++20`)
- **Problem:** Standard BitTorrent clients bind to a single default route, leaving secondary Ethernet, Wi-Fi, USB-tether, or 4G/5G links idle.
- **Mechanism:** Assigns each outgoing peer socket a `SO_MARK` via an in-process steering shim (`libjumpup_steer.so`) and routes flows through per-WAN Policy-Based Routing tables (`rtnetlink` / `libmnl`), guarded by `nftables` anti-leak rules and an unprivileged/privileged split (`jumpup` ↔ `jumpup-nethelper` over `SO_PEERCRED`-verified `AF_UNIX` IPC).
- **Verified Results:** Controlled dual-WAN download of `debian-13.8.0-amd64-netinst.iso` (`794.8 MB`, SHA-256 verified) completed in **183.23 s** (42.48 Mbps avg) vs. **206.27 s** on Wi-Fi alone and **201.64 s** on USB tether alone (~9.1% faster than the best single link); backed by 11 CTest suites and isolated `netns` E2E tests.

#### 2. [Nexus Net (`nexius`)](https://github.com/JustPirate/nexius) — Network Optimizer & Traffic Isolation Engine (`Rust`, `Tauri v2`)
- **Problem:** Background downloads and OS traffic on shared links cause latency spikes and bufferbloat during real-time sessions.
- **Mechanism:** Measures per-adapter RTT, jitter, and packet loss via async probes, isolates application traffic using Linux Netlink routing tables (`nftables`) and Windows WFP ALE redirection without dropping active connections, and enforces a fail-safe watchdog.

#### 3. [AgentControll](https://github.com/JustPirate/AgentControll) — Local-First Control Plane for Coding Agents (`Rust`, `Ratatui`)
- **Problem:** Running multiple CLI coding agents across accounts lacks unified lifecycle control, quota visibility, and auditability.
- **Mechanism:** Supervises agent processes with raw PTY stream emulation, isolated multi-account profiles, automated quota failover, and an append-only SQLite audit log.

#### 4. [PocketBridge](https://github.com/JustPirate/PocketBridge) — USB-C Android Compute Offloader (`Rust`, `C++`, `Kotlin`)
- **Problem:** Idle mobile NPUs/GPUs sit unused while host laptops run local inference or compute workloads.
- **Mechanism:** Bridges Linux hosts to Android devices over high-speed USB-C ADB localhost sockets to offload GGUF/compute tasks with zero cloud dependency.

#### 5. [Woderrise](https://github.com/JustPirate/Woderrise) — Transactional Linux Configuration Store (`Rust`, `Iced`)
- **Mechanism:** Streams targeted assets from Git Trees via Fastly CDN (avoiding full clones) and applies desktop configs through a 4-phase atomic swap engine with Write-Ahead Logging (WAL), pre-flight backups, and 1-click LIFO rollbacks.

#### 6. [Safent](https://github.com/JustPirate/Safent) — Offline-First Emergency BLE Mesh (`Flutter`, `Dart`)
- **Mechanism:** Detects risk offline and propagates encrypted SOS alerts peer-to-peer across nearby devices over Bluetooth Low Energy (BLE) mesh until a node regains cellular/Wi-Fi connectivity.

---

### Technical Stack

| Layer | Technologies |
| :--- | :--- |
| **Languages** | `C++20` · `Rust` · `C` · `Python` · `Dart` · `TypeScript` · `SQL` |
| **Linux & Networking** | `rtnetlink` · `ip rule` (PBR) · `nftables` · `libmnl` · `SO_MARK` · `MPTCP` · `D-Bus` · `PTY` · `systemd` |
| **Storage & Concurrency** | `Tokio` · `libtorrent` · `SQLite` · Write-Ahead Logging (WAL) · `AF_UNIX` IPC |
| **UI & Tooling** | `CMake` · `Ninja` · `GoogleTest` · `Ratatui` · `Iced` · `Tauri` · `Flutter` |

---

### Engineering Principles

1. **Understand the kernel boundary first** — Inspect `ss`, `ip rule`, `nftables`, and `/proc` directly before layering abstractions.
2. **Design for failure and least privilege** — Keep daemons unprivileged, verify IPC peers (`SO_PEERCRED`), and back state changes with rollback journals.
3. **Never fabricate metrics** — Separate simulated `netns` gates from real-hardware runs and mark unverified environments explicitly as `NOT TESTED`.

---

*Note: `@JustPirate` and `@vijaygovindBiju` are both my accounts — all repositories above are authored and maintained by me.*
