# Troubleshooting & Uninstall

## First Launch Blocked by macOS Gatekeeper

MacPad is signed with one persistent self-signed certificate so permissions survive updates, and is not notarized by Apple.

1. Click **Done** on the warning dialog.
2. Open **System Settings → Privacy & Security**.
3. Scroll down to **Security** and click **Open Anyway** next to MacPad.

## Accessibility Permission

MacPad needs **Accessibility** permission to hold the pointer steady during edge slides and detect typing timing (characters you type are never read, stored, or sent anywhere).

- **macOS 14–26**: Open **System Settings → Privacy & Security → Accessibility** and turn on **MacPad**.
- **macOS 27+**: This screen appears as **System & App Protection Override**. Click **+**, choose `/Applications/MacPad.app`, and confirm.

## Gestures Stopped Working

- Click the MacPad menu bar icon to confirm it is not **Paused**, in **Safe Mode**, or **License Required**.
- Check **Settings → Diagnostics** to verify Trackpad Input, Accessibility Permission, and Event Tap status.
- If you want to copy a log for support, click **Copy Log** — file paths and license keys are automatically stripped.

## Safe Mode (Launch Without Gestures)

Quit MacPad, hold the **Option (⌥)** key, and launch MacPad. All gestures stay paused until you resume them.

## Control Center Shows "Accessing keyboard, mouse..."

Expected behavior while Accessibility permission is active. MacPad uses a session event tap solely to suppress pointer drift during active edge slides and observe keystroke **timing** for post-typing cooldown. No text or keystrokes are ever read or recorded.

## Moving a License to Another Mac

Each license activates up to **2 Macs**. To free a slot:

1. Open **Settings → License** on the old Mac.
2. Click **Deactivate This Mac**.
3. Activate on the new Mac with the same license key.

## Describe To Build Unavailable

On-device plain-language setup requires macOS 26 or later with Apple Intelligence enabled. Manual configuration works on all supported Macs (macOS 14+).

## Uninstall

1. Open **Settings → License** and click **Deactivate This Mac** (frees your activation slot).
2. Click the menu bar icon → **Quit MacPad**.
3. Move `/Applications/MacPad.app` to the Trash.
4. *(Optional)* Remove saved profiles and preferences:
   ```sh
   rm -rf ~/Library/Application\ Support/MacPad
   defaults delete com.macpad.app
   ```
5. *(Optional)* Delete the `com.macpad.app.license` item in **Keychain Access**.
