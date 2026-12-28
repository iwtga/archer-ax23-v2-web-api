# Archer AX23 v2 — stock firmware security posture

Factual, defensive notes on the stock firmware's security posture, for owners who
want to harden their device and for researchers. **No exploit code or
proof-of-concept is included or intended.** Everything here is either public
(a published CVE) or a plain observation of software versions and default
services in the vendor firmware image.

Observed on stock **1.1.2** (built 2025-07-21 / 2025-08-14) and re-checked on
the current **1.2.1 Build 20261026 rel.44263** (built 2025-10-26), both
extracted from the public firmware images.

## 1. Software bill of materials (selected network-facing components)

| Component | Version (stock 1.1.2) | Version (stock 1.2.1) | Notes |
|---|---|---|---|
| Linux kernel | **4.4.60** | **4.4.60** (unchanged) | 4.4 series long end-of-life (2022); many public kernel CVEs since |
| BusyBox | **1.19.4** | **1.19.4** (unchanged) | released **2012** |
| OpenSSL | **1.1.1t** | **1.1.1t** (unchanged) | the 1.1.1 branch reached EOL 2023-09-11; misses 1.1.1u/v/w fixes |
| Dropbear SSH | **2019.78** | **2019.78** (unchanged) | 2019; predates later fixes |
| dnsmasq | **2.83** | **2.83** (unchanged) | 2021; post-DNSpooq but predates 2.85–2.90 fixes |
| libcurl | **7.79.1** | **7.79.1** (unchanged) | 2021 |
| miniupnpd | **2.2.2** | **2.2.2** (unchanged) | 2021 |

The headline: **the 1.2.1 update that fixes CVE-2026-126538 (§2) refreshed none
of these third-party components** — a late-2025 build still ships a 2012 BusyBox,
an EOL 4.4 kernel, and the EOL OpenSSL 1.1.1 branch. The maintained-upstream
posture is far behind calendar time. This is one concrete, non-exploit argument
for the community
[OpenWrt port](https://github.com/Sply-Dev/openwrt-archer-ax23-v2), which ships
current kernel/OpenSSL/BusyBox.

## 2. Published CVE affecting this version

**[CVE-2026-126538](https://www.cve.org/CVERecord?id=CVE-2026-126538)** — HIGH
(8.5), authenticated OS command injection (CWE-78) in the Tether time
synchronization handler of Archer AX21 / **AX23**. An adjacent authenticated
attacker can concatenate unvalidated parameters into a shell command.

- **Fixed in:** AX23 **v2 → 1.2.1 Build 20261026 rel.44263** (AX21 → 1.2.2).
- **Stock 1.1.2 is before that fix, i.e. affected.** The single most important
  hardening step is to **update to ≥ 1.2.1** via the TP-Link web UI / Tether.

## 3. Default-on services and attack surface

| Service | Port / proto | Default | Note |
|---|---|---|---|
| `uhttpd` (web UI) | TCP 80 / 443 (LAN) | on | Remote (WAN) management is **off** by default (`basic_security.remote_access_brlan = off`) — good |
| **`tddp`** (TP-Link Device Debug Protocol) | **UDP 1040** | **on** | Started from `/etc/rc.local`; exposes factory/debug command handlers |
| `tdpServer` (TP-Link Discovery / OneMesh) | UDP | on | OneMesh discovery; payloads encrypted (`ONEMESH_TDP_TMP_PAYLOAD_ENCRYPT_ENABLE=y`) |
| `dnsmasq` | 53 (LAN) | on | DNS/DHCP |

### About `tddp`

`tddp` (UDP 1040) is TP-Link's long-standing device-debug protocol and has a
history of security issues across the vendor's range. On this firmware it runs
**by default** and its handlers include factory/debug operations
(`tddp_cmd_setMac`, `tddp_cmd_configSet`, `tddp_cmd_setPin`,
`tddp_hook_enable_testmode`, `tddp_hook_erase_radio`, and a TFTP fetch path).
Its reachability and gating were not exercised against a live device here; it is
flagged as attack surface worth minimising.

**Hardening:** the firmware has an (undocumented, not UI-exposed) switch that
suppresses `tddp` at boot — `rc.local` only launches it when
`uci get profile.@global[0].user_disable_tddp` is **not** `yes`:

```
# /etc/rc.local logic (paraphrased)
if user_disable_tddp == "yes" (and not factory mode): do NOT start tddp
else: start tddp
```

Because UDP 1040 is LAN-facing, the practical mitigations for most owners are:
keep WAN/remote management off (default), keep the LAN trusted, and **update the
firmware** (§2). On OpenWrt, `tddp` is simply not present.

## 4. Responsible-disclosure note

This document reports only public CVE information and plainly observable version
/ default-service facts. Any genuinely novel vulnerability discovered in this
firmware should go to the vendor through coordinated disclosure
(TP-Link PSIRT / `https://www.tp-link.com/us/about-us/security-advisory/`) and
is deliberately **not** published here.
