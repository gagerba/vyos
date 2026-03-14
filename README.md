# VyOS Blueprints

A collection of opinionated, production-tested configuration blueprints for [VyOS](https://vyos.io). The goal is to provide a structured reference for deploying and operating VyOS across a range of use cases — from initial system setup to carrier-grade features — with enough context to understand not just *what* is configured, but *why*.

These are not beginner tutorials. They assume familiarity with networking fundamentals and VyOS's `configure` / `commit` workflow. Caveats, known limitations, and non-obvious design decisions are documented inline.

---

## Scope

The blueprints currently cover:

- **Base configuration** — system identity, DNS, NTP, interface conventions
- **Hardening** — SSH lockdown, management plane protection, TCP/IP stack options
- **SNMP** — SNMPv3 with authentication and privacy; VPP interface monitoring
- **BGP** — eBGP/iBGP templates, route reflectors, community-based traffic engineering, RPKI/ROV, dampening
- **OSPF** — single and multi-area setups, loopback advertisement, passive interfaces, common pitfalls
- **MPLS** — LDP label distribution (MP-BGP + VRF)
- **VPP / DPDK** — kernel-bypass forwarding, CPU pinning, huge pages, NUMA tuning
- **Firewall** — zone-based stateful filtering, control-plane protection (CoPP), IPv6 baseline
- **NAT & policy routing** — SNAT, PBR for multi-uplink environments
- **WireGuard & VPN** — site-to-site and road-warrior configurations
- **Infrastructure as Code** — Terraform and Ansible patterns for VyOS provisioning

---

## Compatibility

Blueprints are written and tested against **VyOS Stream 2025.11** and **VyOS Stream 2026.02**. VPP-specific blueprints require a VyOS build with VPP support compiled in.

---

## Usage

Each blueprint is self-contained and can be applied directly via the VyOS CLI or loaded with `source`. Configuration snippets use standard VyOS `set` commands and can be adapted to your environment with minimal changes (IP addresses, interface names, AS numbers, etc.).

```bash
# Load a blueprint directly in configure mode
source /path/to/blueprint.conf
commit
save
```

Some blueprints ship with a short preamble explaining prerequisites and any ordering dependencies (e.g. MPLS requires a working IGP underlay before LDP is enabled).

---

## Contributing

Corrections, additions, and real-world variations are welcome. Please open an issue before submitting a large pull request so the scope can be agreed upfront. Configuration snippets should be anonymised (no production IPs, ASNs, or credentials) and include a brief comment explaining any non-obvious choices.

---

## License

MIT
