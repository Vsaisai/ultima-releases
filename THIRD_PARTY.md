# Third-party components

The original application, native bridge and integration scripts are MIT-licensed
under the root LICENSE. Upstream software keeps its own copyright and licence.
This project is an independent application; upstream authors do not endorse it.

## Exact source pins

| Component | Repository | Commit | Licence / notice |
|---|---|---|---|
| ByeDPI v0.17.3 | https://github.com/hufrea/byedpi | 7efde1b1296eaaa187b70e951894dde17527489c | MIT, hufrea; kavl.h also retains Attractive Chaos's MIT notice |
| HEV SOCKS5 Tunnel 2.7.4 | https://github.com/heiher/hev-socks5-tunnel | 677bb4530cfc867cd44d88d298960c8d8d9fbfad | MIT, hev |
| HEV SOCKS5 Core | https://github.com/heiher/hev-socks5-core | 103d99705afcc7663a7e7dcee11a94850da263e0 | MIT, hev |
| HEV Task System | https://github.com/heiher/hev-task-system | b2be0b33a236b4776ff92425f61bfa12b2a2a6fd | MIT, original source notices retained |
| lwIP fork | https://github.com/heiher/lwip | 9f5fa882d5a2675aae9907be21b463359ba8b632 | BSD, original source notices retained |
| YAML fork | https://github.com/heiher/yaml | 162227cd7d2b6108bc8bc133273e11413222ddf4 | MIT; original LibYAML MIT notice also bundled |
| Flowseal domain lists / partial scenarios | https://github.com/Flowseal/zapret-discord-youtube | 7b09000c6dd41d616525c8f9ca9b66161fa0d6fe | MIT, bol-van and Flowseal; original notice bundled |

The two top-level Git submodules are declared in .gitmodules. The HEV commit
contains the four subordinate gitlinks. The complete-source ZIP can instead
contain pristine snapshots of these exact commits. scripts/fetch-native.sh
fetches only source and does not run either engine. Native builds require
Python 3 for deterministic patch generation.

## Bundled notices

APK assets under app/src/main/assets/licenses include the original top-level
licences, distinct copyright-bearing C/assembly source comment blocks, the
original LibYAML 0.2.2 MIT licence, and Apache-2.0 text for upstream Android build
recipes preserved in source distributions. The original LibYAML notice was
obtained from https://github.com/yaml/libyaml/blob/0.2.2/LICENSE
(Git blob e8f880541be762b6937fa15e76cf0931be53c36a).

scripts/collect-native-notices.py copies notices from the pinned vendor trees;
it never invokes the networking engines. The pristine vendor trees retain
their original file-level copyright statements.

`scenario-sources` assets preserve the three referenced Flowseal host lists and
their source hashes. `flowseal-LICENSE.txt` retains the unmodified upstream
license, and `flowseal-NOTICE.txt` clarifies the adaptation. ULTIMA includes no
WinDivert, Windows/zapret executable, Lua code or upstream fake payload blob.
The upstream file's WinDivert distribution paragraph describes upstream only.
The source geometry analysis also consulted zapret2 `nfq2/protocol.c` at
`1462555d09457b768da2f87a3d385afd25193468`; its code is not copied into the APK.

## Integration and modifications

### Modern Full runtime

Only Full includes Kotlin, Jetpack Compose/Material 3, AndroidX Activity/Lifecycle,
DataStore and coroutines. `docs/runtime-dependencies.json` records all resolved
runtime coordinates, artifact SHA-256 and upstream POM licenses. Full assets
include `modern-runtime-notices.txt`, original AndroidX Apache notice and DataStore
protobuf BSD notice; native/shared notices remain in both editions. The generator
`scripts/collect-runtime-notices.py` checks resolved artifact hashes before copying
upstream notices. Compiler plugins and preview tools are build dependencies, not
packaged application runtime.

Full 0.4.4 additionally includes the Shizuku API/provider runtime (13.1.5) for
optional, user-requested read-only route and Private DNS diagnostics. The original
MIT notice is bundled in the Full APK and available at
[`licenses/Shizuku-MIT.txt`](licenses/Shizuku-MIT.txt); its resolved runtime
components and licenses are included in
[`licenses/modern-runtime-notices.txt`](licenses/modern-runtime-notices.txt).
Lite does not contain Shizuku. Basic VPN/SOCKS operation does not require Shizuku.

Full additionally packages the upstream AndroidX graphics-path and DataStore
counter ARM64 helper libraries. They are independent of the shared ByeDPI/HEV
engine. Their metadata and hashes are recorded in the release validation directory.

### Shared network integration

The Android Java/Kotlin wrapper from dovecoteescapee/ByeDPIAndroid was consulted
for architecture and lifecycle analysis. Its old JNI lifecycle implementation
is not used here. This application has a fresh bridge and UI, separate from
Stream Tube, and includes no Chromium or WebView component.

scripts/patch-native.py generates modified copies inside the CMake build
directory. It does not edit the submodules. Nine upstream files are patched:

- ByeDPI main.c: safe 64-bit group bit and cleared ipset pointer.
- ByeDPI extend.c: direct VpnService.protect integration, host-order port range
  comparison, saved-request length rather than capacity, and optional app-owned
  destination UDP443 suppression before every direct/desync send branch.
- ByeDPI proxy.c: app-owned loopback/dynamic port, observable listener readiness
  and a wake-fd stop event; process-wide SIGINT/SIGTERM handlers are not installed.
- ByeDPI desync.c: retain a short final send count and reject negative UDP fake offsets.
- ByeDPI error.h: respect the selected debug level rather than always log hosts.
- HEV hev-config.c: reset configuration between fully joined lifecycles.
- HEV hev-socks5-tunnel.c: safer partial cleanup, fatal TUN read reporting,
  cancellation checks in the TUN loop/yielder, stop-event priority, EINTR retry.
- HEV core hev-socks5-misc.c: observe stop/terminated-session state before and
  after cooperative yields or waits, including the active-transfer yield path.
- HEV hev-socks5-session-udp.c: stop checks in both UDP transfer loops.

The CMake build excludes upstream main/JNI entry points and the HEV shell-script
launcher. The replacement adapter rejects daemon and script configuration,
uses only the app's loopback SOCKS server, and owns its duplicated TUN descriptor.
Stop joins workers before releasing their state and JNI global references.

These changes have been compiled for Android ARM64. Compilation is not evidence
of on-device forwarding, restart correctness, throughput or effectiveness on
an ISP. No engine or network probe was run during this build task.
