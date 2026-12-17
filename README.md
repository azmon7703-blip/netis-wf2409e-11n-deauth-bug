# Netis WF2409E (V3.3.43472): 802.11n/HT mode causes periodic AP-sourced deauth (reason 3) to all clients in WISP + AP mode

**Status:** Confirmed on hardware; workaround verified. No vendor fix available.
**Device:** Netis WF2409E (hardware v3, Realtek platform), firmware `netis(WF2409E)-V3.3.43472,2022.06.08 10:47.`
**Mode:** WISP client (STA to upstream AP) + local AP on the same single 2.4 GHz radio.

---

## Summary

When the Netis WF2409E operates in **WISP/repeater mode** and its local AP is configured for **802.11n / HT** (`wl_stand=9` or `11`), the router itself transmits a burst of **deauthentication frames with reason code 3 (DEAUTH_LEAVING)** to every associated client roughly every **60 seconds**. The deauths are sent at a fixed phase tied to router boot time, not to client association time.

The router is **not rebooting or crashing**: beacons and the TSF timer remain continuous, the WAN/WISP link stays up, and router uptime keeps incrementing across the deauth events.

The problem is triggered specifically by the **11n/HT path**. Disabling 11n on the local AP by selecting **802.11b+g** (`wl_stand=2`) completely stops the periodic deauths and the link remains stable. All advanced 11n settings (WMM, short GI, protection, IAPP, WPS, etc.) had no effect; only disabling 11n resolved it.

**Workaround:** set the local AP wireless standard to **802.11b+g** (`wl_stand=2`). The AP is then limited to 802.11g rates (54 Mbps max), but the link is stable and the upstream WISP connection is unaffected.

---

## Environment

| Item | Value |
|---|---|
| Router | Netis WF2409E, hardware v3 |
| Firmware | `netis(WF2409E)-V3.3.43472,2022.06.08 10:47.` |
| Operating mode | WISP (`access_mode=2`, `work_mode=2`, `br_mode=2`, `conntype=1`, `repeater_enable=1`) |
| Radio | Single 2.4 GHz radio, channel 6 |
| Local AP SSID | `netis_337344` |
| Security | WPA2-PSK, AES (`sec_mode=3`, `wpa_auth=2`, `key_type=2`) |
| WPS | Disabled (`wps_enable=0`) |
| Upstream AP | 5 GHz network `HUAWEI-CT1FE5` (router associates as WISP client) |
| Client used for capture | Linux laptop with USB Wi-Fi adapter in monitor mode |
| Router boot time | approx. 16:00:00 UTC (deauth phase relative to boot) |

The router's config API is:

- `POST /cgi-bin-igd/netcore_get.cgi` with body `noneed=noneed` returns the full configuration as a JS object literal.
- `POST /cgi-bin-igd/netcore_set.cgi` with `wl_base_set=ap` / `wl_advanced_set=ap` changes settings.

---

## Symptoms

- Every connected client (including a second client that had been associated for different lengths of time) is disconnected about once a minute, then reassociates within a few seconds.
- Disconnections happen at a fixed wall-clock phase (around second `:09`/`:10` of each minute in the observed session), independent of when each client associated.
- The event is visible in monitor-mode captures as a burst of deauth frames **from the router's AP MAC** (`bc:e0:01:33:73:44`) to each client, with reason code `0x0003`.
- Router web UI stays reachable, PPPoE/WISP WAN stays connected, and uptime is continuous.

---

## Evidence

Monitor-mode capture (`/tmp/opencode/wifi.pcap`, extracted to `deauths*.tsv` in `evidence/`):

### Periodic deauth bursts from the AP (with clients associated)

Each burst originates from `bc:e0:01:33:73:44` and targets all associated client MACs with reason `0x0003`:

| Burst time (UTC) | Delta from previous | Frames in burst |
|---|---|---|
| 20:52:09.920 | — | 9 |
| 20:53:09.925 | 60.005 s | 8 |
| 20:54:09.932 | 60.007 s | 8 |
| 20:55:09.939 | 60.007 s | 16 |

### Same periodic bursts with the USB station disconnected

`evidence/deauths_nosta.tsv` shows the AP still sending the same reason-3 bursts at the same ~60 s cadence even when the USB station was not associated (traffic aimed at another associated client):

| Burst time (UTC) | Delta from previous | Frames in burst |
|---|---|---|
| 21:01:09.980 | — | 14 |
| 21:02:09.986 | 60.006 s | 9 |

Source address in all rows: `bc:e0:01:33:73:44` (AP), reason `0x0003`.

### The AP is not rebooting

During the same captures, beacon frames and TSF timestamps continued without a reset, and router uptime/WAN state stayed up across deauth bursts. This rules out watchdog reboot, crash, RF reset, or upstream outage as the cause.

---

## What was tested and ruled out

All tests kept WISP connectivity and primary internet intact. Each change was applied via the router's own API and reverted afterwards.

| Setting / hypothesis | Value tested | Result |
|---|---|---|
| WPS enabled | on | deauths continued; WPS turned off, no change |
| MAC address conflict | cloned client MAC changed to `02:11:22:33:44:55` | no change |
| TKIP vs AES | AES (`key_type=2`) | not the cause |
| Channel mismatch | channel 6 fixed | not the cause |
| Upstream instability | WISP WAN stayed connected and stable | not the cause |
| IAPP | `iapp=0` | deauths continued |
| WMM | `wmm=0` | deauths continued |
| Short GI | `shortGi=0` with `wl_stand=9` | deauths continued; see `evidence/router_config_11n_shortgi0.json` |
| Protection mode | `protection=0` with `wl_stand=9` | deauths continued; see `evidence/router_config_11n_prot0.json` |
| Other advanced settings | `wlan_partition=0`, `out_power=0`, `iapp=1`, `wmm=1`, `shortGi=1`, `protection=1` | restored to baseline; none helped |
| 11n enabled | `wl_stand=9` (or `wl_stand=11`) | periodic reason-3 deauths every ~60 s |
| 11n disabled | `wl_stand=2` (802.11b+g) | **deauths stopped completely** |

`wl_stand=2` (802.11b+g) was the only tested setting that stopped the behavior. The link was then monitored for 10+ minutes with **zero deauth frames**, 0% packet loss to the router at `192.168.0.1`, and the router's WISP uplink remained connected.

---

## Root cause analysis

The trigger is conclusively **802.11n/HT mode on the local AP while the same 2.4 GHz radio is also running a WISP STA connection**. The periodic ~60 s reason-3 deauth burst is emitted by the router's AP side and appears to be a firmware/driver timer that kicks all associated clients (reason 3 is used as a generic "client leaving" kick rather than because clients actually left).

The deauth phase is tied to router boot time (approx. 9 s offset into a 60 s timer), not to association or traffic events. Sub-features of 11n (short GI, protection, WMM, IAPP) were individually disabled without effect, so the bug sits in the HT/11n path itself rather than in those optional features.

The exact internal function responsible cannot be identified without router firmware source, but the evidence narrows it to the 11n/HT path of the firmware's simultaneous WISP-STA + local-AP handling on the single radio.

---

## Solution / Workaround

1. Set the local AP wireless standard to **802.11b+g** (`wl_stand=2`, i.e. 11n/HT disabled).
2. Keep the rest of the working configuration unchanged:
   - channel 6
   - WPA2-PSK / AES (`sec_mode=3`, `wpa_auth=2`, `key_type=2`)
   - WPS off (`wps_enable=0`)
   - WISP/repeater settings untouched
   - advanced settings restored to baseline: `iapp=1`, `wmm=1`, `wlan_partition=0`, `shortGi=1`, `protection=1`, `out_power=0`

On the router's API this is done by POSTing the existing config with `wl_stand=2` to `netcore_set.cgi` using the `wl_base_set=ap` action. The wireless/WISP subsystem restarts briefly (~13 s) and then recovers.

**Tradeoff:** the AP is limited to 802.11g rates (54 Mbps maximum) instead of 11n's 300 Mbps. For this deployment stability was more important, and the primary 5 GHz internet connection was untouched.

If 11n speed is ever required, the only untested lead found in the firmware configuration is the hidden 11n aggregation settings (`agg_status`, not exposed in the web UI).

---

## Firmware investigation

- **Installed:** `netis(WF2409E)-V3.3.43472,2022.06.08 10:47.`
- **Global Netis site** (`netis-systems.com/support/downinfo.html?id=62`) no longer lists a v3 firmware for WF2409E. It lists:
  - `Netis(WF2409E)-MTK-V4.0.260902.103039` (20-11-2026) — **only for hardware V8/V8.1 MTK; NOT compatible with v3** (flashing can brick the device)
  - BeeWiFi app builds and old V2.3.x releases
- **Netis Ukraine mirror** (`netis.ua/support/downinfo.html?id=22`) lists `netis(WF2409E)-V3.6.43472.bin` (published 15-11-2024) as the latest file labelled "only for WF2409E v3".
  - Direct URL: `https://oss.netis-systems.com/file/1045ZiGZh.bin` (3,623,332 bytes, SHA-256 `1105aa4c39676b6e88b9f5b4d87f9c80c734d32edac147a83c07010329bc92fe`)
  - **Inspected without flashing:** the image contains `VERSION_MSG_OF_ROUTER_PRODUCT=netis(WF2409E_RU) 3.6`, `FEATURE_UPGRADE_RUSSIA`, and the build stamp `%s-V%s.43472,2022.06.08 10:47.` — the **same build number and exact same build timestamp** as V3.3.43472.
  - Conclusion: V3.6.43472 is a Russian-region re-release of the same 2022-06-08 codebase, not a newer codebase, and contains no 11n fix.

**Recommendation:** do not flash V3.6.43472; it will not fix this bug and changes region/feature set. Keep the V3.3.43472 firmware and use the `wl_stand=2` workaround.

---

## Community reports

No public report of this exact symptom was found across netis-systems.com, netis.ua, the 4pda WF2409E thread (topic 776310), artnet.biz, GL.iNet forums, and Russian/Ukrainian review sites. Related but distinct reports include:

- 4pda WF2409E users describing repeater mode as "always has some glitches" and periodic whole-network drops (no 60 s reason-3 pattern, no 11n trigger identified).
- A Ukrainian review of WF2409E reporting a different firmware regression (2.6.38774 reduced Wi-Fi speed; fixed by downgrading to 2.6.38460).
- GL.iNet/OpenWrt repeater threads showing reason-3 deauths, but those are locally generated by the repeater itself or caused by uplink loss, not AP-emitted client kicks.

---

## Files in this repository

- `README.md` — this report
- `evidence/deauths_nosta.tsv` — captured AP-sourced reason-3 deauth bursts (USB station disconnected)
- `evidence/deauths_all.tsv` — full deauth capture extract
- `evidence/router_config_11g_final.json` — sanitized config with the working workaround (`wl_stand=2`)
- `evidence/router_config_11n_shortgi0.json` — sanitized config proving 11n persisted with short GI off (`wl_stand=9`, `shortGi=0`)
- `evidence/router_config_11n_prot0.json` — sanitized config proving 11n persisted with protection off (`wl_stand=9`, `protection=0`)

Credentials and PSK values have been redacted from the config excerpts.

---

## Reproduction sketch

1. Put a WF2409E (v3, firmware V3.3.43472) in WISP/repeater mode connected to an upstream AP.
2. Set the local AP to 802.11n (`wl_stand=9` or `11`) on a fixed channel (e.g. channel 6) with WPA2-PSK/AES.
3. Associate one or more clients and capture 802.11 management frames on the channel (monitor mode).
4. Observe a burst of deauth frames from the router's AP MAC to all associated client MACs with reason code 3 approximately every 60 seconds, at a fixed phase relative to router boot.
5. Change `wl_stand` to `2` (802.11b+g). The periodic deauth bursts stop and clients stay associated.
