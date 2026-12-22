# Usage

## Starting BabyShark

```text
Usage: babyshark [options] [config-file]

Options:
  -h, --help        show this help and exit
  -v, --version     show the version and exit
      --no-color    disable terminal colors
      --no-colors   alias for --no-color
  config-file       optional XML configuration file to load
```

With no configuration argument, BabyShark loads `$HOME/babyshark.xml` when it
exists. If `HOME` is unset it falls back to the home directory from the password
database. A missing file is not an error; the built-in defaults are used and a
new file can be written with **S**.

The program needs capture privileges. See [Installation](Installation) for the
capability setup.

## Typical capture workflow

1. Open the **IF** view. Select an interface with the arrow keys.
2. Optionally press **F** to set a libpcap capture filter. The filter uses
   [pcap-filter syntax](https://www.tcpdump.org/manpages/pcap-filter.7.html).
3. Press **space** to start or stop capture on the selected interface.
4. Use the arrow keys or the top menu bar to move between views.
5. Use **P** to pause screen updates while keeping capture running.
6. Press **q** or **Ctrl-C** to quit.

Captured packets are classified into streams by interface, source/destination
MAC address, IP address, transport protocol and port, VLAN, and PCP. ARP, IGMP,
and ICMP messages are also collected in the **Protos** subpages.

## Global keys

| Key | Action |
| --- | --- |
| Left / Right arrow | Change view |
| Up / Down arrow | Move selection or scroll one line |
| Page Up / Page Down | Move one page |
| Home / End | Jump to the first or last entry |
| Ctrl+Up / Ctrl+Down | Scroll the hex or help view one line |
| Ctrl+Page Up / Ctrl+Page Down | Scroll the hex packet view one page |
| Ctrl+Home / Ctrl+End | Jump to the first or last hex line |
| `U` | Toggle mouse support |
| `C` | Clear data (where the page supports it) |
| `p`, `P` | Pause or resume screen updates |
| `L` | Reload the configuration file |
| `S` | Save the configuration file |
| `?` | Open the help view |
| `Ctrl-C`, `q`, `Q` | Quit |

## Page-specific keys

| Key | Action | Pages |
| --- | --- | --- |
| `C` | Clear data | ARP, Interfaces |
| `space` | Toggle transmit or receive | Interfaces, Gen |
| `R` | Reload interfaces after an IP change | Interfaces |
| `F` | Set the capture filter | Interfaces |
| `N` | Create a new packet definition | Pkts |
| `C` | Copy the selected packet definition | Pkts |
| `D` | Delete the selected packet definition | Pkts |
| `TAB` | Toggle field editor and hex preview | Pkts |
| `W` | Toggle wire/data statistics | L2, L3 |
| `S` | Clear statistics | L2, L3 |
| `N` | Toggle port names/numbers | L3 |
| `B` | Sort by bandwidth | L2, L3 |
| `I` | Sort by destination IP | L3 |
| `P` | Sort by port | L3 |
| `M` | Sort by destination MAC | L2 |
| `F` | Mark a stream as favorite to stop age-out | L2, L3, Raw |

On pages that use **S** for their own action, the page handler runs before the
global save shortcut.

## Mouse

Mouse support is enabled by default and can be toggled with **U**. Click the top
menu to change views, click a Protos subpage tab, or select rows in list views.

## Notes

* If capture privileges are missing, the interface list may still appear but
  opening an interface fails. Check [Troubleshooting](Troubleshooting).
* Pressing **L** after editing the XML file reloads interfaces and
  configuration without restarting.
* Pressing **S** writes the current packet definitions, themes, and selected
  theme back to the active configuration path.
