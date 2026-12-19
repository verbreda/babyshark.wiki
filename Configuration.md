# Configuration

BabyShark stores packet definitions and appearance settings in an XML file.

## File location

* Default: `$HOME/babyshark.xml`
* If `HOME` is unset, the home directory from the password database is used.
* A different file can be passed on the command line:

  ```bash
  babyshark /etc/babyshark.xml
  ```

* Press **L** to reload the active file.
* Press **S** to save the current definitions and theme choice.

If the file does not exist, built-in defaults are used. A write is attempted
when **S** is pressed.

## File structure

The file is a sequence of sibling top-level elements, matching what BabyShark
writes. It is **not** wrapped in a single root element:

```xml
<packetDefs>
  ...
</packetDefs>
<themes>
  ...
</themes>
<appearance selectedTheme="dark" />
```

The loader looks up `packetDefs`, `themes`, and `appearance` directly from the
document, so wrapping them in another element prevents them from being found.

## Packet definitions

Each definition is a `<pktDef>` element inside `<packetDefs>`. Missing
attributes inherit the built-in defaults. An invalid value prints a message on
stderr and skips that definition.

| Attribute | Default | Range / meaning |
| --- | --- | --- |
| `name` | `undefined` | Display name |
| `dstMAC` | `01-00-5e-00-00-01` | Destination MAC |
| `srcMAC` | `00:00:00:00:00:00` | Source MAC |
| `ethType` | `2048` (0x0800) | EtherType, 0–65535 |
| `isVlanTagged` | `true` | Insert an 802.1Q tag |
| `vid` | `1` | VLAN ID, 0–4095 |
| `pcp` | `7` | Priority code point, 0–7 |
| `isRTagged` | `false` | Use an outer/provider tag |
| `isEthernetLength` | `false` | Treat the type field as an 802.3 length |
| `isIPv4RawPayload` | `false` | Put the payload directly after IPv4 |
| `dstIP` | `239.0.0.1` | Destination IPv4 address |
| `srcIP` | `192.168.1.1` | Source IPv4 address |
| `protocol` | `17` | IPv4 protocol number (17 = UDP) |
| `DSCP` | `0` | Differentiated services code point, 0–63 |
| `ECN` | `0` | Explicit congestion notification, 0–3 |
| `dstUdpPort` | `1234` | Destination UDP port, 0–65535 |
| `srcUdpPort` | `1234` | Source UDP port, 0–65535 |
| `pktLenB` | `128` | Total frame length in bytes |
| `payloadLenB` | derived | Payload length in bytes |
| `periodUS` | `1000000` | Transmit period in microseconds; 0 = as fast as possible |
| `noThreads` | `1` | Transmit threads, from 1 to the CPU count |

MAC addresses accept `aa-bb-cc-dd-ee-ff`, `aa:bb:cc:dd:ee:ff`, or
`aabbccddeeff`.

### Length rules

* If both `pktLenB` and `payloadLenB` are zero, the minimum valid frame length
  is used.
* If only `payloadLenB` is set, the total length is derived from it.
* Otherwise `pktLenB` wins and must be larger than the protocol overhead; it is
  clamped to the valid minimum and maximum.
* When `ethType` is 1500 or less, 802.3 length mode is enabled automatically,
  even if `isEthernetLength` is omitted. In that mode the Ethernet length field
  is kept in sync with the payload.

## Themes

The `themes` element holds `<theme name="...">` entries. Each color attribute is
an ncurses color index from 0 to 15. Missing attributes default to 0, so provide
all of them for a predictable result.

Built-in themes, in the order shown on the Options page:

* `modearcroot`
* `midnightcommander`
* `dark`

`dark` is the default: when the file has no `appearance` element, or the
element has no usable `selectedTheme`, a fresh profile starts on `dark`.

A custom theme with the same name replaces the built-in one. Color attribute
names are:

```text
PRIMARY_BG
MENU_FG              MENU_BG
STATUS_ENABLE_FG     STATUS_DISABLE_FG
MENU_SELECTED_FG     MENU_SELECTED_BG
SELECTED_FG          SELECTED_BG
STATUS_FG            STATUS_BG
HEADER_FG
NORMAL_FG
ERROR_FG
OLD_FG
HIGHLIGHTED_FG
ACTIVE_FG
INACTIVE_FG
```

The `appearance` element selects the active theme:

```xml
<appearance selectedTheme="dark" />
```

An unknown theme name prints a warning and keeps the default selection.
A saved `selectedTheme` always overrides the built-in `dark` default.

## Complete example

```xml
<packetDefs>
  <pktDef
    name="mcast-test"
    dstMAC="01:00:5e:00:00:01"
    srcMAC="00:11:22:33:44:55"
    ethType="2048"
    isVlanTagged="true"
    vid="100"
    pcp="5"
    isRTagged="false"
    isEthernetLength="false"
    isIPv4RawPayload="false"
    dstIP="239.1.1.1"
    srcIP="192.168.1.10"
    protocol="17"
    DSCP="0"
    ECN="0"
    dstUdpPort="5000"
    srcUdpPort="5001"
    pktLenB="128"
    payloadLenB="100"
    periodUS="1000"
    noThreads="1" />
</packetDefs>

<themes>
  <theme name="dark"
    PRIMARY_BG="0"
    MENU_FG="0" MENU_BG="7"
    STATUS_ENABLE_FG="2" STATUS_DISABLE_FG="1"
    MENU_SELECTED_FG="0" MENU_SELECTED_BG="6"
    SELECTED_FG="0" SELECTED_BG="6"
    STATUS_FG="0" STATUS_BG="7"
    HEADER_FG="7"
    NORMAL_FG="15"
    ERROR_FG="9"
    OLD_FG="7"
    HIGHLIGHTED_FG="11"
    ACTIVE_FG="10"
    INACTIVE_FG="9" />
</themes>

<appearance selectedTheme="dark" />
```

Saving from the program rewrites the file in this exact structure, including
all packet attributes and all theme colors.
