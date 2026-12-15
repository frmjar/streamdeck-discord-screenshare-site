# Privacy policy — Screen Share for Discord

Effective date: December 15, 2026

Screen Share for Discord does not transmit or sell personal data. There is no separate account, no sign-in, no analytics, and no telemetry. Its diagnostic files stay on your computer (see Local files below).

## What the plugin accesses

The plugin controls the Discord desktop app you already have installed through Windows UI Automation, to open the screen picker, select a monitor and press the stream button. It does not access your Discord token or credentials, and never connects to Discord's API. Like other Windows accessibility tools, UI Automation can see the visible Discord window; the plugin uses that access to find the picker, buttons and current stream label.

It reads the list of monitors from Windows to show each screen's label and resolution.

## Local files

The plugin writes diagnostic files inside its own plugin folder:

- `logs/helper.log` — technical messages.
- `logs/state.txt` — last known stream state.
- `logs/uia-*.txt` — written when you press **UIA diagnostics** or when a share attempt fails and the helper saves a diagnostic snapshot; it may contain channel, server or other names visible on screen.

These files stay on your computer, can be deleted at any time, and are never uploaded automatically.

## Third-party services

Discord's own terms and privacy policy apply to your use of Discord. Purchases are processed by Elgato Marketplace and Stripe; their policies apply to the payment.

## Changes

If this policy changes, the updated version will be published at this URL with a new effective date.

## Contact

frmjar@gmail.com
