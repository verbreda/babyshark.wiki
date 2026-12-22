# Building and Testing

BabyShark uses CMake and a C++17 compiler.

## Prerequisites

| Package | Purpose |
| --- | --- |
| `cmake` >= 3.16 | Build system (also required by the vendored `pcap_iface_mgr`) |
| `g++` with C++17 | Compiler |
| `libc6-dev` | C library headers |
| `libpcap-dev` >= 1.5 | Capture, injection, and immediate mode |
| `libncurses-dev` >= 6.0 | Terminal user interface |
| `xxd` | Generates the embedded help text |
| `dpkg-dev` and `file` | Debian package generation (`dpkg-shlibdeps`) |
| `binutils` (`objdump`) | Generates the Debian `preinst` glibc check |
| `gcovr` | Optional coverage reports |
| `lcov` | Optional LCOV coverage target |

On Debian or Ubuntu:

```bash
sudo apt-get install build-essential cmake xxd libpcap-dev libncurses-dev \
    libcap2-bin dpkg-dev file gcovr lcov
```

## Clone

The build uses two submodules: `third_party/pcap_iface_mgr` provides interface
discovery, capture/transmit, and per-interface statistics, and
`googletest-src` provides the parser test framework:

```bash
git clone https://github.com/verbreda/babyshark.git
cd babyshark
git submodule update --init --recursive
```

If `third_party/pcap_iface_mgr` is empty, the CMake configure step fails. Run
the submodule command above (or clone with
`git clone --recurse-submodules`) before configuring.

## Build everything

```bash
./build_all.sh
```

This creates:

* `build/debug/babyshark`
* `build/release/babyshark`
* `build/release/babyshark_<version>_<arch>.deb`

The Debian package is built with `CPACK_DEBIAN_PACKAGE_SHLIBDEPS` enabled, so
its runtime dependencies (`libc6`, `libstdc++6`, `libpcap`, ncurses) come from
`dpkg-shlibdeps` instead of a hard-coded list. A build step also produces a
`preinst` script from the binary's `GLIBC_*` symbol versions; the package
refuses to install on a target with an older glibc and prints the required
version.

## Manual build

```bash
mkdir -p build/release
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release
cmake --build build/release --parallel
cpack --config build/release/CPackConfig.cmake -G DEB
```

## CMake options

| Option | Default | Purpose |
| --- | --- | --- |
| `BABYSHARK_WEXTRA` | `OFF` | Enable `-Wextra` warnings |
| `BABYSHARK_WERROR` | `OFF` | Treat warnings as errors |
| `BABYSHARK_SANITIZE` | `OFF` | Build with AddressSanitizer and UBSan |
| `BABYSHARK_DEB_SETCAP` | `ON` | Include the Debian `postinst` that grants capture capabilities |

Example with strict warnings:

```bash
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DBABYSHARK_WERROR=ON
```

## Unit tests

```bash
cmake -S . -B build/tests -DCMAKE_BUILD_TYPE=tests
cmake --build build/tests --parallel
ctest --test-dir build/tests --output-on-failure
```

Each GoogleTest case is registered with CTest individually (28 cases), so
failures are reported per case and a subset can be selected with
`ctest -R TestBuild`. Use `ctest -N` to list them.

The test executable can be run directly; an optional argument selects the pcap
directory:

```bash
./build/tests/parsers/parser_tests
./build/tests/parsers/parser_tests parsers/tests/pcaps
```

The `tests` build type enables coverage instrumentation and GoogleTest. If the
`googletest-src` submodule is missing, CMake falls back to a system GoogleTest.
If neither is available, the test target is skipped with a warning. The
`third_party/pcap_iface_mgr` submodule is always required, including for test
builds.

## Coverage

When `gcovr` is installed:

```bash
cmake --build build/tests --target parser_tests_coverage_html
cmake --build build/tests --target parser_tests_coverage_xml
```

When `lcov` is installed:

```bash
cmake --build build/tests --target parser_tests_coverage_lcov
```

Generated reports are written under `build/tests`.

## Sanitizers

```bash
cmake -S . -B build/sanitize \
    -DCMAKE_BUILD_TYPE=tests \
    -DBABYSHARK_SANITIZE=ON
cmake --build build/sanitize --parallel
ASAN_OPTIONS=detect_leaks=1 \
UBSAN_OPTIONS=print_stacktrace=1 \
ctest --test-dir build/sanitize --output-on-failure
```

## Static analysis

`scripts/run_cppcheck.sh` runs `cppcheck` over `src`, `parsers/src`, and
`pages/src` with the repository's suppression list:

```bash
./scripts/run_cppcheck.sh
```

`cppcheck` is not required for a normal build.

## Test data

Parser regression tests use the pcap files in `parsers/tests/pcaps`. Test
sources live in `parsers/tests/parser_tests.cpp`.
