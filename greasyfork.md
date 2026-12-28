**A dark theme made only for [WEBTOON](https://www.webtoons.com). The comics keep their original colours.**

General dark-mode tools recolour whatever they find, cover art included. Here every part of WEBTOON's pages was restyled by hand, on the desktop site and the phone site, and no colour filter touches the comic panels.

> **No userscript manager?** The same theme is also a browser extension, **Toonlight**, for [Chrome, Brave and Opera](https://chromewebstore.google.com/detail/toonlight-dark-mode-for-w/jefblpkbipgmpefdnninpnofkjckpafn), [Edge](https://microsoftedge.microsoft.com/addons/detail/toonlight-dark-mode-for-/iheadalpoiialennkmndleakobiilcfm) and [Firefox, also on Android](https://addons.mozilla.org/firefox/addon/toonlight/). Use either the script or the extension, not both.

Screenshots: [github.com/hervad/webtoons-dark-mode](https://github.com/hervad/webtoons-dark-mode#readme)

## What it does

- **Reader:** the panels form one strip without gaps, with only its outer corners rounded. Under it are large previous / next buttons, the other episodes as covers, and your progress in the series.
- **Comments:** one calm panel with larger text, letter avatars, TOP comments in amber, and dark emoji and GIF pickers.
- **Series pages:** unread episodes have a green dot, and the ones you've read are muted. Long descriptions fold.
- **Browsing:** a clear menu, a search bar in the header, and a **More categories** button for rows that don't fit.
- **Everything else:** login, account pages, creator profiles, community posts, the Creator Dashboard, pop-ups and the cookie banner.
- **Phone site:** `m.webtoons.com` is dark too, from the home page to the comments. It keeps its own layout: the large episode buttons, the search bar and **More categories** are on the desktop site only.
- **Accessibility:** readable contrast (WCAG AA), a visible keyboard focus, and respect for reduced motion and Windows High Contrast.

## Getting started

Click **Install this script** above, then open or reload webtoons.com. Updates arrive through Greasy Fork.

It works in Tampermonkey, Violentmonkey, ScriptCat, Greasemonkey (Firefox) and Userscripts (Safari; no settings menu there).

**Chrome, Edge and other Chromium browsers** need one more permission before any userscript runs: open `chrome://extensions`, click **Details** on your userscript manager and turn on **Allow User Scripts** (before Chrome 138: **Developer mode**, at the top right). If you see a white flash with Violentmonkey, turn on **Alternative page mode** in its settings.

**On a phone:** Firefox for Android with Tampermonkey, Violentmonkey or Toonlight; on iPhone and iPad, Safari with the Userscripts app. Chrome for Android can't run userscripts.

## Settings and shortcuts

The settings are in your userscript manager's menu. The theme follows your system's dark / light setting until you switch it yourself.

- **Dark mode on / off:** `Alt + Shift + T` or `Ctrl + Alt + D`
- **Dim the comic panels** (off by default): `Alt + Shift + N` or `Ctrl + Alt + Shift + D`
- **Edge shading**, darker margins beside the page on wide windows (on by default): `Alt + Shift + V` or `Ctrl + Alt + Shift + V`
- **Previous / next episode** (on by default): `←` / `→` while you read, never while you type
- **Search:** `Ctrl + K` (`⌘ K` on a Mac)
- **Scroll-to-top button:** you can hide it in the reader, from the menu.

On a Mac, `Alt` is `Option`.

## Privacy

The script collects nothing and sends nothing anywhere. Only its own settings are saved, on your device; that and the menu are all its permissions are for (`GM_getValue`, `GM_setValue`, `GM_registerMenuCommand`, `GM_unregisterMenuCommand` and their `GM.` versions). The one change to what a page loads: the reader's ranking covers come in a sharper size, from WEBTOON's own image server.

## Something still looks white?

WEBTOON changes its pages now and then. Please [open an issue on GitHub](https://github.com/hervad/webtoons-dark-mode/issues) or use the Feedback tab, with the page's address and a screenshot.

## Also by the author

[Webtoons Chapter Preloader](https://greasyfork.org/scripts/575967) loads an episode's panels ahead, so you don't wait for them as you scroll. It works alongside this theme, and is also the extension **Toonlight Preloader** for [Chrome](https://chromewebstore.google.com/detail/toonlight-preloader-for-w/kanadpglihpekgidpopkpblcheoinekh), [Edge](https://microsoftedge.microsoft.com/addons/detail/toonlight-preloader-for-w/mpgabnfjnfleojaokcojabpcpfnnpgfd) and [Firefox](https://addons.mozilla.org/firefox/addon/toonlight-preloader/).

Source code, changelog and how to set your own colours: [github.com/hervad/webtoons-dark-mode](https://github.com/hervad/webtoons-dark-mode). License: MIT.
