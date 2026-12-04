# Screen Share for Discord — website

**Website:** <https://frmjar.github.io/streamdeck-discord-screenshare-site/>

Static support and privacy site for the **Screen Share for Discord** Stream Deck plugin.

- `index.html` — product overview, features, requirements, install and key settings.
- `support.html` — quick start, troubleshooting, reporting, purchases and refunds.
- `privacy.html` — privacy policy.
- `404.html` — custom not-found page.
- `styles.css` — shared styles.
- `app-icon.png` — plugin icon.
- `docs/` — Marketplace/site images.

The plugin repository is private; only this site is public. The plugin is sold on
Elgato Marketplace for **€3.99**.

## Local preview

```powershell
python -m http.server 8080
# http://localhost:8080
```

Or open `index.html` directly.

## Deploy

GitHub Pages is served from the `main` branch root (`/`). Push to `main` and Pages
rebuilds automatically. `.nojekyll` disables Jekyll processing.

## Links used in the Marketplace listing

- Support: `https://frmjar.github.io/streamdeck-discord-screenshare-site/support.html`
- Privacy: `https://frmjar.github.io/streamdeck-discord-screenshare-site/privacy.html`
- Issues: `https://github.com/frmjar/streamdeck-discord-screenshare-site/issues`

## Legal

Not affiliated with or endorsed by Elgato, CORSAIR or Discord Inc. Stream Deck and
Elgato are trademarks of CORSAIR Memory, Inc. Discord is a trademark of Discord Inc.
