# CI and Releases

## GitHub Actions

The primary pipeline is `.github/workflows/ci.yml`. It runs on every push, every
pull request, and manual `workflow_dispatch` runs, and has four jobs:

| Job | What it does |
| --- | --- |
| Build Debug | Configures and builds with warnings as errors |
| Build Release | Configures and builds, creates the Debian package, verifies its control metadata, uploads it as an artifact |
| Parser tests | Builds the `tests` configuration, runs `ctest`, generates Cobertura coverage with `gcovr` |
| ASan/UBSan | Builds and tests with AddressSanitizer and UBSan; allowed to fail |

Additional behavior:

* Superseded runs on the same branch or pull request are cancelled.
* The coverage summary is written to the job summary page.
* Artifacts include the `.deb`, `coverage.xml`, the coverage text summary, the
  last test log, and the sanitizer log.
* Jobs run with `BABYSHARK_WERROR=ON` so new warnings fail the build.
* A run can be started manually from **Actions → CI → Run workflow** without
  pushing a commit.
* The Release job inspects the `.deb` with `dpkg-deb` and fails if the generated
  `preinst` is missing, if `libc6 (>= …)` or `libstdc++6 (>= …)` dependencies
  are absent, or if the old build-time `libc6-dev` dependency reappears. The
  pipeline installs `file` for `dpkg-shlibdeps`.

CI is visible at:

<https://github.com/verbreda/babyshark/actions/workflows/ci.yml>

## Release workflow

`.github/workflows/release.yml` runs when a tag matching `v*` is pushed. It:

1. Checks out the tag with its submodules.
2. Builds and runs the parser tests.
3. Builds the Release binary with warnings as errors.
4. Creates the Debian package and verifies its generated `preinst` and runtime
   dependencies.
5. Publishes a GitHub Release and attaches the `.deb`.

The workflow uses the repository's `GITHUB_TOKEN` with `contents: write`.

### Cutting a release

```bash
git checkout main
git pull
git tag -a v3.1.0 -m "BabyShark 3.1.0"
git push origin v3.1.0
```

The tag push starts the release job. When it finishes, the package appears at:

```text
https://github.com/verbreda/babyshark/releases/tag/v3.1.0
```

The package filename uses the CMake project version, for example
`babyshark_3.1.0_amd64.deb`. Bump `project(babyshark VERSION ...)` in
`CMakeLists.txt` before tagging a new version.

To replace the package on an existing release, re-run the workflow; it uploads
with `--clobber` when the release already exists.

## Dependabot

`.github/dependabot.yml` checks weekly for:

* GitHub Actions version updates
* Updates to the `googletest-src` and `third_party/pcap_iface_mgr` submodules

Dependabot opens pull requests, and the normal CI pipeline validates them.

## Local reproduction

Everything the pipelines do can be run locally:

```bash
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DBABYSHARK_WERROR=ON
cmake --build build/release --parallel
cpack --config build/release/CPackConfig.cmake -G DEB

cmake -S . -B build/tests -DCMAKE_BUILD_TYPE=tests
cmake --build build/tests --parallel
ctest --test-dir build/tests --output-on-failure
```

See [Building and Testing](Building-and-Testing) for coverage and sanitizer
commands.
