# Screen Share for Discord

**Stream Deck plugin for Windows that shares the exact monitor or running game you choose in Discord with a single key press.**

**Website:** <https://frmjar.github.io/streamdeck-discord-screenshare-site/>  
**Price:** **€4.99** · one-time purchase  
**Support:** [support page](https://frmjar.github.io/streamdeck-discord-screenshare-site/support.html)  
**Privacy:** [privacy policy](https://frmjar.github.io/streamdeck-discord-screenshare-site/privacy.html)

![Screen Share for Discord](docs/thumbnail.png)

## The problem it solves

Discord has no per-key binding for a monitor or game. Picking a monitor by hand means: alt-tab to Discord → open the share picker → switch to *Screen* → click the right thumbnail → press Go Live. Several steps, and easy to pick the wrong screen.

Screen Share for Discord turns that into one key press. It also fixes two related problems:

- **Windows renumbers displays.** `DISPLAY2` and `DISPLAY3` can swap after a reboot, sleep or monitor reconnect. Each key is bound to the **physical monitor**, so it keeps sharing the same screen.
- **Wrong monitor after a change.** If the assigned monitor is disconnected, the key says *Screen unavailable* instead of silently sharing another one.

## Features

- **One key per monitor or game.** Choose the screen or game once in the key settings; press once to select that source in Discord's picker and start sharing, press again to stop.
- **Live status on the key.** `LIVE` while sharing, `Share` when idle — updated every few seconds, even if you stop the stream from Discord.
- **Switch without cutting the stream.** Press another screen key and Discord changes the source; viewers stay connected.
- **Never stops on a failed switch.** If Discord cannot complete the change, the current stream keeps running.
- **Works with Discord in the foreground, minimized or hidden in the tray.** Discord is restored, focused and returned to its previous state automatically.
- **Restores your window and focus.** The window you had in front gets the focus back.
- **Does not change your voice channel.** It always uses the channel you are already in.
- **Optional game source.** Share a running game even when it is in the background. Games in common launcher folders (Steam, Epic, GOG, Ubisoft, EA, Battle.net, Riot, Xbox, itch) and common emulators (Lichii, Ryujinx, Yuzu, Cemu, Dolphin, RPCS3, PCSX2…) are recognized; you can also type the window title or the name shown in Discord's Applications tab.
- **Custom key text.** Automatic, or your own text with `{screen}`, `{state}` and `\n`.
- **No separate account, OAuth or telemetry.** It drives the Discord interface you are already signed in to and does not transmit personal data.

## Requirements

- Windows 10 or 11.
- Stream Deck 7.1 or later.
- Discord desktop app (Stable, PTB or Canary) and an active voice channel.
- The helper runs on .NET Framework 4.8, included with current Windows 10 and 11 builds.

## Install and use

1. Install **Screen Share for Discord** on your Stream Deck.
2. Drag **Share Screen** onto a key.
3. Open the key settings and choose the monitor. The list shows each screen's resolution.
4. Join a Discord voice channel.
5. Press the key. Discord's picker opens, the monitor is selected and Go Live is pressed automatically.
6. Press the active key again to stop, or press another screen key to switch.

Create one key per monitor if you switch often. The action is available in the actions list for any profile.

## Key settings

- **Source** - a specific screen, or a running game (even in the background).
- **Screen** — the monitor to share, shown with its resolution.
- **Game** — optional name for the game source. Empty = auto-detect.
- **On press** — toggle share/stop, share only, or stop only.
- **Text** — custom key text. Supports `{screen}`, `{state}` and `\n`.
- **Label** (advanced) — the exact label Discord uses for the screen, if it differs.
- **Timeout** (advanced) — how long to wait for Discord's picker.

Buttons in the panel: **Refresh** (detect monitors again), **Check** (read Discord status), **Test** (dry run, does not start a stream) and **Stop**.

## Using it day to day

- One key per monitor is the intended setup: **Screen 1**, **Screen 2**, **Screen 3**.
- The key of the screen being shared shows **LIVE**.
- Pressing another screen key switches the source without ending the stream.
- If you stop the stream from Discord, the key returns to **Share** within a few seconds.
- Discord can be visible, minimized or hidden in the tray. A minimized or hidden window appears briefly while the plugin works and then returns to its state.

## Troubleshooting

- **Discord offline** — open the Discord desktop app and sign in.
- **“Join a voice call”** — screen sharing only works inside a Discord voice channel.
- **“Screen unavailable”** — the monitor is disconnected or moved to another port. Open the key settings and choose it again.
- **The picker does not open or no thumbnail is found** — update the plugin; if it persists, use **UIA diagnostics** in the panel and send the file with the log.
- **Nothing happens** — Stream Deck and Discord must run as the same Windows user and with the same privilege level (both normal, or both elevated).
- **The plugin does not appear** - restart Stream Deck and reinstall it.

More help on the [support page](https://frmjar.github.io/streamdeck-discord-screenshare-site/support.html).

## Notes and limitations

- The default source shares an entire screen. The optional game source shares a running game through Discord's Applications tab, even when it is in the background.
- Discord must be running and you must be connected to a voice channel.
- Discord's interface can change between versions. If a button is not found, update the plugin.
- Windows only; there is no macOS version.
- A monitor must be connected. The key will not silently fall back to a different screen.
- Some antivirus tools may warn about the small helper executable on first run.

## Privacy

The plugin does not transmit or sell personal data. There is no separate account, analytics or telemetry. It only controls the Discord app on your computer and writes local diagnostic files inside its own plugin folder; those files can include visible channel, server or other names and are never uploaded automatically.

See the full [privacy policy](https://frmjar.github.io/streamdeck-discord-screenshare-site/privacy.html).

## Support

Email **frmjar@gmail.com** or open an issue at <https://github.com/frmjar/streamdeck-discord-screenshare-site/issues>.

Purchases, invoices and refunds are handled by Elgato Marketplace.

## Legal

Not affiliated with, endorsed by or sponsored by Discord Inc. Discord is a trademark of Discord Inc. Stream Deck, Elgato and CORSAIR are trademarks of their respective owners.
