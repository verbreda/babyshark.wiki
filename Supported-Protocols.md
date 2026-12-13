# Supported Protocols

BabyShark's parser library decodes frames once and exposes the result to every
view. The table below describes what is decoded today and where it appears.

| Layer | Protocol | Decoded | Where it is visible |
| --- | --- | --- | --- |
| L2 | Ethernet II | Yes | L2, RAW, LOG |
| L2 | IEEE 802.3 length frames | Yes | L2, RAW, LOG |
| L2 | 802.1Q VLAN | Yes | L2, RAW, LOG |
| L2 | QinQ / provider tag | Yes | L2, RAW, LOG |
| L2 | LLDP | Yes | Raw/decoded packet text |
| L3 | IPv4 | Yes | L3, RAW, LOG |
| L3 | IPv6 | Yes, base header | L3, RAW, LOG |
| L3 | ARP | Yes | Protos → ARP |
| L4 | UDP | Yes | L3, RAW, LOG |
| L4 | TCP | Yes | L3, RAW, LOG |
| L4 | ICMP | Yes | Protos → ICMP |
| L4 | ICMPv6 | Yes | RAW, LOG |
| L4 | IGMPv2 / IGMPv3 | Yes | Protos → IGMP |
| L4 | PTP v1 / v2 | Yes | Raw/decoded packet text |

## Details

* **Ethernet and VLAN** — 802.1Q and provider tags are parsed, including VLAN ID
  and PCP. Untagged frames still participate in L2 streams with a blank VLAN
  field.
* **IPv4** — Source/destination addresses, protocol, DSCP/ECN, fragmentation
  flags, and fragment offset are available. Fragments are logged but are not
  matched into streams or higher-level protocol trackers.
* **IPv6** — The base header and a Fragment header are decoded. Hop-by-Hop,
  Routing, and Destination Options headers are not traversed, so upper-layer
  protocols behind an extension-header chain are not decoded. Jumbograms are
  rejected.
* **ARP** — Requests and replies are collected on the ARP subpage.
* **IGMP** — v2 and v3 queries and reports, including v3 group records and
  source lists. The query interval is stored in centiseconds.
* **ICMP** — Echo and error messages, with type and code details.
* **ICMPv6** — Parsed and shown in packet text; there is no dedicated ICMPv6
  page.
* **PTP** — v1 and v2 headers, including a signed 48-bit `correctionField`.
  There is no dedicated PTP page yet.
* **LLDP** — TLVs are decoded and shown in packet text.

## Current limitations

* IPv6 extension-header chains are not walked.
* A dedicated PTP view is not wired into the interface.
* Stream identity includes IPv4/IPv6 addresses, transport protocol, and the
  UDP or TCP port, so TCP and UDP flows are tracked separately.
* Unsupported or truncated frames are counted on the interface page instead of
  being silently discarded.

These limitations are tracked in `TODO.txt` in the repository.
