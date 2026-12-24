# blood-test

A simple desktop Pong game written in [Blood](https://github.com/anomalyco/blood), using the
native `pkg/ui` toolkit and canvas renderer.

## Project layout

```text
pong/
  main.blood        game logic, rendering, keyboard controls
  main_tests.blood  tests for physics, scoring, and input bindings
  package.blood     Blood package manifest (depends on `ui`)
  package.lock      pinned package lockfile
```

## Prerequisites

- Blood 0.0.22 or newer (`blood --version`)
- Clang 16+, a Vulkan driver, and the Linux desktop development headers for Wayland, XCB,
  xkbcommon, FreeType, HarfBuzz, and Fontconfig
- wgpu-native v29 for the `ui` GPU backend

This machine already has Blood and wgpu-native installed under:

- `~/.blood/bin/blood`
- `~/.local/wgpu-native`
- `~/.local/wgpu-native/bin/wgpu-cc` (Clang wrapper for the `ui` backend)

## Run

```sh
cd pong
BLOOD_CC="$HOME/.local/wgpu-native/bin/wgpu-cc" blood run
```

Or run the previously built binary:

```sh
./pong/pong
```

## Test

```sh
cd pong
BLOOD_CC="$HOME/.local/wgpu-native/bin/wgpu-cc" blood test
```

## Controls

| Key | Action |
|---|---|
| `Up` / `Down` or `W` / `S` | Move the player paddle |
| `Space` or `P` | Start / pause |
| `R` | Restart the match |

First player to reach 7 points wins. The AI controls the right paddle.

## Notes

- The `BLOOD_CC` wrapper is needed for external `ui` packages on this setup: it points Clang at
  the unpacked wgpu-native v29 headers/library and allows the ELF `.deplibs` inline assembly the
  `ui` package uses.
- Blood is pre-alpha; the compiler and package APIs may change without backward compatibility.
