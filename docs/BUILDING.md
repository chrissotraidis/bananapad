# Building BananaPad

Players don't need these steps: [PadMint](https://github.com/chrissotraidis/padmint) builds BananaPad for them (see [Get BananaPad](../README.md#get-bananapad)). This guide is for developers who build, test and package BananaPad from source.

## Requirements

Requirements currently include an Apple Silicon Mac, Xcode with the Metal Toolchain (`xcodebuild -downloadComponent MetalToolchain`), CMake, Ninja, Git, jq, Python 3.11+, Rust/Cargo, GNU `cpp-16`, Homebrew's `llvm@18` (it compiles the MIPS patches), and a legally obtained supported ROM. With Homebrew: `brew install cmake ninja jq python@3.12 rust gcc llvm@18 ripgrep`.

BananaPad accepts `.z64`, `.v64`, and `.n64` byte orders. The supported ROM normalizes to 32 MiB with SHA-1 `cf806ff2603640a748fca5026ded28802f1f4a50`. This fingerprint verifies compatibility; it is not a download hint.

Clone the repository:

```sh
git clone https://github.com/chrissotraidis/bananapad.git
cd bananapad
```

## One-command build

From a fresh BananaPad checkout, the complete pinned-source download, local ROM preparation, deterministic generation, hardened macOS build, Simulator build, universal unsigned iPhone/iPad device build, ROM-free local IPA, no-dynamic-code checks, and package audits have one entry point:

```sh
scripts/bootstrap-bananapad.sh \
  --rom /absolute/path/to/private-original.v64 \
  --target all
```

Use `--target prepare`, `macos`, `simulator`, or `device` for a smaller endpoint (`ios` remains an alias for `simulator`; mobile targets also build the shared hardened macOS support core). `device` also creates or reuses the audited local unsigned IPA. Bootstrap never boots or launches a Simulator. It records exact source, generated-input, product, macOS, Simulator, device-app, and IPA identities in ignored `generated/validation/bootstrap-last-run.json`.

The equivalent individual steps, useful for diagnosis, are:

```sh
scripts/check-prerequisites.sh
scripts/clone-sources.sh
scripts/verify-sources.sh
scripts/build-host-tools.sh
scripts/check-repo-safety.sh
scripts/prepare-rom.sh --rom /absolute/path/to/private-original.v64
scripts/decompress-rom.sh
scripts/generate-game.sh
scripts/generate-patches.sh
scripts/build-upstream-macos-baseline.sh
scripts/build-bananapad-static-macos.sh
scripts/build-bananapad-ios-simulator.sh --build
scripts/build-bananapad-ios-device.sh
```

The device command produces one ROM-free arm64 `iphoneos` app for both iPhone and iPad at `generated/build/bananapad-ios-device/Release/BananaPad.app`. It defaults to unsigned so clean builds do not depend on one developer account. The build and packaging gates verify the iPhoneOS platform, iOS 15 minimum, both device families, AOT-only executable, ROM exclusion, and archive contents.

With an Apple development account already configured in Xcode, build and install a local development copy using the exact team identifier and explicit device name/UDID:

```sh
BANANAPAD_DEVELOPMENT_TEAM=YOURTEAMID \
  scripts/build-bananapad-ios-device.sh
scripts/install-bananapad-ios-device.sh DEVICE-UDID --launch
scripts/preflight-bananapad-device-acceptance.sh DEVICE-UDID --install
```

The install script refuses an invalid signature and re-runs the ROM/package audit before using `devicectl`. It does not select a device implicitly and does not package a ROM; import the user's legally obtained ROM through BananaPad's three-dot menu after launch. The preflight command additionally binds the exact signed bundle, source/lock/patch identities, and explicitly resolved device into an ignored private receipt, then creates a complete per-device G12 worksheet. It never marks hands-on acceptance as passed automatically.

To create the first preview candidate, package the already-built device app into the deterministic, ROM-free release filename:

```sh
scripts/package-unsigned-ipa.sh
```

The packager audits the source app, strips any local development signature and provisioning profile from its staged copy, collects the pinned license set and installation guide, normalizes the archive, audits the resulting IPA, and writes the IPA plus checksum only under ignored `generated/packages/`. Uploading remains a separate exact-artifact release step.

To install and launch on the one booted iPhone or iPad Simulator, optionally installing a verified private ROM into that Simulator's app container:

```sh
BANANAPAD_ROM_PATH=/absolute/path/to/DonkeyKong64-US-1.0.z64 \
  scripts/build-bananapad-ios-simulator.sh --run
```

Never boot the phone and tablet Simulators together. If more than one device is available, set `BANANAPAD_SIMULATOR_UDID` to the single booted target. Installing over an existing app preserves its private ROM, save, and settings; use a new disposable Simulator or first make a recoverable app-container backup when a clean-state test is required.

To reinstall and rerun an already-built app without recompiling it, use `--smoke` with the same optional ROM and Simulator environment variables. A passing smoke waits through renderer/game initialization, writes an immutable ignored run receipt bound to the source-worktree and executable hashes under `generated/validation/ios-simulator-runs/`, and atomically refreshes the latest-run receipt. Candidate testing selects its exact immutable receipt, so a later smoke cannot overwrite its evidence.

The mobile execution-model audit follows that receipt to the exact last-passing Simulator artifact, so a staged/promoted upstream candidate is audited by default instead of an older build directory:

```sh
scripts/audit-mobile-execution-model.sh
```

All ROM-derived output stays ignored/private. Do not copy a ROM into a tracked path, run destructive cleanup, or put generated output under version control. The upstream baseline is a comparison artifact with desktop dynamic-code exceptions; it is not a BananaPad shipping build.

For upstream DK64Recompiled updates, see [upstream synchronization](UPSTREAM-SYNC.md#update-lane-overview).

## Project documentation

- [Product requirements](PRD.md)
- [Autonomous goal loop](GOAL-LOOP.md)
- [Current status](STATUS.md)
- [Engineering journal](JOURNAL.md)
- [Dependencies](DEPENDENCIES.md)
- [Archived upstream baseline contract](UPSTREAM-BASELINE.md)
- [G3 mobile execution-model validation](VALIDATION-G3-2026-08-31.md)
- [AOT game and patch model](AOT-AND-PATCHES.md)
- [Compressed overlays](OVERLAYS.md)
- [RSP and audio path](RSP.md)
- [Save and accessories](SAVE-AND-ACCESSORIES.md)
- [G2 hands-on comparison validation](G2-HANDS-ON.md)
- [Apple touch and Simulator validation](VALIDATION-APPLE-TOUCH-2026-09-01.md)
- [Physical iPhone/iPad acceptance checklist](DEVICE-ACCEPTANCE.md)
- [IPA installation guide](INSTALL_IPA.md)
- [Preview 3 release notes](RELEASE_NOTES-v0.1.0-preview.3.md)
- [Preview 2 release notes](RELEASE_NOTES-v0.1.0-preview.2.md)
- [Preview 1 release notes](RELEASE_NOTES-v0.1.0-preview.1.md)
- [Release readiness and PRD matrix](RELEASE-READINESS.md)
- [Upstream synchronization](UPSTREAM-SYNC.md)
- [New upstream candidate qualification](UPSTREAM-CANDIDATE-QUALIFICATION.md)
- [Source map and reference ownership](SOURCE-MAP.md)
- [Rights and publication state](RIGHTS-STATUS.md)
