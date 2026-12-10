# BananaPad

<p align="center">
  <img src="apple/app/Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png" width="128" height="128" alt="BananaPad app icon">
</p>

<p align="center">
  <img alt="iOS and iPadOS 15+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-15%2B-0A84FF?logo=apple">
  <img alt="RT64 on Metal" src="https://img.shields.io/badge/renderer-RT64%20on%20Metal-5E5CE6">
  <img alt="Statically recompiled game code" src="https://img.shields.io/badge/game%20code-static%20recompilation-FF9F0A">
  <img alt="Developer preview" src="https://img.shields.io/badge/status-developer%20preview-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build BananaPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the BananaPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Donkey Kong 64 on iPhone and iPad, running statically recompiled game code as native ARM64 with Metal rendering.**
BananaPad brings PaperPad-style touch controls with hold-to-lock Z, controller
support, saves and private ROM import to Donkey Kong 64. Supply your own
unmodified Donkey Kong 64 (US 1.0) ROM.

BananaPad is built around
[Donkey Kong 64: Recompiled](https://github.com/Rainchus/Donkey-Kong-64-Recompiled),
[N64Recomp](https://github.com/N64Recomp/N64Recomp),
[N64ModernRuntime](https://github.com/N64Recomp/N64ModernRuntime) and
[RT64](https://github.com/rt64/rt64). It keeps the upstream game's
static-recompilation behavior and replaces its desktop-only Apple layer with an
ahead-of-time native shell modeled on
[PaperPad](https://github.com/chrissotraidis/paperpad). It needs no JIT and
runs no downloaded code. It plays only Donkey Kong 64. This repository contains
integration source, patches, scripts, tests and documentation. It contains no
ROM, extracted Nintendo or Rare assets, generated game code or saves. See the
[rights and publication status](docs/RIGHTS-STATUS.md).

> [!NOTE]
> **AI disclosure:** BananaPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns BananaPad's workflow, not the authorship of its upstream projects.

<a id="get-started"></a>
## Get BananaPad

Releases publish no playable app, because BananaPad contains code translated
from the game. [PadMint](https://github.com/chrissotraidis/padmint) makes your
own copy from your own ROM.

You need an Apple Silicon Mac with Xcode, [Homebrew](https://brew.sh), your own
Donkey Kong 64 (US 1.0) ROM as `.z64`, `.v64` or `.n64`, and AltStore Classic,
SideStore or Sideloadly. Once, in Terminal:

```sh
brew install cmake ninja jq python@3.12 rust gcc llvm@18 ripgrep
xcodebuild -downloadComponent MetalToolchain
```

1. Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest),
   unzip it and double-click `PadMint.command`.
2. Choose BananaPad and pick your ROM. PadMint builds BananaPad from this
   repository's latest release and saves an unsigned IPA in your Downloads
   folder.
3. Install the IPA with your sideloading tool. Open BananaPad, tap **Choose
   ROM** and select the same ROM in Files. BananaPad checks the exact revision
   and keeps a private copy.

The IPA contains code translated from your ROM. Keep it for yourself and never
share it.

**Updating:** install the new copy over the old one with the same tool and
Apple ID, and your saves stay. Switching signing tools, accounts or bundle
identifiers can create a separate app container, so back up important saves
before changing that setup.

**No Mac? Build it on a Windows PC (experimental).** PadMint 0.5.27 or newer
builds BananaPad for iPhone or iPad on Windows 11 (x64 or ARM64) from your own
ROM. Install Visual Studio 2022 Build Tools with **Desktop development with
C++**, then choose BananaPad in PadMint. PadMint downloads the game-free
BananaPad app from the release and adds the game code it builds from your file
on your PC. Nothing of yours is uploaded. Builds pass on Windows 11 ARM64, but a
Windows-built copy hasn't been played on a device yet. GitHub's Mac can't build
BananaPad, because that would mean uploading your game file. See the
[Windows module](docs/WINDOWS_MODULE.md).

**On Linux (experimental).** PadMint 0.5.34 or newer builds BananaPad for iPhone or iPad on Linux (x64 or ARM64) the same way, from your own Donkey Kong 64 (US) ROM. Install a C++ compiler first (`sudo apt install build-essential`, or `sudo dnf install gcc-c++`); PadMint checks for it, and for the libxml2 library its linker needs, before downloading anything. On 8 November PadMint 0.5.34 built it from the v0.3.0 release on Debian 12 ARM64 (282 s) and x86-64 (95 s, under Rosetta), in clean containers on a Mac; a Linux-built copy has not yet been played on a device. Installing the IPA still needs a Windows PC or Mac, because Sideloadly has no Linux version.

Controls, settings, ROM management and diagnostics are covered in the
[player guide](docs/PLAYER-GUIDE.md).

## Current status

BananaPad 0.3.2 is the current release. It makes the game come up the right way
up and fill the screen when an iPad shows BananaPad on a TV or monitor. In
November 2026 a build from that commit was installed over the previous build on
an iPad Pro connected to a 1280×720 TV, with saves kept, and played with a
controller. 0.3.1 added **Settings → Auto-hide Touch Controls with Controller**
and a **Show Touch Controls** menu action.

- **iPad:** the signed app installs in place, launches and renders DK64 with
  the touch overlay on a physical iPad.
- **iPhone and iPad Simulators:** touch play created Game 1, reached gameplay,
  wrote a save and restored it after relaunch.
- **Mac:** a development build runs DK64, accepts input and reloads a save.
  PadMint doesn't make a Mac app.

Still open: controller reconnect, lifecycle, memory and audio-interruption
behavior, broader hands-on device checks, a reported audio pop on an iPhone 15
Pro Max, and qualification of DK64Recompiled 1.0.2. There is no App Store or
TestFlight build.

See [known issues](docs/KNOWN-ISSUES.md), [project status](docs/STATUS.md), the
[device acceptance checklist](docs/DEVICE-ACCEPTANCE.md) and
[release readiness](docs/RELEASE-READINESS.md).

## Frequently asked questions

<details>
<summary><strong>Does BananaPad include Donkey Kong 64?</strong></summary>

No. You must supply your own legally obtained, unmodified Donkey Kong 64 (US
1.0) ROM. BananaPad never downloads game data and rejects unsupported revisions.
The supported ROM normalizes to 32 MiB with SHA-1
`cf806ff2603640a748fca5026ded28802f1f4a50`. Japan, PAL, kiosk, modified and
randomized ROMs are not supported.

</details>

<details>
<summary><strong>Can I download a playable IPA?</strong></summary>

No. The app contains code translated from the game, so everyone builds their own
with PadMint. The `ios-shell.ipa` on the release page has no game code and is
only what PadMint uses on Windows. See [Get BananaPad](#get-started).

</details>

<details>
<summary><strong>Does the game actually run on iPhone and iPad?</strong></summary>

Yes. In both iPhone and iPad Simulators the native Metal build reached gameplay
through touch, wrote a save, relaunched and restored it. The signed app also
installs, launches and renders DK64 with the touch overlay on a physical iPad.
Broader hands-on hardware checks are still open.

</details>

<details>
<summary><strong>How does Z lock work?</strong></summary>

Hold the on-screen Z button for 0.75 seconds to lock it. Once locked, hold Z for
0.35 seconds to release it. The feature is on by default. Turn off **Hold Z to
Lock** in **••• → Settings** for ordinary momentary Z. Opening native UI,
backgrounding the app, connecting a controller or turning the feature off clears
an active lock.

</details>

<details>
<summary><strong>Does it support controllers?</strong></summary>

Yes. A controller with a left stick plus A, B and Start can play as Player 1 and
hides the touch controls, and the ••• menu stays available. With an Xbox-style
controller, A jumps, X attacks, Menu pauses, the left trigger is Z and the right
stick drives the C-buttons. See the
[controller layout](docs/PLAYER-GUIDE.md#xbox-style-controller-layout).

</details>

<details>
<summary><strong>What changed for iOS audio popping?</strong></summary>

Preview 2 corrected an audio-queue timing calculation that mixed DK64's
22.05 kHz input rate with iOS's 48 kHz output rate, which could drop samples.
The queue now uses the actual output format and records diagnostics for
starvation and dropped samples. Listening on a physical iPhone is still the
final check for the reported pop.

</details>

<details>
<summary><strong>How are future DK64Recompiled updates handled?</strong></summary>

`scripts/manage-upstream.sh evaluate-latest` stages a new upstream version in
isolation, reapplies BananaPad's patch series, regenerates game inputs, builds
and audits it, and refuses promotion until the affected gameplay is qualified.
The last known-good product stays untouched. See
[upstream synchronization](docs/UPSTREAM-SYNC.md).

</details>

## Report a problem

Right after reproducing a problem, open **••• → Share Diagnostics & Logs…**.
The report never contains ROM or save contents, but runtime text isn't
guaranteed to be anonymous, so review it before sharing. Then
[open an issue](https://github.com/chrissotraidis/bananapad/issues) with the
BananaPad version, device and OS, exact steps, expected and observed behavior,
and a screenshot for visual problems.

Never attach ROMs, extracted assets, generated game code, saves, signing files,
credentials or private device data.

## Build and contribute

Development uses an Apple Silicon Mac with Xcode and the Metal Toolchain, CMake,
Ninja, Git, jq, Python 3.11+, Rust, GNU `cpp-16` and Homebrew's `llvm@18`. From a
fresh checkout, one command fetches pinned sources, prepares your ROM, generates
code and builds and audits every target:

```sh
scripts/bootstrap-bananapad.sh \
  --rom /absolute/path/to/private-original.v64 \
  --target all
```

All ROM-derived output stays in ignored folders.

[Build instructions](docs/BUILDING.md) · [Upstream synchronization](docs/UPSTREAM-SYNC.md) ·
[Source map and architecture](docs/SOURCE-MAP.md) · [Input](docs/INPUT.md) ·
[Product requirements](docs/PRD.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for BananaPad and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup, building with PadMint and installing, share how it
runs on your device, and hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/bananapad/issues)
with your device, its OS version and the steps that led to it.

## License

BananaPad's GPL text is provided in [COPYING](COPYING). Upstream and third-party
components retain their respective licenses and notices, which the release
packager collects from the exact pinned source graph. Source-license compliance,
ROM exclusion, and a ROM-free package do not automatically grant
translated-binary distribution rights.

## Legal

BananaPad is an unofficial, fan-made project. It is not affiliated with,
endorsed by, or sponsored by Nintendo. Donkey Kong 64 and related names and
marks are trademarks of Nintendo (and their respective owners). This repository
contains no game data, ROMs, or extracted assets. To use it, you need your own
legally obtained copy of the game, and you build it yourself on your own
machine. Please don't share game files or builds made from them.

BananaPad is an independent, unofficial project and is not affiliated with or endorsed by Nintendo, Rare, Microsoft, or any upstream project. Donkey Kong 64 and related names, characters, copyrights, and trademarks belong to their respective owners. Users must supply their own legally obtained supported ROM.
