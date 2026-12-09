# Privacy policy — Screen Share for Discord

Effective date: December 4, 2026

Screen Share for Discord does not collect, store, transmit, or sell personal data. There is no separate account, no sign-in, no analytics, and no telemetry.

## What the plugin accesses

The plugin controls the Discord desktop app you already have installed through Windows UI Automation, to open the screen picker, select a monitor and press the stream button. It does not read your Discord token, credentials, messages or friends list, and never connects to Discord's API.

It reads the list of monitors from Windows to show each screen's label and resolution.

## Local files

The plugin writes diagnostic files inside its own plugin folder:

- `logs/helper.log` — technical messages.
- `logs/state.txt` — last known stream state.
- `logs/uia-*.txt` — only when you press **UIA diagnostics**; it may contain channel or server names visible on screen.

These files stay on your computer, can be deleted at any time, and are never uploaded automatically.

## Third-party services

Discord's own terms and privacy policy apply to your use of Discord. Purchases are processed by Elgato Marketplace and Stripe; their policies apply to the payment.

## Changes

If this policy changes, the updated version will be published at this URL with a new effective date.

## Contact

frmjar@gmail.com
