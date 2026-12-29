---
name: standing-desk
description: Maintains and safely verifies the Raycast and iPhone IKEA IDÅSEN standing-desk apps and their Swift Bluetooth code. Use when changing desk commands, presets, App Intents, Bluetooth behavior, native builds, or physical-movement safety.
---

# Standing Desk

## Quick start

1. Read `AGENTS.md` in the repository root.
2. Read the relevant file in `docs/` before changing behavior.
3. Inspect `git status --short --branch` and preserve unrelated work.

## Source routing

- Use `src/manage-desk.tsx` for the complete Raycast view.
- Use `src/quick-command.ts` for direct command behavior.
- Use `src/native.ts` for helper process orchestration.
- Use `src/model.ts` and `src/storage.ts` for validation and persistence.
- Use `native/DeskBLE.swift` for CoreBluetooth and physical movement.
- Use `ios/StandingDesk/App/SiriIntents.swift` for Siri and Shortcuts actions.
- Use `ios/StandingDesk/App/AppShortcuts.swift` for Home Screen actions and foreground action routing.
- Use `ios/StandingDesk/Bluetooth/DeskBluetoothController.swift` for iPhone CoreBluetooth and movement lifecycle.
- Treat `assets/deskctl` as generated output.

## Safety boundary

Treat `move`, `nudge`, Sit, Stand, Raise, and Lower as physical actions.

- Do not run them without explicit user authorization.
- Status-only live verification can connect and read height.
- Preserve bounds, movement locking, cancellation, stall detection, and the 45-second timeout.
- Keep iPhone Siri movement foreground-only and require local device authentication.
- Route Siri movement through `AppShortcutHandler` and the normal safety acknowledgement path.
- Keep the physical controller available during authorized movement tests.
- State the highest verification level used: offline, status-only, or physical movement.

## Change workflow

1. Add a focused test before changing pure height or configuration behavior.
2. Update native self-tests before changing protocol conversion.
3. Rebuild `assets/deskctl` after every Swift change.
4. Update the relevant document when behavior or configuration changes.
5. Run the complete verification suite.

```sh
npm run lint
npm run typecheck
npm test
npm run build
git diff --check
```

For native changes, also verify:

```sh
lipo -archs assets/deskctl
codesign --verify --verbose assets/deskctl
```

For iPhone changes, also verify:

```sh
scripts/verify-ios.sh
```

Store localized Siri phrases in each locale's `AppShortcuts.strings`. Preserve the `${applicationName}` placeholder. Confirm Xcode validates and trains every supported locale during the build.

## Compatibility

Keep `@raycast/api` compatible with the installed stable Raycast application. Do not accept a major npm update without verifying the target Raycast bundle.

Do not commit credentials, device identifiers, live desk output, or Raycast support paths.
