# TP-Link Archer AX23 v2 — stock web API reference

Unofficial documentation of the local web (LuCI-style) management API on the
**TP-Link Archer AX23 v2.0** stock firmware. It maps the `admin/<module>?form=<form>`
endpoints and the field names each one returns, so you can read and script your
own router without the Tether app.

Observed on **hardware v2.0, firmware 1.1.2 Build 20250814** (US region). Other
builds and regions should be close but are not guaranteed identical.

> This is community documentation, not affiliated with or endorsed by TP-Link.
> It lists **field names only** — no values, keys, or data from any real router.

## What the API looks like

The web UI talks to the router over an encrypted LuCI-style JSON API:

- Requests go to `http://<router>/cgi-bin/luci/;stok=<token>/<path>`.
- Each call names a module and form, e.g. `admin/network?form=status_ipv6`, plus an
  `operation` — usually `read` (a single object), `load`/`list` (a table), or
  `write`.
- Login and every request are wrapped in RSA + AES encryption with a per-session
  key and a sequence-numbered signature. The exact handshake (SHA-256 hash,
  PKCS#1-OAEP login signature, HMAC-SHA256 request signatures, AES-CBC body) is
  the "SG" scheme.

You do **not** need to reimplement any of that. The
[`tplinkrouterc6u`](https://github.com/AlexandrErohin/TP-Link-Archer-C6U) library
already speaks it; the AX23 v2 is handled by its `TplinkRouterSG` client:

```python
from tplinkrouterc6u import TplinkRouterProvider

# get_client_safe() fingerprints the router first and logs in once, so a wrong
# guess cannot trip the router's login lockout. On this model it picks TplinkRouterSG.
router = TplinkRouterProvider.get_client_safe('http://192.168.0.1', 'your-admin-password')
print(router.get_status().devices)
print(router.get_ipv6_status().wan_ipv6_conn_status)
router.logout()
```

Use this reference when you need a form that the library does not wrap yet, or to
understand what a given form returns.

## Endpoint reference

See **[ENDPOINTS.md](ENDPOINTS.md)** for the full table of observed read
endpoints and their fields. It covers status, network (IPv4/IPv6/PPPoE), wireless,
DHCP, NAT / port forwarding, access control, VPN, QoS, LED, UPnP, DMZ, firewall,
administration, time and more.

A few notes from mapping it:

- **IPv6 over PPPoE:** `wan_ipv6_dynamic` reports `conn_status: disconnected` even
  when IPv6 is up; the live status is on `wan_ipv6_pppoe` instead. (Fixed upstream
  in `tplinkrouterc6u`.)
- **Empty tables** come back as `{}` rather than `[]` on several `load` forms.
- **LED:** `ledgeneral?form=setting` is the on/off switch; `ledpm?form=setting` is
  the night schedule.
- Some forms answer `{"errorcode": "no such callback"}` when the feature is not
  present on this model/firmware (e.g. `smart_network?form=device_priority`).

## Firmware and config-backup notes

For anyone trying to go further than the web API:

- The vendor firmware image (`.bin`) is **fully AES-encrypted** behind an
  RSA-signed header (`pfw-type:Cloud`, 0x200 signature). There is no plaintext
  filesystem to carve directly. The decryption method is documented by the
  OpenWrt port project (see below).
- The **GPL source** TP-Link publishes (`GPL_AX23v2.tar.gz`) is the generic
  OpenWrt base. A quick scan of its file names turned up no obvious config-backup
  crypto, which lives in the proprietary userspace binaries rather than the GPL
  tree; this was not an exhaustive search.
- The encrypted **config backup** (`conf.bin`) does not open with the AES key
  published for older Archer models (e.g. the Archer C7 `0123456789abcdef`
  key/IV). Two backups from the same router differ from byte 0 with ~8.0 bits/byte
  entropy and no repeated 16-byte blocks. That rules out ECB with a shared key but
  not CBC with a per-backup random IV, so it says little about whether the key is
  fixed. A working decryptor would most likely need the backup routine extracted
  from the decrypted rootfs. **Unsolved here.**

## Related projects

- [`AlexandrErohin/TP-Link-Archer-C6U`](https://github.com/AlexandrErohin/TP-Link-Archer-C6U)
  — Python library that implements this API (and the Home Assistant integration behind it).
- [`Sply-Dev/openwrt-archer-ax23-v2`](https://github.com/Sply-Dev/openwrt-archer-ax23-v2)
  — OpenWrt port and hardware/firmware documentation for this device.
- [`DarkMatterMatt/tplink-api`](https://github.com/DarkMatterMatt/tplink-api)
  — another API wrapper covering the AX23 family.
- [`ropbear/tmpcli`](https://github.com/ropbear/tmpcli) — the separate Tether
  Management Protocol (port 20002), not the web API documented here.
- [`iwtga/tplink-aes-config`](https://github.com/iwtga/tplink-aes-config)
  — decode/encode the device's AES-256-CBC config-backup `.bin` files.

## Security posture

See [`SECURITY-POSTURE.md`](SECURITY-POSTURE.md) for defensive notes on the stock
firmware: the software bill of materials (EOL kernel/BusyBox/OpenSSL),
the published command-injection CVE that affects 1.1.2
([CVE-2026-126538](https://www.cve.org/CVERecord?id=CVE-2026-126538), fixed in
1.2.1), and default-on services like `tddp` (UDP 1040) with a hardening note.
Facts and public CVE only — no exploit code.

## Contributing

Captures from other regions or firmware builds are welcome — open an issue or PR
with endpoint/field differences. Please include **field names only**, never values
from a real router.

## License

[CC0 1.0](LICENSE) — public domain. Use it however you like.
