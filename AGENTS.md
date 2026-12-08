# AGENTS.md (z_telemetry_board)

This directory is its **own git repository**, forked from `VT-Motorsports/z_vcu`, and is a west project inside the `z_workspace` workspace. It starts as a full copy of the VCU firmware; the telemetry-board application logic will replace the VCU-specific code.

## Scope

- Work only in this subproject. Treat every other app/subproject as **read-only**: do not modify its code, and do not add markdown files (or any other files) to it unless the user explicitly asks for that subproject.
- Do not "helpfully" update sibling apps, add notes to them, or add `AGENTS.md`/docs to them.

## Committing

- Commit from this repo, never from the workspace root:
  ```powershell
  git -C z_telemetry_board add -A
  git -C z_telemetry_board commit -m "Describe the app change"
  ```
- `origin` is your personal fork (`RubenF07/z_telemetry_board`); `upstream` is `VT-Motorsports/z_vcu` for pulling shared fixes.
- The workspace root `../AGENTS.md` covers setup, venv activation, pinned Zephyr/SDK, build-dir collisions, tests, and formatting. Read it too.
- Build (this app defines its board via `BOARD_ROOT`): `west build -b vcu_stm32 .`; clean: `west build -p always -b vcu_stm32 .`; flash: `west flash`.
- After adding/removing a `src/**.cpp`, rebuild with `-p always` (the CMake glob is not `CONFIGURE_DEPENDS`).
- Docs live in `documents/`; DBCs in `documents/dbcs/` and the workspace `config/dbc/`.
