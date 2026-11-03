> Generated from [`docs/adr/0018-look-of-the-firmware-hub.md`](https://github.com/vincenzo-esposit0/dryflash-FZ/blob/main/docs/adr/0018-look-of-the-firmware-hub.md) — edit that file, not this page.

# ADR-0018: The site takes the look of the Firmware Hub

**Status:** Proposed

## Context

The first version of the page stacked everything in one column: at 1024×768 the only way to load a firmware was about
1080 px down, below a row of disabled buttons. The maintainer also asked for the visual style of the Firmware Hub, the
catalogue that links here, so the two read as neighbours.

## Decision

- **Tokens, not code.** Colours, fonts and square edges come from the Hub's `tailwind.config.js` and are restated as CSS
  variables in `web/src/style.css`. No Hub code is copied and Tailwind is not added.
- **Fonts are served by dryflash**, through the `@fontsource` npm packages (OFL-1.1, credited in `CREDITS.md`), not from
  Google Fonts as on the Hub. The CSP allows no other host, and the site's promise is that nothing about a visit goes
  elsewhere. Vite inlines nothing (`assetsInlineLimit: 0`), because the CSP has no `data:` for fonts.
- **The firmware comes first.** An empty device shows the pinned list from `firmware/compat.json`, one click each, with
  what the nightly run saw (ADR-0017). A firmware is still downloaded from its own host or through the proxy (ADR-0002),
  never hosted. Dropping a file works anywhere on the page.
- **Two columns from 960 px**, with the device kept in view beside the panels. Below that, one column with the list first.
- **Nothing on the page claims more than is true.** The screen stays empty until the firmware draws on it. "Starting the
  firmware" ends at its first pixels, the one signal every firmware gives. The terminal line above the device states the
  loaded file and is decoration, hidden from screen readers; it is not a console.

## Consequences

- A few hundred KB of fonts in the build, of which a visit loads four files, about 90 KB.
- Style changes on the Hub do not reach this site by themselves.
- The Hub's sound and CRT toggles and its language switch are not carried over. The language still follows the browser.
