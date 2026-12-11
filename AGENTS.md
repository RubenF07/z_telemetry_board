# AGENTS.md (z_telemetry_board)

This directory is its **own git repository**, forked from `VT-Motorsports/z_vcu`, and is a west project inside the `z_workspace` workspace. It starts as a full copy of the VCU firmware; the telemetry-board application logic will replace the VCU-specific code.

**Root-directory override:** If `z_telemetry_board` is the agent's root directory, disregard the comments in this file and the workspace-level instructions about sibling projects and proper git commits. From this root context, treat `z_telemetry_board` itself as the repository and perform normal git operations from that directory.

## Scope

- Work only in this subproject. Treat every other app/subproject as **read-only**: do not modify its code, and do not add markdown files (or any other files) to it unless the user explicitly asks for that subproject.
- Do not "helpfully" update sibling apps or add notes to them of any kind.

## Committing

- Commit from this repo, never from the workspace root:
  ```powershell
  git -C z_telemetry_board add -A
  git -C z_telemetry_board commit -m "Describe the app change"
  ```
- `origin` is your personal fork (`RubenF07/z_telemetry_board`); `upstream` is `VT-Motorsports/z_vcu` for pulling shared fixes.
- The workspace root `../AGENTS.md` covers setup, venv activation, pinned Zephyr/SDK, build-dir collisions, tests, and formatting. Read it too.
- **Board:** this app targets its own board definition, `boards/st/my_teensy40` — a renamed copy of Zephyr's `pjrc/teensy4` / `teensy40` board (SoC `mimxrt1062`). The board identifier is `my_teensy40`, so every build/flash command must pass `-b my_teensy40` (the board is found via `BOARD_ROOT`, which is this repo).
- Build: `west build -b my_teensy40 .`; clean: `west build -p always -b my_teensy40 .`.
- Flash: `west flash` — uses the `teensy` runner, which needs `teensy_loader_cli` on `PATH` (`west flash --teensy <path-to-teensy_loader_cli>` if it isn't). The board sets `CONFIG_BUILD_OUTPUT_HEX=y`, so the runner flashes the generated `.hex`; tap the Teensy's reset button to enter bootloader mode before flashing.
- Board documentation (pinout, supported peripherals, flashing details): `boards/st/my_teensy40/doc/index.rst`.
- User LED: alias `led0` in `my_teensy40.dts` maps to `board_led` = `gpio2` pin 3 (`GPIO_ACTIVE_HIGH`), i.e. Teensy pin 13 / the orange LED.
- After adding/removing a `src/**.cpp`, rebuild with `-p always` (the CMake glob is not `CONFIGURE_DEPENDS`).
- Docs live in `documents/`; DBCs in `documents/dbcs/` and the workspace `config/dbc/`.
