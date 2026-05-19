# Coccinellida

A macOS status-bar utility for managing SSH tunnels.

Originally created by Dmitry Geurkov, 2009–2011. Licensed under the GNU General Public License v3 — see [`LICENSE`](LICENSE).

## Apple Silicon personal build

This branch (`feature/apple-silicon-migration`) targets a **personal-use, locally-built Apple Silicon** binary. No Apple Developer Program membership, no notarization, no auto-update.

### Build

1. Install full **Xcode.app** (Command Line Tools alone cannot compile `.xib` files):
   ```sh
   sudo xcode-select -s /Applications/Xcode.app
   xcodebuild -version
   ```

2. Build the Release configuration:
   ```sh
   xcodebuild -project Coccinellida.xcodeproj -configuration Release clean build
   ```
   The output is at `build/Release/Coccinellida.app`.

3. Verify the binary is universal:
   ```sh
   lipo -info build/Release/Coccinellida.app/Contents/MacOS/Coccinellida
   # expected: "Architectures in the fat file: ... are: x86_64 arm64"
   ```

4. Move the app into `/Applications`:
   ```sh
   cp -R build/Release/Coccinellida.app /Applications/
   ```

### First launch

The Release build is **ad-hoc signed** (`CODE_SIGN_IDENTITY = "-"`). Gatekeeper will refuse the first launch with "cannot be opened because the developer cannot be verified". Two ways past it:

- **Right-click → Open** in Finder, then click "Open" in the warning dialog. macOS remembers this consent.
- Or strip the quarantine attribute from the bundle:
  ```sh
  xattr -dr com.apple.quarantine /Applications/Coccinellida.app
  ```

Personal-machine local builds don't go through the quarantine path at all if you launch them directly from `build/Release/`, so this only matters if you move the `.app` via a route that sets the quarantine xattr (download, AirDrop, archive extraction).

### What this branch changed

- **Sparkle removed entirely.** No `Sparkle.framework`, no `sparkle.xml`, no `SUFeedURL`/`SUPublicEDKey`, no "Check for Updates" UI. Rebuild manually when you want a newer version.
- **Growl removed.** Notifications now go through `UNUserNotificationCenter` (`UserNotifications.framework`). First launch will ask for notification permission via the standard system dialog.
- **arm64 + x86_64 universal.** `ARCHS = $(ARCHS_STANDARD)`, `VALID_ARCHS` removed (deprecated). `MACOSX_DEPLOYMENT_TARGET = 10.14`.
- **Ad-hoc code signing.** Both Debug and Release use `CODE_SIGN_IDENTITY = "-"`. `ENABLE_HARDENED_RUNTIME` and `--timestamp` flags were removed (only needed when notarizing).
- **`LICENSE` added** at repo root (GPL v3 full text).
- Dead Xcode build settings cleaned up: `GCC_ENABLE_OBJC_GC` (10.12 removed Garbage Collection), bogus `HEADER_SEARCH_PATHS` to nonexistent vendored framework dirs, 32-bit-only project-level configs.

### Architecture (high-level)

See [`CLAUDE.md`](CLAUDE.md) for the full reading. In short:

- Four Objective-C classes wired via `English.lproj/MainMenu.xib`: `AppController` (status bar), `TunnelController` (brains: tunnel list, monitoring thread, notifications, password sheet), `Tunnel` (per-tunnel ssh lifecycle and Keychain), `PrefController` (preferences, login items).
- SSH tunnels are launched via `SSHCommand.sh` (an Expect script) which talks to `ssh` and prints a fixed token vocabulary (`CONNECTED`, `CONNECTION_ERROR`, `CONNECTION_REFUSED`, `WRONG_PASSWORD`). `TunnelController` parses these tokens.
- `Tunnel stop` deliberately escalates `SIGTERM` → `killpg(SIGKILL)` on the ssh child's process group to also kill any git-style proxy ssh helpers (commit `cfe2ea1`).
- Passwords live in the macOS Keychain (Security.framework), not in `NSUserDefaults`.

### Third-party licenses

- **`LoginItemsAE.{c,h}`** — Apple Sample Code license (Apple Computer Inc., 2005). Retained verbatim in source headers.
- **`SSHCommand.sh`** — Copyright © 2008 Antoine Mercadal, GNU GPL v2-or-later. Compatible with this project's GPL v3 via the "or any later version" clause.

### Known follow-ups (not blockers)

Deferred cleanups; the personal arm64 build does not depend on them:

- `LoginItemsAE.{c,h}` (Carbon Process Manager + Apple Events) → `SMAppService` (macOS 13+) or `SMLoginItemSetEnabled`.
- `SSHCommand.sh` and the `/usr/bin/expect` dependency → direct `NSTask` with `ssh -o BatchMode=yes` and key authentication, or `libssh2`.
- `Tunnel.m` legacy Keychain Services → `SecItemAdd` / `SecItemCopyMatching` / `SecItemUpdate`.
- `NSKeyedUnarchiver unarchiveObjectWithData:` → `unarchivedObjectOfClass:fromData:error:` with `NSSecureCoding`.
- `enableGrowlNotifications:` IBAction selector name is a vestige of the Growl era — purely cosmetic, rename whenever the XIB is opened in Interface Builder next.
