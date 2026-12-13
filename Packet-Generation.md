# Packet Generation

BabyShark can build and transmit test traffic from the **GEN** view. The
packets come from definitions stored in the XML configuration file, so a
scenario can be prepared in advance and shared between systems.

## Create a definition

1. Open the **PKTS** view.
2. Press **N** and enter a description. A definition is created with the
   default values.
3. Select it and edit fields with their letter shortcuts (`a` is the first
   field, `b` the second, and so on).
4. Press **TAB** to switch between the field editor and the hex preview.
5. Press **C** to copy the selected definition, **D** to delete it, and **S** to
   save the configuration file.

The frame type is one of:

* **Raw Ethernet** — Ethernet header plus payload, no IP.
* **Raw IPv4** — IPv4 header and payload with a selectable protocol, but no UDP.
* **UDP/IPv4** — full IPv4 and UDP headers.

Depending on the frame type, the editor exposes the source and destination MAC
addresses, VLAN tagging, PCP, EtherType or 802.3 length mode, IPv4 addresses,
DSCP/ECN, protocol, UDP ports, packet and payload length, transmit period, and
thread count.

## Assign and transmit

1. Open **GEN** and select the target interface.
2. Press the letter shown for the definition (`a`, `b`, `c`, …) to assign it to
   that interface.
3. Press **space** to start or stop transmission.
4. If the interface is not open for capture, BabyShark opens it first.

The generator refuses to start if no definition is assigned. Assign a
definition before pressing **space**.

## Tuning

| Setting | Effect |
| --- | --- |
| `periodUS` | Delay between packets in microseconds. `0` means no sleep, as fast as the machine allows. |
| `noThreads` | Number of transmit threads. Limited to the number of online CPUs. |
| `pktLenB` | Total frame length. Larger values increase bandwidth. |
| `payloadLenB` | Payload length when `pktLenB` is not specified. |

Each generated payload starts with a sequence number followed by an
incrementing byte pattern, which makes gaps and reordering visible on the
receiving side.

## XML example

```xml
<packetDefs>
  <pktDef
    name="udp-test"
    dstMAC="01:00:5e:00:00:01"
    srcMAC="00:11:22:33:44:55"
    ethType="2048"
    isVlanTagged="true"
    vid="100"
    pcp="5"
    dstIP="239.1.1.1"
    srcIP="192.168.1.10"
    protocol="17"
    dstUdpPort="5000"
    srcUdpPort="5001"
    pktLenB="128"
    periodUS="1000"
    noThreads="1" />
</packetDefs>
```

See [Configuration](Configuration) for the full attribute list and length
rules.

## Permissions

Transmission uses the same capture handle as reception. Grant
`cap_net_raw` and `cap_net_admin` to the binary, or run as root. See
[Installation](Installation).

## Cautions

You are responsible for the traffic you generate. Test on an isolated segment
or with destinations you control. On wireless interfaces, transmitted frames
may not behave like ordinary unicast traffic because of link-layer retries and
rate adaptation.
