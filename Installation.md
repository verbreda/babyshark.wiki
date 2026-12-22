# Installation

BabyShark runs on Linux and needs raw packet capture access. The Debian package
is the recommended installation method; building from source is also supported.

## Requirements

| Requirement | Notes |
| --- | --- |
| Linux | Tested on Debian and Ubuntu |
| A terminal with ncurses | Local console, serial console, or SSH |
| `libpcap` | Packet capture and transmission |
| `libncurses` | User interface |
| Capture privileges | `CAP_NET_RAW` and `CAP_NET_ADMIN`, or root |

Build prerequisites are slightly larger; see
[Building and Testing](Building-and-Testing).

## Install the Debian package

Download the latest package from the
[releases page](https://github.com/verbreda/babyshark/releases), then run:

```bash
sudo dpkg -i babyshark_3.1.0_amd64.deb
```

If dependency resolution is needed:

```bash
sudo apt-get install -f
```

The package installs the binary to `/usr/sbin/babyshark`.

### Capture capabilities

The package's `postinst` grants the two capabilities needed for capture:

```bash
sudo getcap /usr/sbin/babyshark
# /usr/sbin/babyshark cap_net_admin,cap_net_raw=eip
```

`libcap2-bin` must be installed on the target for the maintainer script to run.
If you build a package with `-DBABYSHARK_DEB_SETCAP=OFF`, apply the capabilities
manually:

```bash
sudo setcap cap_net_raw,cap_net_admin+eip /usr/sbin/babyshark
```

Without capabilities, start the program as root:

```bash
sudo babyshark
```

A plain `cmake --install` does **not** run the Debian postinst and does not
change capabilities.

## Build and install from source

```bash
git clone https://github.com/verbreda/babyshark.git
cd babyshark
git submodule update --init --recursive
./build_all.sh
sudo dpkg -i build/release/babyshark_*.deb
```

The submodule step fetches `third_party/pcap_iface_mgr` (required to build) and
the optional GoogleTest sources used by the parser test build.

For manual CMake commands, test builds, and options, see
[Building and Testing](Building-and-Testing).

## Run without installing

```bash
./build/release/babyshark
```

Add capabilities to that binary if you do not want to use `sudo`:

```bash
sudo setcap cap_net_raw,cap_net_admin+eip build/release/babyshark
```

## Uninstall

```bash
sudo dpkg -r babyshark
```

Configuration in `$HOME/babyshark.xml` is not removed automatically.
