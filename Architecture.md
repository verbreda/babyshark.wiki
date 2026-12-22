# Architecture

This page is a map for contributors. It describes the source layout and the
path a captured packet takes through the program.

## Source layout

```text
src/            Common application code
  main.cpp        Command line, signal setup, process lifetime
  data.cpp        Interface state, capture/transmit callbacks, streams, log,
                  and protocol trackers
  config.cpp      XML configuration load/save
  pkt_defs.cpp    Packet definition model
  streamlist.cpp  Layer-2/layer-3 stream table
  loglist.cpp     Rolling packet log
  mac_address.*   MAC address helpers
  ipv4_address.*  IPv4 address helpers
  ipv6_address.*  IPv6 address helpers (text form and column abbreviation)
  pktstats.*      Application-facing statistics helpers
  theme(s).cpp    ncurses color themes (default: dark)
  tinyxml2.*      Vendored XML parser

third_party/
  pcap_iface_mgr/ Vendored interface discovery, libpcap capture/transmit and
                  per-interface statistics library (git submodule)

parsers/src/    Protocol parsers
  pkt_parser.cpp  Top-level Ethernet/IP/transport dispatcher
  eth_parser.cpp  Ethernet and VLAN
  ipv4_parser.cpp
  ipv6_parser.cpp
  arp_parser.cpp
  icmp_parser.cpp
  icmpv6_parser.cpp
  igmp_parser.cpp
  udp_parser.cpp
  tcp_parser.cpp
  ptp_parser.cpp
  lldp_parser.cpp
  checksum16.cpp

parsers/tests/  GoogleTest parser tests and pcap fixtures

pages/src/      NCurses views
  pages.cpp       Top-level event loop and view switching
  page_base.cpp   Common page behavior
  page_*.cpp      Individual views

scripts/        Help generation, Debian postinst, cppcheck wrapper
help.txt        Source for the built-in help page
```

## Packet flow

1. A `pcap_iface_mgr` capture thread calls the callback registered by
   `Data::OpenInterface()` (`Data::captureCallback()`).
2. `Data::captureCallback()` copies the frame into a `PktParser` and calls
   `Parse()`.
3. `PktParser` parses Ethernet, then dispatches on EtherType:
   * IPv4 → UDP, TCP, IGMP, ICMP, or raw payload
   * IPv6 → UDP, TCP, or ICMPv6
   * ARP, PTP, or LLDP directly
   * PTP is also recognised over UDP ports 319 and 320
4. Fully parsed, non-fragment frames are added to the stream table, the packet
   log, and the ARP/IGMP/ICMP trackers.
5. Fragments are logged but are not stream-matched.
6. Unsupported or truncated frames increment an application counter; the
   library separately tracks oversized capture records and pcap error counters.

`PktParser` owns a copy of the frame (`lastPacket`) so internal payload
pointers never refer to caller-owned memory.

## Threading

* `pcap_iface_mgr` owns one capture thread per open interface and the transmit
  worker threads for that interface.
* Each transmitting definition can use several transmit threads, bounded by
  `MaxTxThreads()` (online CPUs).
* `Data` serializes transmit-frame construction and injection per interface
  with `InterfaceUiState::txMutex`; the library holds its own pcap state and
  never lets a join wait on a transmit worker inside `pcap_inject()`.
* `StreamList` and `LogList` use recursive mutexes because their accessors can
  call one another. `Data` uses a recursive mutex for the interface list and
  per-interface application state.

The GUI thread never blocks on capture; it redraws from the shared data
structures.

## Shutdown and signals

`SIGTERM`, `SIGHUP`, and `SIGINT` handlers only record the signal number and
write one byte to a nonblocking, close-on-exec self-pipe. Stale bytes are
drained before the handlers are installed, and a partial install is rolled
back. The GUI loop consumes the pipe, stops the capture and transmit threads,
and restores the terminal from normal context. This keeps the signal path
async-signal-safe.

After the GUI thread joins, `main()` restores the previous signal dispositions
with `ShutdownTerminationSignalHandlers()` and exits with `128 + signal` when a
termination signal was seen (otherwise 0). The pipe descriptors intentionally
stay open until process exit so a handler already running on another thread can
still write to them.

`std::terminate` still has a handler that restores the terminal before
aborting.

## Parsers and tests

Every parser has a `Parse()` entry point returning `STATUS_OK` or
`STATUS_ERROR`, and a validity flag on its header structure. The tests in
`parsers/tests/parser_tests.cpp` cover normal decoding, truncation, malformed
lengths, checksums, and edge cases such as:

* IGMPv3 auxiliary data lengths
* QQIC interval scaling
* PTP `correctionField` sign extension
* IPv4 fragmentation metadata
* Truncated IPv6 and transport headers

Run them with the `tests` build type; see
[Building and Testing](Building-and-Testing).

## Extending a protocol

1. Add or extend a parser in `parsers/src/`.
2. Wire it into `PktParser::Parse()` at the right dispatch point.
3. Add the header to `PktParser` and copy/clear it with the other headers.
4. Feed it into `Data` from `captureCallback()` if it needs a view.
5. Add a page under `pages/src/` and register it in `pages.cpp` when the data
   needs its own screen.
6. Add regression tests and pcap fixtures.

## AI assistance

Parts of the codebase were generated or modified with AI assistance and
reviewed by the maintainer. File headers identify those portions. See
[AI_USAGE.md](https://github.com/verbreda/babyshark/blob/main/AI_USAGE.md) for
the policy.
