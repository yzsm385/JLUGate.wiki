🌐 [中文](Build) · [English](Build.en)

# 🛠️ Build & Run

## Local build (no developer account)

You can run it locally without a developer account (ad-hoc signed, not distributable, not notarized):

```bash
make app-bundle     # → dist/JLU Gate.app (menu-bar resident, macOS 26, Liquid Glass)
open "dist/JLU Gate.app"

make app-compat      # → dist/JLU Gate (Compat).app (macOS 14, plain material, for older systems)
open "dist/JLU Gate (Compat).app"
```

### Differences between the two builds

| | New build `JLU Gate.app` | Compat build `JLU Gate (Compat).app` |
|---|---|---|
| Min OS | macOS 26 | macOS 14 (Sonoma) |
| UI | Liquid Glass | Plain material (`.regularMaterial`) |
| Source | `App/` | `App-Compat/` (same origin as `App/`, only `AppearanceCompat` differs) |
| Bundle id | `dev.jlugate.app` | `dev.jlugate.app` (same name, don't install both) |

> Why the Compat build exists: `glassEffect` is a macOS 26-only API; calling it on older systems crashes with an unrecognized selector. `App-Compat/` replaces all Liquid Glass with plain material; the rest of the code is unchanged and runs fine on macOS 14.

## Signing & notarization (requires a developer account)

With an account, for signing and notarization, use XcodeGen (new build in `App/`, compat in `App-Compat/`):

```bash
brew install xcodegen
cd App && xcodegen generate && open JLUGate.xcodeproj        # New build
cd App-Compat && xcodegen generate && open JLUGate.xcodeproj # Compat build
```

## Packaging for release

```bash
make package         # → dist/JLU Gate x.x.x.zip + .dmg (new build; ZIP only if DMG unsupported)
make package-compat  # → dist/JLU Gate x.x.x (Compat).zip (compat build, ZIP only)
```

The CI Release workflow (`.github/workflows/release.yml`) automatically builds both zips and attaches them to a single GitHub Release when a `v*` tag is pushed.
