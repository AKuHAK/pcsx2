# Agent Guidelines for PCSX2 (Personal Fork)

A file for [guiding AI coding agents](https://agents.md/).

## Project Overview

PCSX2 is a free and open-source PlayStation 2 emulator. It recreates the PS2's
hardware in software using interpreters, dynamic recompilers, and a virtual
machine that manages the console's hardware state and memory. The project aims
for high compatibility and performance while providing desktop features such
as save states, controller configuration, graphical enhancements, debugging,
recording, and per-game settings.

This repository is a **personal fork** used for local experiments, custom
features, and reverse-engineering workflows. AI agents are explicitly authorized
to write, refactor, and generate full code implementations here.

PCSX2 is primarily written in C and C++ and uses CMake. The desktop interface
is built with Qt. Supported desktop platforms are Windows, Linux, and macOS;
platform-specific code and graphics backends should remain guarded.

Emulation changes can have subtle timing, compatibility, and performance
effects. Preserve existing behavior outside the intended fix, avoid unnecessary
refactors when changing hardware emulation unless requested, and add or update
focused tests where practical. Do not commit copyrighted BIOS files, game
images, keys, or other proprietary console or game data.

### Project Structure

- `pcsx2/` - Emulator core, including the EE, IOP, VUs, GS, SPU2, input,
  storage, networking, and hardware device implementations.
- `pcsx2-qt/` - Qt desktop frontend, settings dialogs, debugger, game list,
  translations, and UI resources.
- `common/` - Shared utilities and platform abstraction used throughout the
  project.
- `pcsx2-gsrunner/` - Standalone GS dump runner used for graphics testing and
  debugging.
- `tests/ctest/` - Unit tests.
- `3rdparty/` - Vendored third-party dependencies. Avoid modifying these unless
  the task specifically requires updating or patching a dependency.
- `cmake/` and `CMakeLists.txt` - Build configuration, dependency discovery,
  and platform/compiler options.
- `bin/` - Runtime resources and files copied into packaged or development
  builds.
- `tools/` and `updater/` - Auxiliary developer tools and the updater.

## Building and Formatting

Follow the official [PCSX2 build guide](https://pcsx2.net/docs/advanced/building/)
and install the dependencies for your platform before building. Always use an
out-of-tree build when configuring with CMake.

### Windows

Install Visual Studio 2022 17.10 or later with the **Desktop development with
C++** workload, including the v143 MSVC and ATL tools and a Windows 10 or 11 SDK.

Extract the Windows dependency package into the repository root to create a
`deps/` directory. Open `PCSX2_qt.slnx` and set `pcsx2-qt` as the startup project.

For Visual Studio 17.10 through 17.12, enable
**Tools > Options > Environment > Preview Features > Use Solution File
Persistence Model**. This option is enabled by default in 17.13 and later.

### Linux

Build the dependencies using the same script as the Linux CI release builds:

```sh
.github/workflows/scripts/linux/build-dependencies-qt.sh deps
## Video Capture from the Command Line (fork)
Codec, container settings and resolution come from `PCSX2.ini`
(`[EmuCore/GS]` `EnableVideoCapture`, `VideoCaptureCodec`, ...); the muxer is
chosen by the file extension. Capture starts only once the guest has set a
video mode. The video uses emulated frame timing, so it is shorter than the
wall-clock time when emulation runs below full speed.

- `-capture <file>`: start recording when the VM starts.
- `-capture-seconds <n>`: stop after `n` wall-clock seconds; with `-batch` or
  `-nogui` PCSX2 also shuts down the VM and exits, which finalizes the file.
  Example: `PCSX2 -batch -bios -capture out.mp4 -capture-seconds 30`.
- PINE extensions (fork only, socket `$TMPDIR/pcsx2.sock`):
  `0x80` start (argument: NUL-terminated path; empty uses the default name in
  `videos/`), `0x81` stop, `0x82` status (u32, 1 while capturing). Start fails
  when no VM runs or no video mode is set yet. Client:
  `server/tools/pine_capture.py start|stop|status|record <file> <seconds>`.
