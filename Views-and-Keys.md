# Views and Keys

BabyShark's top bar switches between eleven views. Use the left and right arrow
keys, or click a menu item with the mouse. A full key reference is in
[Usage](Usage).

| View | Purpose |
| --- | --- |
| **IF** | Interfaces, capture control, capture filter |
| **L2** | Layer-2 stream table (MAC, EtherType, VLAN) |
| **L3** | Layer-3 stream table (IP, protocol, port) |
| **RAW** | Packet list with raw hex and decoded views |
| **LOG** | Recent captured packets |
| **STAT** | Per-interface received/transmitted counters |
| **PROTOS** | ARP, IGMP, and ICMP detail pages |
| **GEN** | Test-traffic generator control |
| **PKTS** | Packet definition list and editor |
| **OPTS** | Color theme selection |
| **HELP** | Built-in key reference |

## IF — Interfaces

Shows every interface discovered by libpcap with its identifier, name,
addresses, capture state, filter, and counters.

* **space** opens or closes the selected interface for capture.
* **F** sets the libpcap capture filter. Invalid filters are reported and the
  previous filter is kept.
* **R** re-queries interfaces, useful after an IP address change.
* **C** clears interface data.

## L2 — Layer-2 streams

Streams are keyed by source and destination MAC address, EtherType, VLAN ID,
and PCP. The table distinguishes **wire** size (including Ethernet overhead)
from **data** size with **W**. **B** sorts by bandwidth, **M** sorts by
destination MAC, and **F** marks a stream as a favorite so it is not aged out.

Columns include ID, interface, source MAC, destination MAC, EtherType, VLAN ID,
packet count, bytes, current bandwidth, and peak bandwidth.

## L3 — Layer-3 streams

Streams are keyed by IP addresses, protocol, and UDP/TCP port. **N** toggles
between well-known port names and numeric ports. **I** sorts by destination IP,
**P** by port, and **B** by bandwidth. **W** switches between wire and data
statistics.

## RAW — Raw packets

Lists retained packets with ID, interface, destination/source MAC, and packet
length. **TAB** cycles between the hex view, the decoded view, and a bandwidth
graph. In the hex and decoded views, Ctrl+arrow and Ctrl+Page keys scroll the
contents; the same Ctrl+Up/Ctrl+Down bindings scroll the HELP page. In the graph
view, `+` and `-` zoom the time window. **F** marks the stream as a favorite so
it is not aged out.

## LOG — Capture log

A rolling log of recent packets with timestamp, interface, source,
destination, protocol, and length. **TAB** toggles the hex and decoded views.
**C** clears the log.

## STAT — Interface statistics

Per-interface transmit and receive totals in either wire or data units. **W**
toggles the mode. Oversized and unsupported frames are counted separately so
they do not distort byte totals.

## PROTOS — Protocol details

The Protos view has three subpages. Switch between them with the **TAB** key,
the subpage tabs, or the mouse.

* **ARP** — observed ARP requests and replies, with clear (**C**).
* **IGMP** — IGMP queries and reports, including IGMPv3 group records.
* **ICMP** — ICMP echo and error messages with type/code details.

A PTP parser exists in the code base, but PTP does not currently have its own
page.

## GEN — Generator

Controls test-packet transmission. Select an interface, assign a packet
definition with its letter (`a`, `b`, …), and press **space** to start or stop
transmission. The page lists definitions and their assigned interfaces. See
[Packet Generation](Packet-Generation).

## PKTS — Packet definitions

Lists configured definitions and edits the selected one. Field rows use letter
shortcuts (`a`, `b`, …). **TAB** switches between the field editor and a hex
preview. **N** creates a definition, **C** copies one, **D** deletes one, and
**S** saves the configuration.

## OPTS — Options

Selects the color theme with the up and down arrows. The choice is stored as
`appearance selectedTheme` when the configuration is saved.

## HELP — Help

The built-in key reference, generated from `help.txt`.
