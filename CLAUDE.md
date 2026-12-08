@AGENTS.md

# LayoutFlip

macOS menu bar app that fixes text typed in the wrong EN/UK keyboard layout. Local package `KeySwitchKit` holds Core, Platform and UI targets.

## Commands

- Build (verified): `xcodebuild -project 'LayoutFlip.xcodeproj' -scheme 'LayoutFlip' -configuration Debug -destination 'platform=macOS' build`
- Test (verified, 82 tests): `swift test --package-path KeySwitchKit`
- Release DMG (not verified, needs Developer ID and notary profile): `scripts/release.sh`
- Lint: none configured.
- Run: build, then launch from Xcode. Event taps and Accessibility need granted permissions in a real user session.

## Traps

- Keep the bundle identifier `app.layoutflip.mac` stable; permissions and settings are tied to it.
- `KeySwitch*` package names and `KV-` task IDs keep their old names on purpose.
- Task status lives in `TASKS.md` (Ukrainian). Only the user moves `RFT` to `DONE`.
- `Scripts/` and `scripts/` are the same folder on a case-insensitive disk; use `scripts/`.

## Docs

- `docs/STATUS.md`: current state. `TASKS.md`: plan and acceptance criteria. `Calibration/README.md`: autocorrect method. `docs/index.html`, `docs/uk`: public site.
