@AGENTS.md

All rules for this project are in AGENTS.md (imported above). The section below only holds rules that apply to this machine.

## Rules for this machine only

- This machine is shared with other sessions. Before a build, test run or anything else heavy, check who is busy and ask them, run one heavy job at a time at `-j2`, and say when you're done. Keep scratch files in `scratchpad/` or `build/`, never in `/tmp`.
- Never open a visible window while testing unless the user has asked for it. Use `QT_QPA_PLATFORM=offscreen`, or `tools/headless-wayland.sh` for the real Wayland code.
