# iosef

A Swift CLI and [MCP server](https://modelcontextprotocol.io/) for interacting with the iOS Simulator that's optimized for agentic usage. Tap, swipe, pinch, type, screenshot, and read the accessibility tree, with a consistent coordinate space and simplified commands.

```
iosef start --local --device "X"   →  creates/boots simulator, saves state to .iosef/state.json
iosef tap / type / view            →  reads state.json, performs action, exits
iosef mcp                          →  long-running MCP server (stdio), same capabilities
iosef stop                         →  shuts down simulator, deletes device, cleans up state
```

Each CLI invocation is a short-lived process. The simulator runs independently and persists between commands.

## Installation

This Swift tool can be installed directly [from PyPI](https://pypi.org/project/iosef/) using `pip` or `uv`.

You can run it without installing it first using `uvx`:

```bash
uvx iosef --help
```

Or install it, then run `iosef --help`:

```bash
uv tool install iosef
# or
pip install iosef
```

You can also build from source:

```bash
swift build -c release
# or
./scripts/build.sh   # builds + installs to ~/.local/bin/iosef
```

Building from source requires Swift 6.1+, macOS 13+, and Xcode with an iOS simulator runtime installed.

## Usage

### Start/stop the simulator

```bash
iosef start --local --device "my-sim"     # Create + boot simulator, local session
iosef start --device "iPhone 16 Pro" --device-type "iPhone 16 Pro" --runtime "iOS 18.4"
iosef connect "iPhone 16" --local         # Associate with an existing simulator
iosef status                              # Show simulator name, UDID, state, session info
iosef status --json                       # Machine-readable output
iosef stop                                # Shut down, delete device, remove session
```

### Inspect the UI

```bash
iosef describe                            # Dump the full accessibility tree
iosef describe --depth 2                  # Limit tree depth
iosef describe --json | jq '.. | objects | select(.role == "button")'

iosef describe --x 200 --y 400           # What's at this coordinate?
iosef describe --x 200 --y 400 --json | jq '.content[0].text'

iosef view                                # Screenshot to temp file (prints path)
iosef view --output /tmp/screen.png       # Screenshot to specific file
iosef view --output /tmp/screen.jpg --type jpeg
```

### Interact

```bash
iosef tap --name "Sign In"                    # Find element + tap (preferred)
iosef tap --role AXButton --name "Submit"
iosef tap --name "Menu" --duration 0.5        # Long-press by selector

iosef tap --x 200 --y 400                    # Tap at coordinates
iosef tap --x 100 --y 300 --duration 0.5     # Long-press at coordinates

iosef type --text "Hello World"               # Type into the focused field
iosef type --name "Search" --text "query"     # Find + tap + type in one step
iosef type --role AXTextField --text "hello"

iosef swipe --x-start 200 --y-start 600 --x-end 200 --y-end 200
iosef swipe --x-start 200 --y-start 600 --x-end 200 --y-end 200 --duration 0.3

iosef pinch --name "Map" --scale 2.0           # Zoom in about an element's center
iosef pinch --x 200 --y 400 --scale 0.5        # Zoom out about a point
iosef rotate --name "Photo" --degrees 90       # Clockwise; negative is counterclockwise
```

### Selector commands

Search and query by `--role`, `--name`, and `--identifier`. Multiple criteria combine with AND logic.

```bash
iosef find --role AXButton                    # All buttons
iosef find --name "Sign In"                   # Elements matching label (substring, case-insensitive)
iosef find --role AXStaticText --name "count"  # Combine selectors

iosef exists --name "Sign In"                 # Prints "true"/"false", exit 0/1
iosef count --role AXButton                   # How many buttons?
iosef text --name "Tap count"                 # Extract text content from first match

iosef wait --name "Welcome"                   # Poll until element appears (default 10s)
iosef wait --role AXButton --name "Continue" --timeout 5
```

### App management

```bash
iosef install_app --app-path /path/to/MyApp.app   # Install .app or .ipa bundle
iosef launch_app --bundle-id com.apple.mobilesafari
iosef launch_app --bundle-id com.example.myapp --terminate-running
```

### Logging

```bash
iosef log_show --process SpringBoard --last 5s
iosef log_show --predicate 'subsystem == "com.apple.UIKit"' --last 3s
iosef log_show --level debug --last 1m

iosef log_stream --process SpringBoard --duration 3
iosef log_stream --predicate 'process == "MyApp"' --duration 10
```

### MCP server

```bash
iosef mcp    # Start MCP server on stdio
```

Every CLI subcommand is also available as an MCP tool (the visionOS-only `look` and `recenter` need `IOSEF_VISIONOS=1`). Configure in your MCP client:

```json
{
  "mcpServers": {
    "iosef": {
      "command": "iosef",
      "args": ["mcp"]
    }
  }
}
```

## Coordinate system

All commands use iOS points. Screenshots are coordinate-aligned: 1 pixel = 1 iOS point.

The accessibility tree reports positions as `(center±half-size)` — the center value is the tap target. For example, an element at `(195±39, 420±22)` has its center at (195, 420) and spans from x=156 to x=234 and y=398 to y=442. Use the center values directly with `tap --x 195 --y 420`.

This means visual agents can tap exactly where they see elements in screenshots, with no coordinate translation layer.

## visionOS

iosef drives the visionOS (Apple Vision Pro) simulator too. visionOS drops ordinary touches and only responds to indirect input, so on an xrOS device `tap`, `swipe` and `touch` become **gaze + pinch**: the eyes look through the screen point and the right hand pinches. Drags hold the pinch and move the hand, which is how visionOS moves things. This works in windows, volumes, and immersive spaces, including tapping and dragging RealityKit entities.

```bash
iosef tap --identifier grid_1_3                             # look at an element and pinch
iosef tap --role AXButton --name "Volume cube"              # RealityKit entities too
iosef text --identifier last_tap_label                      # read a label
iosef swipe --x-start 1097 --y-start 618 --x-end 1217 --y-end 618   # pinch-drag something 120pt right
iosef type --text "hello"                                   # into the focused text field
iosef look --yaw 90                                         # turn to face the right-hand wall
iosef look --pitch -30 --z -0.5                             # step forward and look down
iosef look                                                  # straight ahead from the default seat again
iosef recenter                                              # bring windows in front of you (Digital Crown hold)
```

`look` moves the viewer's head: `--yaw` turns right, `--pitch` looks up (degrees), and `--x/--y/--z` move it (metres; `-z` is forward), all relative to the default seat. The pose is absolute and is remembered per device until the simulator reboots, so later taps aim from wherever the head now is. Windows stay put in the room when you look away; `recenter` brings them back in front.

The accessibility tree works on visionOS: `describe`, `describe --x/--y` and the selector commands (`tap`, `type`, `text`, `find`, `exists`, `count`, `wait`) see every visible scene's elements, grouped by scene (each window, volume, immersive space and system HUD), including the window chrome (Close, Share, App Placement Bar). Frames are where the element appears on screen: iosef reads each element's 3D placement from its accessibility automation properties, places its scene in the world, and projects it from the current head pose through the same camera that gaze uses, so frames follow windows and volumes as they move, tilt and recede, and as you `look` around.

Limitations:

- Moving the camera outside iosef (e.g. with Device Hub's camera tools) isn't tracked, so taps aim from where iosef last put the head. `iosef look` puts it somewhere known again.
- RealityKit entities appear only if they have an `AccessibilityComponent` (with `isAccessibilityElement` set). They have labels but no identifiers, so select them by `--name` (with `--role AXButton` to skip text that mentions the same words).
- Elements out of view (behind you, or off screen) are listed with no frame.
- Right after an app launches, SurfBoard takes a few seconds to expose its scenes; use `wait` rather than a one-shot `describe`.
- Reading the tree costs about a second per call, and the first call in a while builds a small helper with Xcode's visionOS simulator SDK (cached in `~/Library/Caches/iosef`).
- Screen points map to gaze through a 90° horizontal field-of-view camera at the head, calibrated on the Apple Vision Pro (4K) simulator. Set `IOSEF_GAZE_HFOV_DEGREES` (and `IOSEF_GAZE_DRAG_GAIN` for drags) to re-calibrate for a different simulator camera.
- Two-finger gestures aren't supported yet.

How it works: the touches are sent as Indigo "Paloma collection" messages (a selection ray plus both hands' poses and pinch state) to the guest's manipulator HID service, which the visionOS simulator turns into the same natural-input events the headset produces. Head moves are Indigo "Paloma pose" messages to its pose service, and recentering is a held AC Home (Digital Crown) button. See `Sources/SimulatorKit/Input/GazePinchTransport.swift` and `HeadPose.swift` for the wire formats.

For accessibility, the frontmost "app" on visionOS is SurfBoard, the system shell, whose children are empty placeholders, one per scene. iosef asks each placeholder for its scene's elements instead, reads every element's `AXAutomationSystemProperties` (its scene, its transform from the scene's root, its bounding box in meters), and gets each scene's world transform and the head pose from RealitySystemSupport, via a small program it runs inside the simulator. See `Sources/SimulatorKit/Accessibility/VisionOSSpatial.swift`.

`VisionTestApp` is the playground, and `scripts/test-visionos.py` runs the end-to-end gauntlet against it, finding every target by selector.

## Directory-scoped sessions

By default, iosef stores state globally in `~/.iosef/`. You can instead create a session scoped to the current directory with `--local`:

```bash
iosef start --local --device "my-sim"   # State stored in ./.iosef/state.json
iosef tap --name "Sign In"              # Auto-detects local session
iosef stop                              # Cleans up local session
```

**Auto-detection:** When neither `--local` nor `--global` is specified, iosef checks for `./.iosef/state.json` in the current directory. If found, it uses the local session; otherwise it falls back to the global `~/.iosef/` session.

```bash
# Force global even when a local session exists
iosef --global tap --x 200 --y 400

# Force local
iosef --local status
```

**Device resolution** (when `--device` is omitted):

1. `state.json` device field (local session, then global)
2. VCS root directory name (git or jj)
3. Any booted simulator

Add `.iosef/` to your `.gitignore` to keep session state out of version control. The `skills/ios-simulator-interaction/` directory contains a workflow guide for Claude Code users.

## Exit codes

| Exit code | Meaning |
|---|---|
| `0` | Success |
| `1` | Check failed (`exists` returned false) or tool error |
| `2` | Bad arguments or usage error |

This makes it easy to distinguish "the check didn't pass" from "the command couldn't run" in scripts.

## Shell scripting examples

```bash
#!/bin/bash
set -euo pipefail

FAIL=0

check() {
    if ! "$@"; then
        echo "FAIL: $*"
        FAIL=1
    fi
}

# Boot and launch
iosef start --local --device "test-sim"
iosef install_app --app-path ./build/MyApp.app
iosef launch_app --bundle-id com.example.myapp

# Wait for the app to load
iosef wait --name "Welcome" --timeout 15

# Log in
iosef type --name "Email" --text "user@example.com"
iosef type --name "Password" --text "hunter2"
iosef tap --name "Sign In"

# Verify we landed on the dashboard
iosef wait --name "Dashboard" --timeout 10
check iosef exists --name "Dashboard"
check iosef exists --role AXButton --name "Settings"

# Take a screenshot for the record
iosef view --output /tmp/dashboard.png

iosef stop

if [ "$FAIL" -ne 0 ]; then
    echo "Some checks failed"
    exit 1
fi
echo "All checks passed"
```

## Configuration

| Environment Variable | Default | Description |
|---|---|---|
| `IOSEF_DEFAULT_OUTPUT_DIR` | `~/Downloads` | Default directory for screenshots |
| `IOSEF_TIMEOUT` | — | Override default timeout (seconds) |
| `IOSEF_FILTERED_TOOLS` | (none) | Comma-separated MCP tool names to hide |
| `IOSEF_VISIONOS` | (unset) | Set to `1` to list the visionOS-only MCP tools (`look`, `recenter`), which are hidden by default to save agent context |
| `IOSEF_AXP_DUMP` | (unset) | Log raw AXP request/response traffic to stderr (debugging) |
| `IOSEF_HID_TRANSPORT` | (auto) | Set to `indigo` to force the legacy HID path instead of `dtuhidd` on Xcode 27+ (debugging) |
| `DEVELOPER_DIR` | `xcode-select -p` | Xcode to use, e.g. `/Applications/Xcode-beta.app` (see below) |

### Using a different Xcode

iosef loads Xcode's private simulator frameworks, and picks the Xcode the same way `xcrun` does: the `DEVELOPER_DIR` environment variable if set, otherwise the `xcode-select` selection, otherwise `/Applications/Xcode.app`. Either a bundle path or its `Contents/Developer` directory works:

```bash
DEVELOPER_DIR=/Applications/Xcode-beta.app iosef start
iosef status   # the "Xcode:" line (developer_dir in --json) shows which one is in use
```

For the MCP server, set `DEVELOPER_DIR` in the server's `env` config. Child `xcrun simctl` processes are pinned to the same Xcode.

State is stored in `~/.iosef/state.json` (global) or `./.iosef/state.json` (local). See [Directory-scoped sessions](#directory-scoped-sessions).

## Commands reference

| Command | Arguments | Description |
|---|---|---|
| `start` | `[--device N] [--device-type T] [--runtime R] [--local\|--global]` | Create/boot simulator, set up session |
| `stop` | | Shut down, delete simulator, remove session |
| `connect` | `<name-or-udid> [--local\|--global]` | Associate with an existing simulator |
| `status` | | Show simulator and session status |
| `install_app` | `--app-path <path>` | Install .app or .ipa bundle |
| `launch_app` | `--bundle-id <id> [--terminate-running]` | Launch app by bundle identifier |
| `describe` | `[--depth N] [--x X --y Y]` | Describe accessibility tree or element at point |
| `view` | `[--output <path>] [--type png\|jpeg\|tiff\|bmp\|gif]` | Capture screenshot |
| `tap` | `[--role R] [--name N] [--identifier I] [--x X --y Y] [--duration S]` | Tap by selector or at coordinates |
| `type` | `--text <text> [--role R] [--name N] [--identifier I]` | Type text; with selectors: find + tap + type |
| `swipe` | `--x-start X --y-start Y --x-end X --y-end Y [--delta N] [--duration S]` | Swipe between two points |
| `pinch` | `--scale F [--role R] [--name N] [--identifier I] [--x X --y Y] [--radius P] [--duration S]` | Two-finger pinch; scale >1 zooms in, <1 zooms out |
| `rotate` | `--degrees D [--role R] [--name N] [--identifier I] [--x X --y Y] [--radius P] [--duration S]` | Two-finger rotate; positive is clockwise |
| `touch` | `--fingers <json> [--duration S]` | Play raw one- or two-finger paths |
| `look` | `[--yaw D] [--pitch D] [--x M] [--y M] [--z M]` | visionOS: move the viewer's head (no options: default view) |
| `recenter` | | visionOS: bring windows back in front of the viewer |
| `find` | `[--role R] [--name N] [--identifier I]` | Find elements by selector |
| `exists` | `[--role R] [--name N] [--identifier I]` | Check if element exists (exit 1 if not) |
| `count` | `[--role R] [--name N] [--identifier I]` | Count matching elements |
| `text` | `[--role R] [--name N] [--identifier I]` | Extract text from first match |
| `wait` | `[--role R] [--name N] [--identifier I] [--timeout S]` | Wait for element to appear |
| `log_show` | `[--last T] [--process P\|--predicate P] [--style S] [--level L]` | Show recent log entries |
| `log_stream` | `[--duration S] [--process P\|--predicate P] [--style S] [--level L]` | Stream live log entries |
| `mcp` | | Start MCP server (stdio transport) |

### Global flags

| Flag | Description |
|---|---|
| `--device <name-or-udid>` | Target simulator (auto-detected if omitted) |
| `--local` | Use directory-scoped session (`./.iosef/`) |
| `--global` | Use global session (`~/.iosef/`) |
| `--verbose` | Enable diagnostic logging to stderr |
| `--json` | Output results as JSON |
| `--version` | Print version and exit |
| `-h`, `--help` | Show help |

## Acknowledgments

This project draws inspiration from:

- [facebook/idb](https://github.com/facebook/idb) — Meta's iOS simulator CLI, where most of the simulator implementation ideas came from. In comparison, iosef trades off performance for a simpler interface (scaling screenshots to match iOS point space; targeting taps via accessibility labels) and deployment model (no companion process).
- [simonw/rodney](https://github.com/simonw/rodney) — Simon Willison's Chrome interaction CLI, where most of the interface ideas came from (subcommand names, session model, documentation structure). Iosef is arguably just "rodney, but for iOS".
- [joshuayoes/ios-simulator-mcp](https://github.com/joshuayoes/ios-simulator-mcp) — the original iOS Simulator MCP server. Got me interested in this space — iosef actually started out as an attempt to port this to swift for performance. Modern agents have a better time using CLI tools, though, leading to a shift in focus.
- [ldomaradzki/xctree](https://github.com/ldomaradzki/xctree) — another useful reference for working with the simulator's accessibility tree.

## License

MIT — see [LICENSE](LICENSE) for details.
