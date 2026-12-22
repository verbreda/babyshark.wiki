<p align="center">
  <img src="babyshark-banner.jpg" alt="BabyShark" width="100%">
</p>

# BabyShark Wiki

**BabyShark** is a text-based, ncurses network monitoring and packet-debugging
tool for Linux. It is designed for embedded systems, serial consoles, and SSH
sessions where a display manager is unavailable or X11 forwarding is unwanted.
It sits between a full packet analyzer such as Wireshark and a command-line
tool such as tcpdump.

The primary goal is to monitor specific packet **streams** — packets that share
the same interface, source and destination MAC and IP addresses, transport
protocol and port, VLAN, and PCP values — and to show live per-stream totals and
bandwidth.

Current release: **3.1.0**

## Features

* VLAN-tagged Ethernet monitoring
* IPv4 and IPv6 monitoring, with long IPv6 addresses abbreviated in tables
* ARP, ICMP, ICMPv6, IGMP, and PTP parsing
* UDP, TCP, and LLDP decoding
* Raw packet hex view
* Wired, wireless, and Bluetooth Ethernet interfaces
* Test packet generation and transmission
* Packet definitions stored in an XML file
* NCurses color themes (default: `dark`) and mouse support
* Per-stream byte, packet, and wire-bandwidth statistics

## Quick start

Download the Debian package from the
[releases page](https://github.com/verbreda/babyshark/releases), then install it:

```bash
sudo dpkg -i babyshark_3.1.0_amd64.deb
babyshark
```

The package's `postinst` grants `cap_net_raw` and `cap_net_admin` to
`/usr/sbin/babyshark`, so capture works without running the whole program as
root. Install `libcap2-bin` first if it is not already present.

## Documentation

| Page | Contents |
| --- | --- |
| [Installation](Installation) | Packages, prerequisites, capabilities, uninstalling |
| [Usage](Usage) | Command line, capture workflow, keyboard reference |
| [Views and Keys](Views-and-Keys) | What each screen shows |
| [Configuration](Configuration) | `babyshark.xml`, packet definitions, themes |
| [Packet Generation](Packet-Generation) | Creating and transmitting test traffic |
| [Supported Protocols](Supported-Protocols) | Decoders and current limitations |
| [Building and Testing](Building-and-Testing) | CMake builds, tests, coverage |
| [CI and Releases](CI-and-Releases) | GitHub Actions and release process |
| [Architecture](Architecture) | Source layout and packet flow |
| [Troubleshooting](Troubleshooting) | Permissions, filters, terminal issues |

## Project links

* Repository: <https://github.com/verbreda/babyshark>
* Releases: <https://github.com/verbreda/babyshark/releases>
* Issues: <https://github.com/verbreda/babyshark/issues>
* CI status: <https://github.com/verbreda/babyshark/actions/workflows/ci.yml>
* License: [MIT](https://github.com/verbreda/babyshark/blob/main/LICENSE)
* AI usage: [AI_USAGE.md](https://github.com/verbreda/babyshark/blob/main/AI_USAGE.md)
