<div align="center">
  <a href="https://quietbox-dpi.github.io/">
    <img src="https://quietbox-dpi.github.io/icon-192.png" alt="quietbox" width="96" height="96" />
  </a>

  <h1>quietbox</h1>

  <p>
    <strong>Open-source tool for bypassing DPI-based site blocking without a VPN.</strong><br />
    Written in Rust with native apps for Linux, Windows, Android, and iOS.
  </p>

  <p>
    <a href="https://quietbox-dpi.github.io/">Website</a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/quietbox-dpi/quietbox-core">Core</a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/quietbox-dpi/quietbox-desktop">Desktop</a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/quietbox-dpi/quietbox-android">Android</a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/quietbox-dpi/quietbox-ios">iOS</a>
  </p>
</div>

---

quietbox runs locally on your device. Setup benchmarks encrypted DNS servers (DoH/DoT), detects which sites are blocked on your connection, and finds a working packet/stream desync strategy automatically. Your traffic stays direct with no remote proxy servers and no extra latency.

## Repositories

| Repository | Stack | Description |
| :--- | :--- | :--- |
| [**quietbox-core**](https://github.com/quietbox-dpi/quietbox-core) | Rust | Stateless DPI engine (`core-engine`), encrypted DNS resolver and poison detector (`dns-resolver`), and strategy scanner (`blockcheck`). |
| [**quietbox-common**](https://github.com/quietbox-dpi/quietbox-common) | Rust | Shared TOML configuration format and default probe site categories used across apps. |
| [**quietbox-desktop**](https://github.com/quietbox-dpi/quietbox-desktop) | Rust, Slint | Desktop app and background service (`quietboxd`) for Linux (nftables/iptables + NFQUEUE) and Windows (WinDivert + Windows Service). |
| [**quietbox-android**](https://github.com/quietbox-dpi/quietbox-android) | Kotlin, Compose, Rust | Native Android app running a rootless local `VpnService` with userspace TUN (`smoltcp`), encrypted DNS, and split tunneling. |
| [**quietbox-ios**](https://github.com/quietbox-dpi/quietbox-ios) | SwiftUI, Rust | Native iOS app built over `quietbox-core`, supporting both local proxy (free Apple ID) and system tunnel builds. |
| [**quietbox-dpi.github.io**](https://github.com/quietbox-dpi/quietbox-dpi.github.io) | Astro | Project website. |

## How it works

1. **DNS benchmark** — Tests DoH, DoT, and plain DNS resolvers to detect poisoned responses and pick the fastest clean server.
2. **Blockcheck** — Probes blocked domains on your network and tests TCP/UDP desync strategies to find one that opens them.
3. **Local enforcement** — Applies the selected strategy and DNS settings locally through a background service or local VPN/tunnel — no third-party servers, no accounts, and no telemetry.

## Architecture

All platform apps share the same Rust engine (`quietbox-core`) and configuration schema (`quietbox-common`):

```mermaid
flowchart LR
    core["quietbox-core<br/>(engine, dns, blockcheck)"]
    common["quietbox-common<br/>(config, probes)"]

    core --> desktop["quietbox-desktop<br/>Linux & Windows"]
    common --> desktop

    core --> android["quietbox-android<br/>VpnService + smoltcp"]
    common --> android

    core --> ios["quietbox-ios<br/>Local Proxy / Tunnel"]
    common --> ios
```

- **Linux**: `quietboxd` intercepts outgoing packets via NFQUEUE with nftables/iptables rules and manages system init services (systemd, OpenRC, runit, s6, dinit).
- **Windows**: `quietboxd` runs as a Windows Service using WinDivert for packet desync and transparent UDP/53 DNS relay.
- **Android**: Runs a local `VpnService` backed by `smoltcp` and `core-engine::stream` via UniFFI, without root access.
- **iOS**: Runs a local SOCKS5/HTTP CONNECT proxy or Network Extension tunnel backed by `quietbox-core`.
