# Webtoons Dark Mode

**A dark theme made only for [WEBTOON](https://www.webtoons.com). The comics keep their original colours.**

General dark-mode tools recolour whatever they find, cover art included. Here every part of WEBTOON's pages was restyled by hand, on the desktop site and the phone site, and no colour filter touches the comic panels.

It comes in two forms that run the same code: the **Toonlight** browser extension and the **Webtoons Dark Mode** userscript.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/hervad/webtoons-dark-mode)](https://github.com/hervad/webtoons-dark-mode/releases/latest)
[![Greasy Fork](https://img.shields.io/badge/Greasy%20Fork-install-670000)](https://greasyfork.org/scripts/577859)
[![Chrome Web Store users](https://img.shields.io/chrome-web-store/users/jefblpkbipgmpefdnninpnofkjckpafn?label=Chrome%20Web%20Store%20users&color=1a73e8)](https://chromewebstore.google.com/detail/toonlight-dark-mode-for-w/jefblpkbipgmpefdnninpnofkjckpafn)
[![Edge Add-ons](https://img.shields.io/badge/Edge%20Add--ons-Toonlight-0078d7)](https://microsoftedge.microsoft.com/addons/detail/toonlight-dark-mode-for-/iheadalpoiialennkmndleakobiilcfm)
[![Firefox Add-ons](https://img.shields.io/badge/Firefox%20Add--ons-Toonlight-ff7139)](https://addons.mozilla.org/firefox/addon/toonlight/)

![The same WEBTOON series page split down the middle: the site's own light look on the left, Webtoons Dark Mode on the right, with the cover art unchanged](docs/screenshots/before-after.jpg)

<p align="center">
  <img src="docs/screenshots/series.jpg" width="32%" alt="A series page: the title over the cover art, episode tiles with green unread dots and flame like counts, and the sidebar card">
  <img src="docs/screenshots/reader.jpg" width="32%" alt="Under the comic: the previous and next episode buttons, the creator's card, the end card with Like and an amber Subscribe, and the episode card with large covers and a reading-progress bar">
  <img src="docs/screenshots/comments.jpg" width="32%" alt="The comment panel with letter avatars and amber TOP comments">
</p>

![Three phone screens of m.webtoons.com in dark mode: the home page with ranked covers, a series page with a green Read Episode 1 button, and the comments under an episode](docs/screenshots/mobile.jpg)

## Install

Use the extension or the userscript, not both.

### Browser extension: Toonlight (easiest)

- **Chrome, Brave, Opera, Vivaldi:** [Chrome Web Store](https://chromewebstore.google.com/detail/toonlight-dark-mode-for-w/jefblpkbipgmpefdnninpnofkjckpafn)
- **Edge:** [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/toonlight-dark-mode-for-/iheadalpoiialennkmndleakobiilcfm)
- **Firefox, also on Android:** [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/toonlight/)

### Userscript

1. Install a userscript manager: [Tampermonkey](https://www.tampermonkey.net/), [Violentmonkey](https://violentmonkey.github.io/) or [ScriptCat](https://scriptcat.org/). Greasemonkey (Firefox) and [Userscripts](https://github.com/quoid/userscripts) (Safari) work too.
2. Install the script from **[Greasy Fork](https://greasyfork.org/scripts/577859)** or from **[GitHub](https://raw.githubusercontent.com/hervad/webtoons-dark-mode/main/webtoons-dark-mode.user.js)**. It then updates itself from there.
3. Open or reload [webtoons.com](https://www.webtoons.com).

**Chrome, Edge and other Chromium browsers** need one more permission before any userscript runs: open `chrome://extensions`, click **Details** on your userscript manager and turn on **Allow User Scripts** (before Chrome 138: **Developer mode**, at the top right). If you see a white flash with Violentmonkey, turn on **Alternative page mode** in its settings.

### Phones and tablets

- **Android:** Firefox with Toonlight; its settings are in Firefox's menu, under the extension. Chrome for Android can't run extensions or userscripts.
- **iPhone and iPad:** Safari with the free [Userscripts](https://github.com/quoid/userscripts) app and the script from [GitHub](https://raw.githubusercontent.com/hervad/webtoons-dark-mode/main/webtoons-dark-mode.user.js). There is no settings menu there; the theme follows the device's dark / light setting.

## Settings and shortcuts

The settings are in the extension's toolbar button, or in your userscript manager's menu. Toonlight starts dark; the userscript follows your system's dark / light setting until you switch it yourself.

| Action | Shortcut | Or |
| --- | --- | --- |
| Dark mode on / off | `Alt + Shift + T` | `Ctrl + Alt + D` |
| Dim the comic panels | `Alt + Shift + N` | `Ctrl + Alt + Shift + D` |
| Edge shading on / off | `Alt + Shift + V` | `Ctrl + Alt + Shift + V` |
| Previous / next episode | `←` / `→` | |
| Search | `Ctrl + K` (`⌘ K` on a Mac) | |

On a Mac, `Alt` is `Option`.

- **Reader dim** lowers only the brightness of the comic panels, for a dark room. Off by default.
- **Edge shading** darkens the empty margins beside the page on wide windows. On by default.
- **Arrow keys** change the episode while you read, never while you type. On by default.
- **Scroll-to-top button:** you can hide it in the reader.

## What it does

- **Reader:** the panels form one strip without gaps, with only its outer corners rounded. Under it are large previous / next buttons, the other episodes as covers, and your progress in the series.
- **Comments:** one calm panel with larger text, letter avatars, TOP comments in amber, and dark emoji and GIF pickers.
- **Series pages:** unread episodes have a green dot, and the ones you've read are muted. Long descriptions fold.
- **Browsing:** a clear menu, a search bar in the header, and a **More categories** button for rows that don't fit.
- **Everything else:** login, account pages, creator profiles, community posts, the Creator Dashboard, pop-ups and the cookie banner.
- **Phone site:** `m.webtoons.com` is dark too, from the home page to the comments. It keeps its own layout: the large episode buttons, the search bar and **More categories** are on the desktop site only.
- **Accessibility:** readable contrast (WCAG AA), a visible keyboard focus, and respect for reduced motion and Windows High Contrast. See [ACCESSIBILITY.md](ACCESSIBILITY.md).

## Your own colours

Changes inside the script are lost when it updates. Put them in a separate style instead, for example with [Stylus](https://add0n.com/stylus.html):

```css
html[data-wt-dark="on"] {
  --wt-bg: #000;          /* page */
  --wt-bg-elev: #111418;  /* cards */
}
```

All colour names are at the top of the styles in [the script](webtoons-dark-mode.user.js), under `palette`.

## How it works, and your privacy

The script adds one stylesheet before the page is drawn, so pages open dark. A little JavaScript does what styles can't, such as the episode buttons, the shortcuts and the letter avatars.

It collects nothing and sends nothing anywhere. Only its own settings are saved, on your device. The one change to what a page loads: the reader's ranking covers come in a sharper size, from WEBTOON's own image server. Details are in [PRIVACY.md](PRIVACY.md).

## Something still looks white?

WEBTOON changes its pages now and then. Please [open an issue](https://github.com/hervad/webtoons-dark-mode/issues) with the page's address and a screenshot. For security problems, see [SECURITY.md](SECURITY.md).

## Also by the author

[Webtoons Chapter Preloader](https://github.com/hervad/webtoons-chapter-preloader) loads an episode's panels ahead, so you don't wait for them as you scroll. It works alongside this theme, as a [userscript](https://greasyfork.org/scripts/575967) or as **Toonlight Preloader** for [Chrome](https://chromewebstore.google.com/detail/toonlight-preloader-for-w/kanadpglihpekgidpopkpblcheoinekh), [Edge](https://microsoftedge.microsoft.com/addons/detail/toonlight-preloader-for-w/mpgabnfjnfleojaokcojabpcpfnnpgfd) and [Firefox](https://addons.mozilla.org/firefox/addon/toonlight-preloader/).

## Development

The theme is one file without a build step. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to change it, [CHANGELOG.md](CHANGELOG.md) lists every release, and [docs/BEST-PRACTICES.md](docs/BEST-PRACTICES.md) has the technical background and measurements.

## License

MIT, see [LICENSE](LICENSE). This is an independent project, not affiliated with, endorsed by or sponsored by NAVER WEBTOON. WEBTOON is a trademark of NAVER WEBTOON. The comics in the screenshots belong to their creators.
