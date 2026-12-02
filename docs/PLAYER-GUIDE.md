# BananaPad player guide

First launch, controls, settings, the supported ROM and diagnostics, in detail. Start with the [README](../README.md) to get BananaPad.

## First launch

BananaPad never downloads game data and no app or IPA produced by this repository contains a ROM.

1. Launch BananaPad on iPhone, iPad, or the Simulator.
2. Choose **Choose ROM** from the native setup screen.
3. Select your own supported DK64 dump in Files.
4. Wait for exact-revision validation and private byte-order normalization.
5. Start with the on-screen **Start** button or a connected input device.

Open the persistent **•••** menu, then **Settings → Manage Game ROM**, to replace or remove the private runtime copy. Replacement is validated before it becomes active. Removal requires a second confirmation and preserves saves and settings.

## Touch controls and three-dot menu

BananaPad preserves PaperPad's iOS touch/menu/settings structure, with visible product labels and DK64-specific behavior adapted for BananaPad. That includes the persistent `•••` utility control, independent-finger N64 overlay, separate phone/tablet layouts, layout editing, controller auto-hide/handoff, modal input clearing, native volume/render/aspect/touch settings, diagnostics sharing, and ROM management. BananaPad's native SDL controller adapter forwards attach/detach state into that PaperPad-derived overlay, so a real controller can own P1 and hide gameplay touch targets without hiding the menu. The source relationship and BananaPad extensions are executable regression gates (see [input evidence](INPUT.md#touch-controller-and-branding-evidence)):

- **Menu:** the persistent `•••` button opens settings, diagnostics, and ROM actions even when gameplay controls are hidden.
- **Touch controls:** analog stick, D-pad, A, B, Z, C-buttons, L, R, and Start support independent fingers and held-button chords. Hold Z for 0.75 seconds to lock it; when locked, hold it for 0.35 seconds to release it.
- **Layouts:** iPhone and iPad positions persist independently; edit, link/unlink clusters, reset, scale, and opacity controls come from PaperPad.
- **Display:** Auto or fixed 1x–4x internal resolution plus Original and Fill Screen framing.
- **Input ownership:** a physical controller can own P1 and hide gameplay touch targets while leaving the utility menu available.
- **Safety:** menu, picker, alert, share sheet, lifecycle, controller, orientation, ROM, and runtime boundaries clear held input and any active Z lock.

## Xbox-style controller layout

| Control | DK64 action |
|---|---|
| A | N64 A: jump and menu select |
| X | N64 B: attack/action |
| Menu | N64 Start: pause |
| Left trigger | N64 Z: crouch and move combinations |
| Left/right bumper | N64 L/R |
| Left stick / D-pad | Movement / N64 D-pad |
| Right stick | N64 C-buttons and camera directions |

## What works

| Area | Current implementation |
|---|---|
| Native code | Static arm64 DK64 game, patch, overlay, and RSP code on Apple targets; no JIT or downloaded executable code |
| Rendering | RT64 presentation through Metal with Retina drawable sizing and original/fill framing |
| Game setup | Native three-byte-order ROM selection, exact US 1.0 validation, atomic replacement, removal, and private storage |
| Touch | PaperPad-derived N64 overlay, multi-touch, 0.75-second Z lock with faster 0.35-second release, phone/tablet layouts, editing, reset, opacity, and persistent three-dot menu |
| Input | macOS keyboard/controller bridge plus iOS touch and SDL physical-controller ownership paths |
| Saves | 2,048-byte EEPROM creation/reload plus CRC-checked, slot-preserving private capture-save import tooling; no saves are distributed |
| Lifecycle | Held-input clearing, native-UI suppression, neutral rearm, repeated foreground return, and both landscape orientations |
| Packaging | ROM-free macOS, Simulator, universal iPhoneOS app, unsigned IPA, AOT, Mach-O, privacy, and package audits |
| Updates | Isolated DK64Recompiled staging, patch replay, deterministic regeneration, impact gates, promotion, and recoverable rollback |

## Supported game

| Game | Revision | Status |
|---|---|---|
| **Donkey Kong 64** | US / NTSC-U 1.0 | Supported input for private builds and runtime import |
| Donkey Kong 64 | Japan, PAL, kiosk, modified, or randomized ROMs | Not supported by the current configuration |
| Other Nintendo 64 games | Any | Not supported; BananaPad is not a general emulator |

## Diagnostics and bug reports

Open **••• → Share Diagnostics & Logs…** immediately after reproducing a problem. The bounded report includes app/build, system, screen, settings, renderer, and current/previous runtime-log context. It records only whether compatible game data is present—never ROM or save contents—and redacts known app-container, home, and temporary paths.

Review every report before sharing it: arbitrary runtime text is not guaranteed to be anonymous. Include the BananaPad revision, device and OS, exact reproduction steps, expected and observed behavior, and a screenshot for visual defects. Never attach ROMs, extracted assets, generated playable code, saves, signing files, credentials, or private device data.

Developers preparing a physical-device acceptance pass can follow [Building BananaPad](BUILDING.md#one-command-build) and the [device acceptance checklist](DEVICE-ACCEPTANCE.md).
