# Privacy Policy — 2Factor Authenticator

2Factor Authenticator does not collect, transmit, or share any personal data.

- TOTP secrets are stored in the macOS Keychain on your device, protected by Touch ID / your account password.
- Account metadata (issuer, account name, digits, period) is stored locally in the app sandbox at `~/Library/Containers/com.twofactor.app/Data/Library/Application Support/TwoFactor/accounts.json`. It never leaves your Mac.
- The app makes no network requests. There is no analytics, no telemetry, no crash reporting, and no advertising.
- The camera is used only locally to scan QR codes when adding accounts. Camera frames and dropped images are processed on-device and are never stored or transmitted.
- Copied codes are marked as sensitive on the pasteboard so they are not synced via Universal Clipboard or Handoff.

Contact: gokhanucak@gmail.com

Last updated: 2026-05-31
