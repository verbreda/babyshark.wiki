# Troubleshooting

## Capture fails or no packets appear

BabyShark needs `CAP_NET_RAW` and `CAP_NET_ADMIN`, or root.

Check the installed binary:

```bash
getcap /usr/sbin/babyshark
```

Expected:

```text
/usr/sbin/babyshark cap_net_admin,cap_net_raw=eip
```

If the output is empty, apply the capabilities:

```bash
sudo setcap cap_net_raw,cap_net_admin+eip /usr/sbin/babyshark
```

`libcap2-bin` must be installed for `getcap` and `setcap` to exist. The Debian
package's `postinst` needs it too.

As a quick test, run:

```bash
sudo babyshark
```

If that works but the normal user does not, the capability step is the problem.

## My configuration is not being loaded under sudo

`sudo` usually sets `HOME` to `/root`, so BabyShark looks for
`/root/babyshark.xml` instead of your own file. Pass the path explicitly:

```bash
sudo babyshark /home/you/babyshark.xml
```

## The interface list is empty

* Confirm libpcap sees interfaces: `tcpdump -D` or `ip link`.
* Wireless and Bluetooth interfaces may need to be up and may not support
  monitor mode through the driver.
* Press **R** on the **IF** page to re-query interfaces after a link change.

## The capture filter is rejected

Filters use libpcap syntax. See the
[pcap-filter manual](https://www.tcpdump.org/manpages/pcap-filter.7.html).
An invalid expression is reported on the IF page and the previous filter is
kept.

## Colors look wrong or the display is garbled

* Set `TERM` correctly, for example `export TERM=xterm-256color`.
* Try `babyshark --no-color` (or `--no-colors`).
* Make sure the terminal is at least large enough for the layout; resize and
  the program will redraw.
* Mouse escape sequences can confuse some terminals. Press **U** to disable
  mouse support.

## Configuration changes are ignored

* Press **L** to reload the active file.
* Verify that the file is the one being read. Run with an explicit path to be
  sure.
* XML errors are printed to stderr. In particular, an out-of-range value causes
  that packet definition to be skipped.
* The file must contain top-level `<packetDefs>`, `<themes>`, and
  `<appearance>` elements, not a single wrapper root. See
  [Configuration](Configuration).

## Old configuration files behave differently

Missing numeric and boolean attributes now inherit the defaults of a new packet
definition rather than zero/false. If an old file relied on implicit zeros,
spell the values out explicitly.

## Error: need to assign packet definition to interface

Open **GEN**, select the interface, and press the letter of a packet definition
before pressing **space**. See [Packet Generation](Packet-Generation).

## High CPU during transmission

`periodUS=0` transmits as fast as possible and can saturate a CPU. Set a real
period in microseconds, and lower `noThreads` if necessary.

## IPv6 packets are not decoded past the base header

Extension-header chains (Hop-by-Hop, Routing, Destination Options) are not
traversed yet. The base IPv6 header and Fragment metadata are still shown, but
upper-layer protocols behind an extension header are not decoded. This is a
known limitation.

## Build fails because `third_party/pcap_iface_mgr` is missing

The interface/capture library is a git submodule. Initialize it before running
CMake:

```bash
git submodule update --init --recursive
```

A fresh clone can also use `git clone --recurse-submodules`. If the directory is
empty, CMake cannot find `interface_manager.hpp` or the `pcap_iface_mgr` target.
See [Building and Testing](Building-and-Testing).

## Debugging with gdb

Capture requires privileges, so gdb must run as root or with the same
capabilities. To avoid a password prompt each time, add a sudoers rule:

```bash
sudo visudo
```

```text
<username> ALL=(root) NOPASSWD:/usr/bin/gdb
```

## Reporting an issue

Include:

* BabyShark version (`babyshark --version`)
* Distribution and kernel version
* Interface type (wired, wireless, Bluetooth)
* The command line used
* Any stderr output
* Whether `getcap` shows the expected capabilities

Open issues at <https://github.com/verbreda/babyshark/issues>.
