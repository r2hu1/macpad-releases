# Changelog

## v0.1.2

- **Describe To Build**: Defaults requests to the Global profile instead of asking whether a control should be global or app-specific, and infers `slide`/`tap` when the gesture is omitted.

## v0.1.1

- Removed the free trial; MacPad now validates licenses on every launch and displays a native Liquid Glass Buy / Activate dialog whenever unlicensed or revoked.
- Replaced the Purchase section with **Share MacPad** (`https://trymacpad.pro`, Copy Link, Share, Open) once activated.
- Switched the license gate window to native rounded corners and shadow for clean Liquid Glass rendering.

## v0.1.0

- Initial universal (`arm64` + `x86_64`) signed release of MacPad for macOS 14+.
- Edge and corner gestures (slide, tap, double tap, hold) with palm, multi-finger, drift, and typing cooldown protection.
- Built-in system controls, per-app profiles, Liquid Glass overlay HUD, onboarding, Dodo Payments licensing, and macOS 26+ on-device **Describe To Build**.
