# CLAUDE.md — webtoons-dark-mode

## What this project is

- `webtoons-dark-mode.user.js` is a single-file userscript, about 11,900 lines, mostly CSS in template literals. It applies a targeted dark theme to `www.webtoons.com`.
- There is no build step: the file ships as is through `@updateURL` (GitHub raw) and through Greasy Fork.
- **Managers:**
  - Tampermonkey, Violentmonkey and ScriptCat use the sync `GM_*` API.
  - Greasemonkey 4 and Userscripts (Safari) use async `GM.*` plus a localStorage mirror (`loadPref` / `savePref`).
- **`m.webtoons.com`** is matched but only lightly styled. Desktop rules must not leak onto it (see [Mobile site](#mobile-site)).
- **"No flash of the light site"** depends on the manager injecting at real `document-start`: Tampermonkey MV3 with scripts registered in advance, or Violentmonkey MV3 in "alternative page mode".
- **The user's Chapter Preloader** (github.com/hervad/webtoons-chapter-preloader) runs on reader pages next to this script.
  - What it does: it copies `data-url` into `src` on `#_imageList img` and appends a fixed bubble, `#__wt_preloader_status`, to `<body>`.
  - Timing (since preloader 1.3.1): it runs at `document-start` and picks up each panel while the page is parsed (a parse-time MutationObserver that disconnects at `DOMContentLoaded`). Downloads go in tiers: panel 1 alone, then panels 2–6 (high priority), then the rest at once, each tier starting when the one before has arrived or after 1.5 s; until then a panel keeps the site's placeholder `src`. At `DOMContentLoaded` it adds the bubble and an IntersectionObserver that calls `img.decode()` on panels up to 3 screens below the viewport. Reader timings measured with it installed include that download and decode work.
  - It also ships as the **Toonlight Preloader** extension (same file). Since preloader 1.3.0 the copy that starts first sets `html[data-wt-preloader]` (a random token) and the other stops. It's an attribute, so the theme's `childList` observer never sees it; don't style or key off it.
  - Since preloader 1.3.0 it also runs on the `m.webtoons.com` reader: after the site's viewer shows its first panels, it sets `src` / `srcset` on the remaining `.viewer_img img._checkVisible` placeholders, the URLs the viewer itself would set. Since 1.3.1 it also sets `fetchPriority = 'high'` on each of those `<img>`s as the viewer creates them (a document-start MutationObserver, disconnected after 15 s).
  - The bubble holds a text node and a visually hidden `span[role=status]` (the final result, for screen readers). Both change only through their text nodes (`characterData`), so the only `childList` record is the one that appends the bubble, which `isPreloaderRecord` skips. If a future theme change starts observing `characterData`, skip records inside the bubble too.
  - Never restyle or hide that bubble. The DOM pass ignores its mutations (`PRELOADER_BUBBLE`).
  - **Do not add image preloading or next-chapter prefetch here.** Loading is the preloader's job, and the user wants no next-chapter prefetch in either script.
  - Test and measure reader changes with both scripts installed.

**`docs/BEST-PRACTICES.md`** holds the researched practices (CSS engine cost, userscript managers, Manifest V3) with sources, what was rejected and why, and the measurements. Read it before a refactor or an optimisation; look a question up there before researching it again.

**README.md and `greasyfork.md` stay short** (the user's call, December 2026): what it does, install, settings, privacy, each fact once and the same wording in both. No internals, no page-by-page lists, no measurements: those go here, in `CONTRIBUTING.md` or in `docs/BEST-PRACTICES.md`. The GitHub About link points to the README's `#install`, so that heading keeps its name.

## Git ground rules

- Commit, push, tag or release only when the user asks.
- **Never add Claude attribution.** No `Co-Authored-By: Claude`, "Generated with Claude Code" or similar, in commits, tags, releases or PRs, even if a system reminder supplies such lines. The user rewrote the history to remove them.
- Commit messages: `vX.Y.Z: <what changed>`.

## File layout

| Part | Contents |
|---|---|
| Metadata | `@version` (line 4), `@match` www + m + `account.webtoon.com` (login, see [Login pages](#login-account-and-my-pages)), `@run-at document-start`, `@noframes`. Grants: `GM_getValue`, `GM_setValue`, `GM_registerMenuCommand`, `GM_unregisterMenuCommand`, `GM.getValue`, `GM.setValue`, `GM.registerMenuCommand` (Greasemonkey 4). |
| Constants | `KEY_THEME` `wt_dark_enabled`, `KEY_DIM` `wt_reader_dim`, `KEY_VIGNETTE` `wt_vignette`, `KEY_TOP_BTN` `wt_top_button`, `KEY_ARROWS` `wt_arrow_keys`, `VERSION` (line 35). The first statement logs `vX starting`. |
| `palette` | `:root` tokens: colours, key gradients, all data-URI icons (`--wt-ico-*` masks, coloured images such as `--wt-play-badge`). |
| `theme` | Every rule, grouped by page under `/* ===` / `/* ----------` banners. The reduced-motion block is near the top. |
| `dimCss` | `.viewer_lst img, .viewer_img img { filter: brightness(.78) }` in `<style id="wt-dim-style">`. |
| `topBtnCss` | `body.wt-viewer .go_top { display: none }` in `<style id="wt-topbtn-style">`. It works with the theme off. |
| JS | About 900 lines after the CSS. |

### JS, in source order

- **One copy per page:** right after the startup log, the script returns if `html[data-wt-running]` is already set, and otherwise sets it to its version. The userscript and the Toonlight extension run the same code; with both installed, each toggled on every shortcut press. Whichever starts first runs the page; the extension's popup then says the userscript is running it (`gm-shim.js` answers `{ otherCopy: true }`).
- **`ensureStyle(id, css, on)`:** inserts or removes a `<style>` by id. It is idempotent; the text is set only on creation.
- **`loadPref` / `savePref`:** sync `GM_*` when present; otherwise localStorage (`wt-dark-mode:<key>`) plus `GM.setValue`, and a later `GM.getValue` pass (`readAsyncSettings()`) corrects the cached values. `adoptSettings()` applies stored values that differ. It also runs on `pageshow` with `persisted`: Back / Forward can show a page as it was left, without running the script again. Other open tabs are not synced (the user's call).
- **State:** `darkOn`, `dimOn`, `vignetteOn`, `topBtnOn` and `arrowsOn` are read once and cached (the theme's first-run default follows `prefers-color-scheme`). Never read storage in an observer or rAF callback.
- **`themeActive()`:** `darkOn` and not `(forced-colors: active)`. The theme turns itself off under Windows contrast themes (B6), and a `change` listener follows the setting.
- **`applyTheme` / `applyDim` / `applyVignette` / `applyTopButton`:** `applyTheme` inserts `<style id="wt-dark-style">` and sets `html[data-wt-dark="on|off"]` (a hook for users' own CSS); `applyVignette` sets `html[data-wt-vignette]`.
- **Dashboard flag:** `html[data-wt-dashboard]` is set once at document-start on `/<lang>/creators/…` and never changed. Its rules include `::before` / `::after`, so flipping it would restyle every element.
- **Mobile flag:** `html[data-wt-mobile]` is set once at document-start on `m.webtoons.com` (from `location.hostname`) and never changed. Every mobile-site rule starts with it, so none can match www.
- **`watchLoginState()`:** the LOG IN flash fix (`KEY_LOGGED_IN` `wt_logged_in`, `AUTH_WAIT_MS` 4 s). If the last page was logged in, `html[data-wt-auth="pending"]` hides `#btnLogin` until `#btnLoginInfo` shows or the cap passes; a `._btnLogout` click clears the memory. **Only pages with the site header** (`#btnLogin` / `#btnLoginInfo`) may update it; the reader, the community app, `/member` and mobile leave it alone.
- **`watchStyles()`:** re-inserts our `<style>`s if the page removes them. It watches both `<html>` and `<head>`: at document-start there is no `<head>` yet, so the styles hang on `<html>`. Never sync page classes from it: head mutations can arrive while the previous page's DOM is still present.
- **`toggleTheme` / `toggleDim` / `toggleVignette` / `toggleTopButton` / `toggleArrows`:** each saves, applies, logs and calls `registerMenu()`. `toggleTheme` also runs `domPass()` (on) or `undoDomTweaks()` (off).
- **`registerMenu()`:** entries say what a click does. Every toggle re-adds **all** entries, so the order stays fixed. A new setting goes into `entries` with on, off and neutral "Toggle …" labels (the neutral one is used without `GM_unregisterMenuCommand`). `addMenuEntry` falls back to `GM.registerMenuCommand`, the only spelling Greasemonkey 4 has.
- **`matchCombo` / `handleKey`:** **one** capture-phase `keydown` listener on `window`; do not add more. Theme: Alt+Shift+T / Ctrl+Alt+D. Dim: Alt+Shift+N / Ctrl+Alt+Shift+D. Vignette: Alt+Shift+V / Ctrl+Alt+Shift+V. Scroll-to-top: menu only. Ctrl+K / ⌘K (`searchKey`, theme on, pages with `#header`): into the header's search bar; Esc leaves it. It ignores IME composition, `e.repeat` and AltGr text (Windows sends AltGr as Ctrl+Alt, so Đ / ð must not toggle; a non-Latin letter such as в still works).
- **`episodeKey`** (the **← / → episode keys** setting, `KEY_ARROWS`, **on by default**, the user's call, December 2026; a stored "off" stays; menu only): a branch of `handleKey`, after the search bar's (`searchKey`, Esc in the field). On `/viewer` pages of both sites, a bare ← / → clicks the site's own `a._prevEpisode` / `a._nextEpisode` (both sites use these classes; a disabled end is a `<span>`, so nothing happens). Never with a modifier (Alt+← is Back), never while typing or inside a widget that uses the arrows itself (`OWN_ARROWS`: fields, media, menus, tab lists, the emoji picker), once per press. It reads `composedPath()`, not `e.target`: in a shadow root the target is only the host, so ← / → in the emoji picker's search left the page and lost the comment. It works with the theme on or off, like the dim. Checked by `key-checks.mjs` / `reader-checks.mjs keys`.
- **`routeBodyClass()` / `syncBodyClasses()`:** set `body.wt-viewer` (`…/viewer`), `wt-detail` (`…/list?title_no=`) or `wt-home` (`/<lang>/`, originals, genres, ranking, search) from the URL before first paint, on www only; a DOM check at DOMContentLoaded corrects them.
- **`tuneContestBanners()`:** marks light `.contest_banner` creatives with `data-wt-light`.
- **Category rows** (`tagCategoryRow()`, `setCategoryRow()`, `closeCategoryRow()`): rows of categories that don't fit get `data-wt-more` on `.snb_inner`; the categories left out get `data-wt-over` (hidden while closed), and the site's own › button (`._snbNext`) becomes "More categories ▾", which toggles `data-wt-open`. Its text is `data-wt-label` (also the `aria-label`) from `MORE_CATEGORIES`, by `siteText()`; a language without a text gets the word of the site's menu link. The last one left out has `data-wt-over="last"`. The current category always has a place: one that doesn't fit takes the last. Measured as soon as the row is parsed, and again when the selected tab or its series count changes; `ROW_BUTTON`, `ROW_PADDING` and `ROW_GAP` repeat the CSS's sizes, so change them together. Esc is a branch of `handleKey`; clicks are in the click fixes listener.
- **Click fixes listener:** one capture-phase `click` listener, active only while the theme is on. Category rows: the ▾ opens / closes, a click elsewhere closes. Header search button: searches like Enter, or focuses the empty field. Reader toolbar: a click on `#toolbar ._btnOpenEpisodeList` while `#topEpisodeList.unfd` (open) clicks the site's own `._btnCloseEpisodeList` instead (the site binds `#N` to open only; the theme's caret promises a toggle). /canvas sort: a click on `.sort_area._sorting .sort_box a[data-sort]` loads the URL with `sortOrder=<data-sort>` and drops `page`. The site ignores option clicks while its own menu is closed. Genre menu of a ranking card: the site's button only opens it, so a click on `._filterArea .checked[aria-expanded="true"]` becomes a click on `<html>`, which makes the site close its own menu (after its 100 ms delay).
- **`clampSynopsis()`:** clamps a synopsis longer than 9 lines (the tile's padding not counted) and adds a `hidden` `button.wt-summary-toggle` whose `aria-label` is in the page's language (`SYNOPSIS_LABEL`). A short one is marked `data-wt-clamp="0"` once the page has loaded and isn't measured again.
- **DOM-pass helpers:**

  | Helper | What it does |
  |---|---|
  | `tagCommentAvatars()` | Stamps `data-wt-initial` and `data-wt-hue` on `.wcc_CommentItem__inside`. |
  | `tagReplyToggles()` | Stamps `data-wt-replies` on reply toggles. |
  | `fixSearchHighlights()` | Strips the newline text node after a `<strong>` search match. |
  | `upgradeRankingThumbs()` | Loads the reader's ranking covers at `type=a210` (the CDN has no `a160`) in a detached `Image()` and swaps the `type=a92` cover only once that has loaded. **Never set `src` straight away:** in the user's Firefox the large request fails (cause unknown, not reproduced in a clean profile), and all ten covers stayed empty. `data-wt-thumb` holds the address already tried. |
  | `tagGenreLabels()` | Adds `g_*` classes from the label text and records them in `data-wt-genre`. |
  | `tagPatronAmount()` | Sets `data-wt-zero` on a "$0" amount. |
  | `trimBioCut()` | Community app only: drops the half word a folded creator bio was cut on (react-lines-ellipsis cuts letter by letter), keeping the original in `bioCuts`. Text without spaces between words (Thai, Chinese, Japanese: `NO_WORD_SPACES`) is left alone: the last space can be the start of the bio. |
  | `darkenEmojiPickers()` | Puts `EMOJI_NAV_CSS` into each emoji picker's shadow root (`shadowStyle()` adds or removes a `<style>` there with the theme). |
  | `addEpisodeNav()` | Once parsing is done: inserts `#wtEpisodeNav.wt-ep-nav` (previous / next episode cards) before the end card (`.viewer_info_area`), `hidden`, from the toolbar's links (address and translated name; no episode title). |
  | `moveCreatorNote()` | Once parsing is done: moves the creator card from the comments to just before the end card, into a `.comment_area.wt-creator` of its own (the site's rules and ours for it start with `.comment_area`). `restoreCreatorNote()` puts it back. |
  | `tagWeekdays()` | Stamps the full weekday name (`data-wt-day`) on Originals' tabs, from `Intl.DateTimeFormat` in the page's language. The Thai edition says `lang="th_TH"`, which Intl rejects by throwing: the tag is normalised, and an unusable one keeps the short names. |
  | `tagSeriesCount()` | Originals / Categories: copies the series count onto the selected tab (a `hidden` span only theme CSS shows) and marks the original `data-wt-moved`, which hides it visually. |
  | `tagEpisodeStrip()` | Once per strip, after parsing (the list is still growing before): stamps the reading progress on `#bottomEpisodeList` and `#topEpisodeList`, `data-wt-pos` ("97 / 408": the `a.on` item's place in the list / the `<li>` count; the same number as the site's `#N`) and `data-wt-progress` (0–20, the bar in 5 % steps). On `#bottomEpisodeList` only, it also copies the series title from `#toolbar .subj_info .subj` into `data-wt-series` (the site's own text, in the page's language). |
  | `darkenConsentBanner()` | Puts `CONSENT_CSS` into the consentmanager.net cookie banner's open shadow root (`#cmpwrapper`); both screens (welcome, Cookie Settings). Colours only: Reject stays the quiet button and Accept / Save the strong one, as on the light banner. |

- **`domPass()`:** runs the helpers above plus `tuneContestBanners()`, and `clampSynopsis()` once parsing is done, only while `themeActive()`. One MutationObserver on `<html>` from document-start drives it at most once per frame (rAF), skipping records about the preloader bubble; it runs again at DOMContentLoaded. A script injected after that event (document-start is only a best effort) runs `syncBodyClasses()` and the pass at its own end.
- **`undoDomTweaks()`:** removes the added `g_*` classes and the emoji and cookie-banner styles, restores trimmed bio text, closes the category row and puts the creator card back. The leftover `data-wt-*` attributes, the hidden synopsis button, the series count on the tab and the hidden episode cards have no effect without the theme.

**There is no SPA handling.** Every www route change, including episode links, is a full page load. `scheduleSpa`, `_navGen`, `onSpaNav` and the history / navigation hooks were deleted; don't re-add them.

## Global rules

### JS

- **DOM changes happen only while the theme is active,** and anything visible without the theme is reverted in `undoDomTweaks()`. For example, the synopsis button is inserted `hidden` and only theme CSS shows it.
  - Why: the deleted `fixViewerBanners()` and `styleCarouselArrows()` broke this. One erased the Report pill's style; the other left a stray chevron with the theme off.
- New DOM tagging goes into `domPass()`: no new observers, no `setTimeout` retry loops. Each step must be cheap (plain-class queries) and idempotent.
- **Never inject English-only text.** The same markup serves every language edition. Restyle the site's own translated strings and use icons. Our own words (accessible names, and "More categories", the user's wording) come from a table with all seven languages, read with `siteText()`: the site's `lang` is `in` for Indonesian, `th_TH` and `zh_TW`.
- **The site toggles `display` inline on many elements.** A rule that forces `display` needs a `[style*="none"] { display: none !important }` guard. Examples: `#btnLogin` / `#btnLoginInfo`, `#continueRead`, `.age_text`, the Popular By Category lists, account buttons, `.patron_info p`, `.my_wrap` edit mode.

### CSS

- **Where CSS lives:** theme CSS is only in `palette` / `theme`. `dimCss` and `topBtnCss` have their own `<style>`s, so their toggles never re-insert the theme. `EMOJI_NAV_CSS` is the only other CSS; it uses `var(--wt-…)`, which inherits into the shadow root. No `GM_addStyle`, no inline styles.
- **`!important` on every override of site CSS,** except custom-property definitions, properties a theme animation drives (an important declaration beats keyframes) and UA-only properties (`accent-color`, `scrollbar-*`).
- **Edit the existing rule before adding one.** Keep rules under their page's banner comment.
- **Comments say WHY:** what broke without the rule, and "the user's call" for design decisions. Read the comment above a rule before you change it; most component specs live there. Never put version numbers in comments.
- **No global inversion.** The theme never filters comic panels; only the optional dim does.
- **The generic rules box everything.** `button, .btn, input[type=button|submit]`, inputs, `a` / `a:hover` (`--wt-link` blue) and `h1–h6, p, label, em, strong, …` (`--wt-text`) all apply site-wide, so a component with its own look must reset them. Button-like anchors are already excluded from the `a:hover` blue.
- **Never override site-wide timing** (`* { transition-duration }`), not even for reduced motion. The reader's episode-strip thumbnails lazy-load from JS that waits for the site's transitions.
- **Centre icons on the capitals, not the line** (the user's call, December 2026): capitals sit 0.5–2 px below the middle of their line, more with larger text, so a flex-centred icon looks too high. Nudge it with `margin-top` and measure (within 0.75 px). Measure pixels in a screenshot, at 1× and 2×: positions calculated from boxes hid errors up to 1 px. The green section bars follow the same rule (`margin-top` on their `::before`).
- **Draw chevrons:** a rotated 6–7 px box with `border-top` + `border-right`, or a `--wt-ico-chevron-*` mask. Text glyphs never centre in a pill; none are left (`.lk_more .ico_arr::after`, the last one, is a border chevron now).
- **Site sprites live on `::before` / `::after`** (pager arrows, verified badges, rank digits). Reusing such a pseudo-element means resetting `background`, `width`, `height` and `margin`.
- **`:visited` can only change colours.** A read / unread difference must be a colour of something present on every row.

## Performance rules

Before the October 2026 audit, every DOM change restyled the whole document (reader: about 5,300 elements, about 29 ms per change). Check every new selector against these rules.

- **No page-level `:has()` gates.** That means no `html:has()`, `body:has()` or `:root:has()`, and no `:has()` on a page container (`#wrap`, `#content`, `.cont_box`) in front of a descendant.
  - Put page state in a JS-set attribute or class (`html[data-wt-dashboard]`, `body.wt-*`) or use a server-rendered id: the reader layout uses `#_bottomDisplay > …`.
  - `html:has(.logo_dashboard)` restyled every page on every DOM change. `.cont_box:has(> .aside.viewer) …` restyled about 920 elements per comment change.
- **`:has()` goes in the subject** (`.a:has(> .b) { … }`), with a tight argument: `> .child`, `+ .sibling`, a class.
  - A non-subject `:has()` is acceptable only on a small component root (comment item, `.wcc_Editor__editor`, `.section_header`).
  - Avoid attribute arguments: they make Blink's pre-filter pass for nearly every insertion.
- **No featureless subjects** (`*`, `> *`, bare `::before` / `::after`, `::first-line`) under `[class*=]` or `:has()` ancestors. Each class change then restyles the whole subtree.
- **Use plain classes.** WCC names are unhashed: write `.wcc_X__y`, not `[class*="wcc_X__y"]`. Keep `[class*=]` / `[class^=]` for real prefixes (`ico_`, `txt_ico`, `g_`). No new `[class*="btn_"]`-style patterns. The community app's hashed names come from the `cm` table (see [Community app](#community-app-pcommunity)).
- **No long `:is()` subjects:** a 20-argument `:is()` lands in the universal bucket.
- **No `backdrop-filter` on repeated elements** (badges, discs, tiles), the user's B4 call: use an opaque or high-alpha fill. Blur stays only on single large surfaces: the login backdrop, the community top bar and tab bar, and the popup dim.
- **No infinite animations,** and no `!important` on an animated property.
  - The neon "breathing" never showed (an important `box-shadow` beats keyframes) yet repainted every frame, so it was removed (B1).
  - The only infinite animation is the Like flame's flicker, and only while hovered.
  - Animate `opacity` / `transform`.
- **Keep large blurs off tall surfaces:** the comic strip has one `0 16px 40px` shadow. The old halo was about 90 % of the reader's scroll raster cost (B2).
- **Skip off-screen animated content:** `.wcc_MediaContent__imageWrapper` uses `content-visibility: auto` (comment stickers' SMIL loaders).
- **Gate structurally.** Anything needed at first paint must not wait for a late JS class. Never use a CSS `:has()` fallback for page type: Webtoons briefly gives `#content` the class `viewer` on other pages.
- **Measure:** `perf.mjs` / `perf-report.mjs` before and after; `style-diff.mjs` to prove a refactor is invisible.

## Colour and accessibility

### Palette roles

- **Surfaces:** `--wt-bg #15171a` is the page and `--wt-bg-elev #22262b` the cards. `--wt-bg-elev2`, `--wt-bg-hover` and `--wt-bg-input` are controls.
- **Text:** `--wt-text`, `--wt-text-body` (`#d2d6dc`, long text), `--wt-text-dim` (secondary). `--wt-text-read` (`#9aa1ab`, ≥ 4.74:1 on every surface) is for small muted text. `--wt-text-mute` (`#979ea8`, ≥ 4.57:1 on every surface) is the faintest text colour and stays a shade under `--wt-text-read`. Any new grey for text must also clear 4.5:1 on `--wt-bg-hover` (`#30353c`).
- **Green:**
  - `--wt-accent #00d564` / `--wt-accent-soft` mark selection and hover.
  - Primary buttons are the **key**: white text on `--wt-key` (`#157f45 → #0f6a39`), hover `--wt-key-hover` (`#18874b → #127843`), edge `--wt-key-edge`.
  - White must be at least 4.5:1 on every stop (B5). No `brightness()` on key hovers.
  - Never black text on bright green (the user rejected it).
  - The current choice is the **key** too, everywhere: the main menu, sort switches, a ranking's genres, home tabs, the pager's page, the ranking cards' genre. White text on `--wt-key` with a `--wt-key-edge` ring, no glow (the user's call, December 2026: green text on a green tint was hard to read; a grey pill for the sub-menus was tried and looked bad). **The sub-nav is the exception:** a white name over an `--wt-accent` line (see Sub-nav), since the key in three rows under each other made the levels look alike. The other choices are bright `--wt-text`, never dimmed (the user's call: grey names looked switched off). The tint with `--wt-accent-soft` text stays for hovers and states such as Subscribed.
- **Amber** (`#ffc233`; text on amber `#fff1d0`, hover `#ffd666`) means "heads up": NOTE, age-rating notes, the NOTICE chip, hiatus, TOP comments, the CANVAS reader age strip. Keep it off actions, except the user's picks: the profile Follow key, Redeem Free Coins, the comment send icon, the header's search button, MORE CATEGORIES and Subscribe (Originals' series pages and the reader's end card).
- **Coral** is Patreon. The **orange flame** (`#ff6a24`, core `#ffd25e`) is likes. **Red** is destructive or a downvote.
- **`::selection`** is blue `rgba(84,140,230,.5)` with white text (the user's call).
- **Gone:** `--wt-text-on-accent`, `--wt-name`, `--wt-heart`, `--wt-neon`, `--wt-neon-dim` and `--wt-flower` were removed.
- Run `palette-contrast.mjs` after any token change.

### Accessibility rules

- **WCAG AA** (B5): 4.5:1 for text, 3:1 for focus indicators and UI parts.
- **Focus ring:** `:focus-visible` gets `outline: 2px solid var(--wt-text-read)` with a 2 px offset. A component that removes the outline draws its own at 3:1 or better (for example, the comment menu's green left bar).
- **Reduced motion:**
  - The `@media (prefers-reduced-motion: reduce)` block sits near the top of `theme`, so **every selector in it starts with `html`** to outrank the later `:hover { transform }` rules.
  - Every motion the theme adds needs an entry there, with the exact selector, including `:focus-visible` variants.
  - Rotated chevrons keep `transform: rotate(45deg)` there, not `none`.
- **Forced colours:** the theme switches off (`themeActive()`). Don't add a `forced-colors` block.

## Page gates and scoping

| Gate | Set by | Used for |
|---|---|---|
| `body.wt-viewer` / `wt-detail` / `wt-home` | `routeBodyClass()` (URL, before first paint) + `syncBodyClasses()` | vignette, reader-only rules, `topBtnCss` |
| `html[data-wt-dashboard]` | path at document-start, never changed | Creator Dashboard |
| `html[data-wt-mobile]` | host at document-start, never changed | every mobile-site rule (the "Mobile site" block at the end of `theme`) |
| `html[data-wt-vignette="off"]` / `[data-wt-auth="pending"]` | `applyVignette()` / `watchLoginState()` | vignette off / hide LOG IN |
| `#_bottomDisplay` (server-rendered) | site | reader rankings row + comments layout |
| `#app.${cm.BaseLayout}_container` | site (hashed, `cm` table) | community app |
| `.wcc_App__root`, `#wcc_root`, `.wcc_layout_mobile` | WCC | comments, post pages, mobile comments |

### Mobile site

`routeBodyClass()` sets nothing off www, so no `body.wt-*` rule applies on `m.webtoons.com`. The site-wide rules (page background, text, links, buttons) do apply there; the mobile site's own surfaces are themed in the "Mobile site (m.webtoons.com)" block at the end of `theme`, every rule prefixed `html[data-wt-mobile]`.

- **Why the block exists (October 2026 phone report):** text colour inherits but background doesn't. The site-wide rules made the mobile site's text light while its own white bars, footer, sheets and pills kept their backgrounds (1.03–1.25:1), and its dark text and black sprites landed on our dark page. Findings and the before / after audit: `docs/issues/mobile-dark-2026-10/FINDINGS.md`.
- **The fix is per surface, not per text:** give a mobile surface the desktop tokens and the light text inside needs no rule. A new mobile component gets a surface rule first; text rules only where the site sets its own dark colour (`.list_trending .subject`, `.downapp_area2.viewer span`).
- **Black glyph sprites** (search, menu, home, ⓘ, ⋮, chevrons, TOP) are inverted on the glyph's own element or pseudo-element, never on artwork. Multi-colour sprites (the /more tiles, category discs) use `invert() hue-rotate(180deg)` so their green stays green. Glyphs the palette has a mask for (chevron, mail, Apple, X) are masks.
- **Green calls to action** (Read Episode 1, Download, Log In, end-of-episode Subscribe, app buttons) are the desktop key, the user's call; their `:hover` is restated against the global `a:hover` blue.
- **Don't touch:** the panel wrappers `.flick-ct._imageWrap` (white behind transparent-PNG panels), the last-panel studio credits, cover badges, the `.banner_discover` backdrop (matched to its creative).
- **Mobile footer social buttons** share the desktop `#footer .foot_sns` rules (listed beside them).

Desktop rules that leaked broke mobile, so these scopes must stay:

- **Header menu:** `:where(#header) .lnb …` / `#header .lnb …`. On mobile, `.gnb` / `.lnb` are the mobile header, which has no `#header`; desktop sizing pushed its MY tab off-screen.
- **Pagers:** every generic pager rule starts with `div.paginate`. The mobile reader toolbar is `span.paginate` (◀ #N ▶) and keeps the site's styles.
- **`.btn_sns`:** never style it bare. Mobile draws its reader share icons and the creator sheet as `.btn_sns` sprites.
- **Home section headers:** `.section_header…:where(:not(.main_content_wrap > *))`. Mobile headers are 42 px children of `.main_content_wrap`. The unscoped `.main_section_tab .button` only styles the mobile tabs.
- **Comments (`.wcc_layout_mobile`):** the desktop geometry left a 182 px text column on a phone. Mobile uses 18 px panel padding, a 36 px avatar in a 46 px column and 16 px text; replies have 30 px avatars and the rail at `left: 17px`; TOP blocks are inset −10 px; the logged-out composer hides WCC's bare send button.
- **The mobile header and the app popups are dark** (the user's call, October 2026; they used to be left as the site's look).

## Component invariants

Each rule's comment holds its full spec. These are the constraints a session must not break.

### Stacking, vignette, popups

- **Vignette:** `html:not([data-wt-vignette="off"]) body.wt-*::before`, fixed, `z-index: 9999`, `pointer-events: none`.
  - It shades **only the empty margins** of the 1200 px column (B3): `--wt-vig: max(0px, min(50% - 600px, 100% - 1300px))`.
  - It uses `%`, not `vw`, because of the scrollbar; the second term handles the 1400 px page scrolled sideways.
  - It lives in the theme CSS, so it goes away with the theme.
- **Painting above the vignette** needs `z-index: 10000` and a way out of `#container`, which is a `z-index: 10` stacking context.
  - `.snb_wrap`, `.tool_area` and `.go_top` are 10000. The desktop `#header` is 10001, so its search list and account menu open over the sub-menu.
  - The reader and the listing pages set `z-index: auto` on `#container` (`body.wt-viewer`, `body.wt-home`); otherwise that `z-index: 10` box holds the toolbar, or the sub-menu and its panel, under the shading.
  - /search's own box (`.big_search`) lies outside `#container`: it is 10000 and both rows there are 9999, or they cover it.
  - The Top CANVAS filter panel is 10001 with `isolation: isolate`;
- **Confirmation popups (`.ly_area`):** `.ly_area .ly_cont` is `#000` in the base. Recolour the text and hide the `.ico_arr` pointer. Never set `display` on `.ly_area`: the site opens it by adding `.on`.
- **Mature notice:** `.ly_wrap .ly_box:has(> .ly_adult)` is a dialog card with an amber badge, No as glass and Yes as the key. Its dim is one layer, `#_dimForPopup.ly_dim` (.72 plus blur); `.bg` stays transparent as the click target.

### Header and sub-nav

- **Selected menu item:** `#header .lnb a[aria-current="true"]`. The old `.gnb .on` never fires, and `.gnb` is the mobile list.
  - The solid green key with white text and icon (the user's call, December 2026; it replaced the green line, which replaced the neon sign). No glow, no animation.
  - Its text is in an `<h1>`, so keep `#header .lnb a[aria-current="true"] h1 { color; font-size; font-weight: inherit }`.
- **Header rhythm:**
  - One centre line, one face (system-ui), 48 px tiles on both sides. Hover is a light tile with white text.
  - The menu is 19 px / 700 `--wt-text` with a 20 px `--wt-accent-soft` icon (the user's call: 17 px grey text looked flat, dead and small). Icons are masks picked by the link's `href`, so they work in every language.
  - The bar has a static green radial light behind the logo and no line at its foot (the user's call: a green one looked out of place); `.lnb` stays transparent.
  - **Room:** the content is at most 1400 px wide. es has no menu icons and fr tighter tiles; es and fr have no icons on the right; under 1440 px both sides drop them. The account name is capped (158 px; es / fr 148, narrow 140). After a size change, check all seven languages with a long name: English logged in is the tightest (39 px between the groups).
- **Header right side** (the user's call, December 2026: the same style as the left, after pills and outlines looked like another site):
  - Shop, creators, dashboard, `#btnLogin` / `#btnLoginInfo` are one shared rule: tiles one size smaller (15 px / 600), a green icon in the left padding (`::before`), no box, no divider. `inline-block`, because a flex box can't end its own text in "…".
  - Style `#btnLogin`, never `.link_login`, which the logged-in `#btnLoginInfo` shares. Both need the `[style*="none"]` guard. `#btnLoginInfo` is not uppercased (it shows the user's name).
  - **Account menu** `#layerMy`: opens under the name, on hover. The site closes it as soon as the pointer is on neither, so its `::before` bridges the 6 px gap; keep it. The site never sets `aria-expanded` back to false, so "open" is `.ly_loginbox.on`. Row icons go by `href`; Logout is under a hairline and red `#ff8a8a` (the user's call), as Account's Delete.
- **Header search bar** (the user's call, December 2026: a long open field instead of the small icon): the site's own `.search_area`, always shown under the right-hand items and as wide as they are. The bar is 44 px, the items 40, and `.header_right` has 48 px of bottom padding, so the header keeps its 108 px.
  - The site's script runs it unchanged (`.on`, the list, Enter). Its list (`.ly_autocomplete`) shows only with `.on` and focus or hover: the site leaves it open when a field with text loses focus.
  - **Look** (the user's pick: a dark field on the dark bar went unnoticed): a light grey field (`#3d4550`) with bright 16 px text, and the site's own `.btn_search` at its right end, amber `#ffc233` with a dark glass (the user's pick: the green key had 1.9:1 against the field, amber has 6:1). The site's click on it empties the field, so the click fixes listener takes it: with text it sends the site's own Enter (a `keyup`), without it focuses the field.
  - Scope every rule to `#header`: /search has a second, large box with the same classes (`.big_search`), bare until it's in use.
  - `.search_cont` is placed from `.header_right`, so `.util_cont` must stay `static`. The account menu needs its `z-index: 2`, or it opens behind the bar and closes on the way down.
  - The hint (`::after`) says "Strg K" in German and ⌘ K on a Mac (`html[data-wt-mac]`), and goes while the field is in use. `min-width: 380px` is for German, which has only two items.
- **Sub-nav:**
  - **On the page** (the user's call, December 2026, after a dark strip with too much room and one block with the header, which looked bad): `.snb_wrap` is see-through, with no block, edge or shadow, and the names stand close to what they switch. MANGA Plus, Lezhin and Tapas do the same.
  - **No line** under the sub-menus (the user's call).
  - **Heights:** rows 52 px, /search's tabs 46 (its first row 60, for its box); the content follows 9 px below (14 under /search's tabs; the /canvas lists' `.cont_box.v2` 72), which makes 20 px both between the header and the capitals and between the green line and the content.
  - **Sizes:** names are 18 px (the user's call: the site's 16 px looked small; the main menu has 19). After a size change, check that the line is still 5 px under the capitals.
  - Tab hover is a pill on `.snb_tab::before` (`inset: 8px -12px`, `z-index: -1`, the tab `isolation: isolate`): a soft green with a thin edge under white text (the user's call: the light grey one was dull).
  - **Selected tab** (the user's pick, December 2026, after the green key, a green tint and a grey pill): a white bold name over a 3 px `--wt-accent` line, 5 px under the capitals and as wide as the name alone (the user's call: at the bar's foot it read as part of the border, and it ran under the count). The tab is a grid of three content-wide columns (name in 1–2, count in 3; Completed's tick in 1), and its `::before` is placed in the grid's lines, so no script measures it; the hover-pill rules skip `.is_selected`. /search's tabs (`.type_sub`) get it too.
  - /search's tabs span the full width too (the user's call).
  - **A ranking's genres** (`.snb_wrap:not(.type_search) + .snb_wrap.type_sub`) are the first row of the covers' card, in the sort switch's look (the user's call, December 2026: as a second row of names the page had two menus that looked alike; a green outline didn't help). CSS only: the row stands 33 px below the first one, and the card moves up behind it (`margin-top: -72px; padding-top: 105px`; both follow from the row's 48 px and Originals' spacing). The spare room is shared out, so long names keep their line; 13 English genres at 15 px are the tightest (8 px a side).
  - A row that fits (weekdays, rankings: `.snb_wrap:not(.type_sub) > .snb_inner:not(.type_scroll)`) spans the covers' 1200 px in equal tabs (the user's call). Weekdays show their full name (`data-wt-day`); Completed is set apart by a divider and a tick. A scrolling row (`.type_scroll`) clips, so it gets 12 px side padding for the first and last pill.
  - The selected tab carries the list's series count (`.wt-tab-count`, from `tagSeriesCount()`) in a light glass badge of its own (`rgba(255,255,255,.14)`, white digits), so it doesn't read as part of the name (the user's call).
  - Colour rules start `.snb_item .snb_tab`: `a:visited` outranks a single class, which turned opened tabs white.
  - Never `font-size: inherit` on the active tab: its `<li>` is 12 px.
  - **A category row that doesn't fit opens** (the user's call, instead of the ‹ › slider): `[data-wt-more]` shows only the categories that fit whole, spread over the full width, and a "More categories ▾" button at the row's end (the user's calls, December 2026: a name cut in half looked broken, a bare "+17" was small and didn't say what it opens). It is in capitals (CSS only), amber on dark amber, so it gets noticed (the user's call), and 236 px wide in every language (French is the longest); `ROW_BUTTON` is that plus 16, and `.snb::after` that less 12. The ▾ is the button's own `.blind` span; `[data-wt-open]` wraps the rest into a panel of 5 columns under the row, in the page's colour. The list lies over the row and is see-through there; its background and 1 px edge start at 52 px, the row's height, 12 px outside the row on each side (around the names the edge drew a box). Closed and open lay out the first line alike (`::after` keeps the button's place), so nothing shifts. The list is absolute, so the page never moves. Both site arrows are hidden otherwise.

### Search, notice, footer, banners

- **Recently viewed** (`.recently_area`, right edge): the episode number is a badge on the 84 px cover (the user's call), and title, covers and the tab's arrow are centred. `.recently_cont` must stay 114 px wide in all: the site slides the closed panel out by exactly that. The site's script fixes the list's height, so it needs `height: auto`. Its grey filler tiles are hidden once there is history.
- **Search:** in the header, see "Header search bar". On /search, `.search_area` is the panel (boxing `.ly_autocomplete` too stacked frames).
- **NOTICE:** rules need `#noticeArea`, or `#footer a` outranks them. The chip is amber.
- **Footer:** hover rules need `#footer` in the selector (ID weight). Facebook / Instagram / X / YouTube are mask buttons; filtering their disc sprites gave blank discs.
- **`.contest_banner`:** the anchor is transparent (the site's guessed strip colour mismatched the creatives) and **must not clip**, or the rounded `<img>` card loses its shadow.

### Listing pages (home, /originals, /genres, /ranking)

- **Cards:** card grids are flat tiles in one elevated section (`--wt-bg-elev`, no border, soft shadow, 16 px radius).
  - Hover darkens the cover (`brightness(.7)`) and turns the title green. No per-card lift or shadow: two elevation layers read as "double volume".
  - `.view_count` / `.grade_num` are always green, like the heart.
- **Rank numbers:** `.ranking_number_N:before { content: "N" !important }` for N = 1–30, unscoped (home and /rankings). The sprite stops at 10, and /rankings goes to 30.
- **Rank changes** (`.trending.up` / `.down`): drawn triangles, green up and blue (`--wt-link`) down; the site's grey one vanished on dark, and the user found red too alarming. Also on the mobile home page.
- **Home section headers** (desktop only):
  - 26 px title behind a green bar, `.button_view_all` bold text with a chevron and no box, like /canvas's "more ›" (the user's call: a pill beside the ‹ › capsule was one box too many), `.main_section_tab` glass pills, the selected one the green key. The tabs share the row's full width equally (the user's call); a tab is never narrower than its name, so long names wrap.
  - The selector `:not(:has(> .series_count))` leaves the /originals header alone.
- **/originals header** (`.section_header:has(> .series_count)`):
  - The shared sort switch over the full width; the count sits on the selected tab (the user's call, December 2026). With no selected tab the count stays above the switch, a quiet note (the user found a large one too loud).
  - The header wraps (`height: auto`).
  - Scope everything to `.section_header`: `.sort_area` is also the /canvas dropdown.
- **Genre colours:** `.genre.g_*`, `.g_*` and `a.g_*`, lightened for AA. The grey fallback is `.genre:not([class*="g_"])`.
- **Sort dropdowns** (`.sort_area .checked` + `.sort_box`): the open state keys off `[aria-expanded="true"]`, never `:focus`.

### /canvas

- **Two DOM families** need parallel rules: home is `.discover_*`; genre lists are `.challenge_cont_area > .challenge_lst > ul > li > a.challenge_item`.
- **List layout:** 800 px grid card + 24 px gutter + 296 px rail; the banner, Top CANVAS and Up & Coming are the rail's width, **16 px apart** (B8; `.aside.challenge .ranking_lst.viewer { gap: 16px }`). `.challenge_cont_area` needs `box-sizing: border-box` (or the rail drops below) and `overflow: visible` down the list; `.ban_area` needs `aspect-ratio: 1` (its image is absolute).
- **Covers:** `.img_area` is the rounded, clipped box, never the anchor (that clipped the text). Hover is darken + green title, as on every listing page; a zoom + ring was rejected.
- **Sort switch, one look for three markups** (the user's call, December 2026): `.section_header .sort_area` (listing pages), `.detail_sort_area .sort_area` (a series' episodes) and `.sort_area._sorting .sort_box` (/canvas lists). It fills its row in equal 40 px options (the user's call: a compact one left the row empty), the green key with white text on the current one and bright `--wt-text` 15 px on the others (the user's call: dim grey was hard to read); on a series page `.detail_sort_area` itself is the frame, and "N Episodes" (17 px, green bar) and the two options are its three equal parts (the user's call: a heading on its own row left the row empty, beside a separate switch it looked out of place); edit the shared "Sort switch" rules. On /canvas it is the site's dropdown shown open (option `<ul>` always shown, trigger hidden) and the JS listener navigates; its resets stay in the CANVAS block. Scope it with `._sorting` so the `._filterArea` dropdown keeps its rules.
- **Genre labels** on lists and the rail get their `g_*` class from `tagGenreLabels()`.
- **Home:** the intro line (`.canvas_guidetext`) is a slim green-tinted banner, 1168 × 52 px like the cards, centred, 20 px from the menu's green line and from the first card, desktop only (the user's call: as plain text it read as part of the menu). The site fixes its wrapper's height, so ours is set too. `.discover_lst` is a 6-column grid; Popular By Category hides the other genres inline, so it needs the `[style*="none"]` guard. The cards grow outward (−24 px side margins) so the site's tiles keep their place, 24 px apart. Its categories are equal pills over the full width, each on a faint wash of its own colour (the user's call); on that wash some genre colours fail AA, so the pills have lighter shades of their own. The intro line (`.canvas_guidetext`) is bright 19 px / 600 text (the user's call: thin grey went unread).
- **On a phone** the intro line keeps the site's size: every size rule for it starts `html:not([data-wt-mobile])`.
- **"Recommended series":** never change the 1130 px `.discover_spot_rolling` width (the flicking JS pages by it). Prev / dots / next are the shared carousel capsule (below). Hover only darkens the cover: no ring (a white ring read as one more line; the user's call). Its heading keeps the green bar like every section heading (the user's call); the current page dot is white.
- **Carousel capsule** (one shared block, the user's call, December 2026): `.discover_spot .paging`, `.challenge_spot_inner .paging` (reader round-up) and the home page's `.carousel_wrap .carousel_paging`. ‹ | dots | › on the title row, 40 px tall, 88 × 38 px segments like the reader's pagers, neutral hover, white current dot.
  - **Home:** placed from `.main_section` (`.carousel_wrap` is `static`), since a tab row can sit between title and covers. `.section_header` keeps 190 px free for it, only while an arrow is shown.
  - **Home, ends:** the site hides an arrow with inline `display: none`. We show its chevron dimmed, but the button stays `visibility: hidden`: a focusable one made the site's carousel throw on Enter. Both hidden: no capsule.
- **Cover chips:** `.badge_discover` is a solid `#14171b` chip. The status sprites beside it (`.discover_badge_area > [class^="txt_ico"]`: END, hiatus) are white discs, inverted to dark (`invert(.9) hue-rotate(180deg)`, then `brightness(1.7) saturate(1.6) contrast(1.15)` so END reads bright green: the user's call; the profile's END badges use the same chain). `.badge_new*` gets the gold filter chain (`brightness(.62)` → sepia → saturate, no hue step) with a trailing `drop-shadow()`, since a box-shadow would be filtered. `.badge_up*` must **not** be filtered.
- **Weekly round-up** (`#_challengeRoundUp`, in the reader): never change the 1032 px `.challenge_spot_rolling`, 188 px tiles or 23 px gaps (the carousel relies on them). Its pager is the shared carousel capsule (see /canvas), 82 px in, at the last cover's edge. The card is `.challenge_spot_inner` (1200 px, 84 px side padding); the viewport clips, so hover rings are inset.

### Ranking cards (reader sidebar + /canvas rail)

- **One component** for Trending & Popular, Top Originals, Top CANVAS and Up & Coming: `.ranking_lst.viewer > .lst_area`, styled only in the "Ranking sidebar cards" block. **No id-scoped rules** (`#challengeGenreRanking`, …): they made Top CANVAS differ from Up & Coming (B7). Never wrap a card in JS elements.
- **Green bar:** every card's heading has it (`.ranking_lst.viewer > .lst_area > .title_area h2::before`, one rule for the reader and the rail; the user's call). COMMENTS has none.
- **Genre menu** (`._filterArea ._filterLayer`, the user's call, December 2026): a grid with every genre visible, 3 columns / 460 px in the reader, 2 / 264 px in the rail, never a scrollbar. Dots come from `._filterItem[data-filter]` (`--wt-g`, the `.g_*` colours; an unknown value is grey); the current one is the key. Sentence case by `lowercase` + `::first-letter`, so the links stay `display: block`. Only `.on` may set `display`: the site opens the menu with that class. The history page's `.sort_box` keeps the plain list.
- **Header:** the link is stretched over the h2 (`z-index: 1`). /canvas headers are a `<span>`: no pointer, no hover cue, and no `.ico_arr1` chevron (it promised a link; hiding it also makes room for the green bar and a long genre pill such as SUPERNATURAL in the 262 px header).
- **Rail rows** (all `.aside.challenge`-prefixed): the episode list's tiles (`.025` surface, 6 px apart, `.055` + green hairline on hover); the rank is the reader's solid `#14171b` badge on the 60 px cover's corner (`.num_area` absolute in the `position: relative` link); titles clamp to 2 lines.
- **Reader:** `#_bottomDisplay > .aside.viewer` (`order: -1`) puts the cards in a row above the comments, each a 5-column grid of covers with solid `#14171b` rank badges; `.ranking_lst.viewer` gets `width: 100%`. Every horizontal rule is prefixed `.aside.viewer`, so the rail stays vertical.

### Series page

- **Layout:** `.detail_bg + .cont_box` stays transparent (or the artwork is hidden). `.aside.detail` is pinned at `box-sizing: border-box; width: 389px`: any wider and it drops under the list.
- **Pager** (`div.paginate:not(.v2):not(.episode_lst *)`): stays `display: flex` (`block` turned the sprite `::before` into a full-width line); no `position` / `clear` rules; hover is `a:not([aria-current="true"])` so the current page keeps its pill (the green key, white digits); idle pages and arrows are 36 px glass pills with bright 600 digits (grey digits were easy to miss, the user's call); the hide rule is `> :not(.blind)` so the accessible names survive.
- **Episode rows** (`li.detail_list_item > a.detail_list_link`):
  - Rows are faint tiles (`.025`) with no dividers.
  - The title is 19 px, capped at `30ch`. On hover it unwraps to 3 lines × 24 px, which fits beside the 73 px thumbnail, so the row never changes height.
  - `.date` (104 px, right-aligned) and `.like_area` (78 px, left-aligned: the flames stand in one column, the user's call) have fixed widths so the columns align. They are 14 px, weight 400 (likes 600).
  - `#N` (`.tx`) is a solid `rgba(10,12,14,.86)` badge on the thumbnail, not a column.
  - `.thmb` keeps `overflow: hidden` for the zoom.
- **Read state:**
  - The marker is one `.subj::before` dot: green when unread, a grey ring filled `#272b30` when `:visited` (`#2e3237` on a hovered row). Change it together with the row surface.
  - The `:visited` rules tie with the hover rules and come later, so every hover colour is restated as `…:hover .detail_list_link:visited …`.
- **Likes:** a flame drawn as **two masks** (`--wt-flame-mask` + `--wt-flame-core`), so `:visited` can grey it. Never a coloured image.
- **Sidebar:**
  - **Status band:** `.day_info` turns amber when `:has(.txt_ico_hiatus)` (untested live).
  - **Synopsis:** the site's face at 17 px, regular, on a raised tile (`#2c3035`, lighter than the card; the user's call: flat on the card looked dull, a darker recessed panel was rejected). The fill is opaque: a clamped text fades into it through `::after` (a mask would fade the tile), and the clamped tile has no bottom padding, or the seventh line shows in it. The toggle is the tile's full-width foot.
    - Only `.wt-summary-toggle[hidden] { display: block }` shows the toggle; its state is `aria-expanded`.
  - **QR code** (`.aside_install_app`, Originals): the same raised tile, the code at its native 66 px on a white rounded card. Never filter it: phones need black on white.
  - **Buttons, Originals** (`.aside_cta`, rebuilt by the site in late 2026, at the top of the card): `.btn_read` is the green key with ▶ (the site's script swaps "Read Episode 1" for "Continue reading" in place); `.btn_subscribe` is the amber key of the creator pages' Follow, as tall as the read button, and an amber outline with a tick when `aria-pressed="true"` (the user's pick: as glass it looked like the figures' boxes under it). The end card's Subscribe has the same look; the + in the series header and the reader's toolbar keep theirs. The site fixes the block at 317 px, so it needs `width: 100%`.
  - **Read buttons, CANVAS** (`.aside_btn .btn_type7`, the old markup, still live there): a leading icon on `::before`; `.ico_arr21` hidden; labels stay the site's.
    - `#continueRead` needs the `[style*="none"]` guard.
    - When Continue reading is visible, `#_btnEpisode` steps down to an outline.
  - **Patreon:** coral (green is reserved for the read button).
    - `p[data-wt-zero]` hides "$0".
    - `.age_text` needs the `[style*="none"]` guard: Crow Time showed an empty amber box without it.
- **NOTE (`.detail_paywall`):** an amber banner with a megaphone.
- **Header, Originals:**
  - The text sits on an edgeless radial scrim (`.info::before`) with text shadows. **No plate or box:** it hides the cover art, and the site colours the text per cover.
  - Title sizes: `.subj:has(br)` is 38 px everywhere; a CANVAS `long_text` title is 36 px.
- **Header, CANVAS (`.info.challenge`):** the background is a flat colour, so the block is a solid `width: fit-content` card, laid out as a grid (`fit-content` of a wrapping flex row is one line).
- **Header discs:** solid `rgba(12,14,17,.7)`, never frosted (B4). `.btn_favorite.on` gets a `--wt-ico-check` mask: the site's tick is a sprite the fill hid.
- **Creator popup (`.ly_creator`):** entries are flat siblings, separated by `.by ~ .by`. `a.link::after` is the verified sprite, so the hover chevron goes on `.title:has(> a.link)::after`. Empty `.sns_area` holds whitespace: test `:not(:has(a))`.

### Reader

- **Comic strip** (`.viewer_img._img_viewer_area` / `#_imageList`):
  - ONE shadow on the container, `0 16px 40px rgba(0,0,0,.7)`, never per image: per-image shadows seam at every panel join.
  - It keeps a 16 px radius with `overflow: hidden` (B2), which rounds the first and last panels' outer corners; README says so.
  - `width: fit-content; margin: 0 auto` puts the shadow at the image edge.
  - `font-size: 0; line-height: 0` on the container plus `display: block` on `img._images` remove the gaps between panels.
  - Only `.viewer_lst` needs `overflow: visible`.
- **Toolbar columns** (the user's call, December 2026): full-width bar, contents in the 1200 px column (`max(16px, 50% - 600px)` on `.info` and `.right_area`); `.info` is `min(390px, 50% - 226px)`, clear of the centred capsule (up to 420 px wide with "#1234"). Only the series name (`.subj`) is a 44 px glass button (‹, 19 px bold) back to the series page; the episode name stands under it as plain text (the user's call: inside the button it was unclear where a click leads), so both have the full width. Both end in "…".
- **Toolbar:** `.tool_area` is 10000 (needs the `#container` fix); it is 100 px tall, twice the site's height, with everything in it larger (the user's call, December 2026: easier to use). The site hides it while reading. The strip's top padding (100 px, 142 with `.age_limit`), `.age_text`'s `top` and the dropdown's 18 px margin follow from that height: change them together. Icons are 52 px mask discs, the logo sprite is scaled 1.7; `.paginate.v2` (prev / #N / next) is excluded from the page pager.
- **Episode navigator (`.paginate.v2`):** one segmented capsule "‹ | #N | ›" with a 30 px ▾ beside the number, the same chevron as ‹ and › (the user's call, December 2026: a small grey one went unnoticed, a wide flat one under the number looked odd). The container spans the 1400 px toolbar, so the capsule is `width: max-content`, 64 px tall (18 px down to centre it in the bar). Segments are wide so nobody has to aim (the user's call): arrows 120 × 62 px, `#N` at least 150 px, 30 px bold, `user-select: none` (each click selected the number). A second click on `#N` closes the list (the click fixes listener), and the caret turns up while it's open (`.paginate.v2:has(~ #topEpisodeList.unfd)`). Number and ▾ are centred as a pair on the middle line of ‹ › (4 px of bottom padding, and margins on the ▾, whose glyph fills 20 of its 30 px). ‹ and › sit 2–3 px inwards in every capsule, since the round ends made them look pushed out. The site's own margin on `#N` is reset (it put #N 6 px low; no `translateY` nudge). Chevrons are masks. Hover is a neutral tint, never green. The focus ring is inset (−3 px). A disabled end is `span.pg_prev.dim`, dimmed in place. Mobile's pager is plain `.paginate`, untouched. The CANVAS `.age_text` band is amber: its height is the site's 42 px, and the viewer's top padding is sized for it.
- **Previous / next episode cards (`.wt-ep-nav`):** two 84 px links, 800 px wide together like the comic and the end card, between the two (the user's call, December 2026: the strip's ‹ › only page its covers). The arrow is a bare 44 px chevron (`::after`) at the outer edge, the label (22 px, as the site writes it) centred in the whole card: the arrow is absolute and both sides keep 62 px for it (the user's calls: a chevron in a circle read as a button inside the button; centred beside the arrow, a lone card's label sat off the middle). Next is the green key, previous is glass; a lone card takes the full width. Labels are the site's own link `title`s. No episode title (the user's call), no cover images, no prefetch. Only `.wt-ep-nav[hidden] { display: flex }` shows it.
- **After the comic:** one block, declared after the generic WCC rules so it wins by source order. The end card (`.viewer_info_area`) is 800 px; the episode strip and `.induce_app_area` are 1200 px, on the comments grid.
- **End card:** Like and Subscribe are equal 60 px keys. Subscribe is the amber key of the series page, and an amber outline with a tick once subscribed (`.on`); in green it looked the same as Next Episode above it (the user's call, December 2026: green reads on, amber subscribes). Its `.ico_plus3` is a mask, since the site's sprite is white. Liked is `.lnk_like.bx:is([aria-pressed="true"], :has(> .ico_like2.on))` (the site marks it with `.on` on the flame): solid `#c2410c → #9a3412`, white text, a flame burst.
- **Share icons** (`.spi_area a[class^="ico_"]`): masks, with the per-network `--wt-share` / `--wt-brand` variables set unscoped. The end card, the series header and the toolbar all use them.
- **Report** (`.report_area .lk_report`, CANVAS only): pinned into the end card's corner (`right: calc(50% - 400px + 20px)`), `width: auto; white-space: nowrap` (the site fixes 78 px), `z-index: 60` (the share row is 50).
- **Patreon card** (`#_viewerBox > .viewer_patron_area`): one row (the user's call): a coral badge, the bold sentence with the figures in grey under its start, a solid button in `#c9441f` (white 4.85:1; the brand coral fails). `data-wt-zero` hides "$0".
- **Episode strip (`#bottomEpisodeList`):**
  - **Look:** the /canvas "Recommended series" card (the user's pick, October 2026): a header row with the series title behind the green section bar (`::before` with `attr(data-wt-series)`, from `tagEpisodeStrip()`; the bar is its background in a 14 px left padding), the reading progress (`::after`: a 120 px light-grey bar in its left padding, then `attr(data-wt-pos)`; 20 px left of the capsule), a pager capsule opposite, then 9 covers (118 × 111 px; the thumbnails are 160 × 151) with the title over a dark foot. Hover only darkens the cover (no ring of any colour, the user's call; keyboard focus keeps a light ring on `.mask`, since the viewport clips an outline); the current episode has a green ring with a glow and a ▶ badge in the top corner. Inside the strip **green marks only the current episode** (the user's call): no green hover ring or progress fill. The green title bar stays: section headings keep their bar (the user's call).
  - **The carousel's rules** (`viewer-*.js`): it measures the first `<li>`'s `outerWidth` once, at start, and pages by exactly 9 (`_nItemPerPage`), setting the `<ul>`'s inline `left` / `width`.
    - The tile width is free, but `.episode_cont` must be 9 tiles + the `<ul>`'s 2 × 3 px padding wide: 9 × 128 + 6 = 1158 px.
    - `outerWidth` leaves out margins, so the gap between covers is `<li>` padding (5 px a side).
    - The site pulls the `<ul>` 15 px left (its old tile padding): `margin: 0`.
    - Thumbnails load from `data-url` when the site's visibility check sees them (after each page move); never touch `src` or the paging.
    - Fewer than 9 episodes are centred; `ul:has(> li:nth-child(9))` restores start alignment, so paging stays exact.
  - **Titles** are clamped to 3 lines of 17 px (tighter clipped g, y and p) by an offset (`bottom: 8px`), not padding: `overflow` clips at the padding edge, so a fourth line showed through bottom padding. The header's green bar sits 2 px low, centred on the capitals (1 px on the ranking cards).
  - **Arrows:** the toolbar navigator's capsule, smaller, on the header row (88 × 38 px segments); a `.off` side is dimmed in place; with both `.off` the capsule is hidden.
- **Toolbar dropdown strip (`#topEpisodeList`):** the same strip as under the comic (the user's call): every tile, header and pager rule is `:is(#bottomEpisodeList, #topEpisodeList)`; only the container differs (the card under the comic; a full-width panel on the toolbar's surface here). Both use the same carousel code and the same 1148 / 1074 px geometry, so the header is placed from the centre (`left: calc(50% - 571px)`). Its header has no series title (the toolbar right above shows it; the user's call), only the progress, at the title's place: the figures, then an 833 px bar up to the capsule (the user's call). The fill is at least 8 px in both strips. The bar's fill comes from 21 `[data-wt-progress="N"] { --wt-p }` rules: an exact fill would need an inline style. The ︿ tab (`#toolbar ._btnCloseEpisodeList`) is hidden: `#N` toggles the list, and the click fixes listener still clicks the hidden tab to close it.
- **App banner (`.induce_app_area`):** don't clip `.img_area`, because the `.preview` badge hangs off its edge. The QR code keeps a white tile so it stays scannable. Picture, text and QR code stand together in the middle, at the site's own 18 / 14 px (the user's call: spread to the card's ends they fell apart).
- **Creator card (`.creator_note`):** right under the previous / next buttons, before the end card (the user's call; `moveCreatorNote()`). Centred, 800 px like the comic: an 88 px avatar, the eyebrow, a 26 px name, then the note as plain text under a hairline (no inner box, the user's call), as wide as its text: a short note is centred, a long one reads from the left. A one-column grid with `.author_area { display: contents }`; `--wt-avatar-none` without a `.profile`; one linked creator stretches the link's `::before` over the card (its `::after` is the verified sprite).

### Comments (WCC)

- **Tokens first:** the theme re-declares WCC's dark `--wcc-*` / `--wte-*` set at `html:root` (it beats WCC's light `:root`). Per-element rules only shape and lay out.
- **Comment count** (`.comment_head .count`): a neutral glass pill with the figure and the bubble icon in amber (the user's call).
- **Font:** `.wcc_App__root`, all its descendants and their pseudo-elements use the system UI face, not Hind.
- **asurascans model** (the user's reference): one panel (`.wcc_CommentList__list`) of flat rows split by hairlines, no per-comment cards. Text 18 px `#eef0f3`, names 17 px, dates 14 px on a shared baseline, 48 px avatars (replies 17 / 16 / 40 px). Long text is clipped at `8em`.
- **Votes and Reply:** grey icon buttons under the text, votes first (`.wcc_CommentReaction__root { order: -1; margin-left: -10px }`), green up / red down on hover and when cast. A toggle with replies (`data-wt-replies` > 0) is a neutral glass pill (green was too loud).
- **TOP / NEWEST:** the panel's header strip, with the active tab on a 3 px green underline. WCC's `::after` underline is hidden.
- **TOP comments** (`.wcc_CommentItem__root:has(.wcc_TopBadge__root)`) are amber blocks.
  - **Alignment:** `margin: 12px -16px` keeps them aligned with the flat rows.
  - **The real badge is hidden and unstyled.** A chip is drawn on `…__inside:has(TopBadge) > .wcc_CommentHeader__root::after` as name · TOP · date (`::after` `order: 1`, the date `order: 2`).
    - The user rejected the inline chip and the right-pinned chip.
    - The chip is dark amber: `#1d1704` fill, amber border and letters (the user's choice over pale amber, violet and green).
  - **Thread:** a TOP comment's reply thread stays inside the block on a fainter wash with a dimmer left edge (`rgba(255,194,51,.45)`), the user's call. A full wash and a dark cut-out were both rejected.
- **Reply threads:** one rail at x = 23 px, no elbows; each reply is a faint `.025` tile (bordered cards boxed the thread in).
- **"More":** a full-width bar fused to the panel's bottom; inside a thread, a plain green row.
- **Kebab menu:** one Radix panel of plain 40 px rows that hugs its longest label (16 px side padding, no `min-width`: the user found the empty sides too wide); `[data-highlighted]` is a `.12` tile plus a green left bar (items have `outline: none`); Cancel, the last item (translated label), sits under a hairline.
- **Composer, logged out** (`.wcc_Editor__editor:has([contenteditable="false"])`): an input bar (bubble icon, the site's `attr(data-placeholder)` prompt, a green arrow). Clear `.wcc_Editor__replyContainer`'s `min-height: 9.75rem`.
- **Composer, logged in:**
  - A card whose last two children, `__spoilerWrapper` and `__actionBar`, share the bottom row.
  - The send icon's paths carry their own colour classes, so they are recoloured directly: **amber** when active (the user's call), a faint disc when disabled.
  - The Spoiler checked state is `input:checked + .wcc_Spoiler__slider`. Its root is a `<button>`, so it gets its own hover.
- **Pickers:** the emoji picker (`<em-gw-emoji-picker>`) gets `--rgb-*` / `--color-border*` on the host, and its `#nav` needs `darkenEmojiPickers()`. In the GIF and series pickers the inner `<input>` drops the generic box.
- **No `::-webkit-scrollbar` rules:** Chromium ignores them once `scrollbar-color` applies.

### Login, account and "my" pages

- **Login pages (`account.webtoon.com`, late 2026):** Log In now leaves www for this site, with its own markup. It ships a complete dark design behind `html[data-theme="dark"]` and never turns it on, so there (`ON_ACCOUNT`) the script only sets that attribute: no CSS of ours, no DOM pass, one menu entry, only the theme shortcut, and it never touches the forms.
  - `/terms/` stays light: the site's dark design is unfinished there (white text on a white banner).
  - Opened directly, the login page answers "expired": test it through Log In on www. The step after a real login (Agree & Sign Up) can't be opened without an account.
  - Its host is in `@match`, where `tools/build-extension.mjs` reads the extension's sites from. A new host is a new permission: Chrome and Edge may pause the extension after such an update until the user accepts it.
- **No login or sign-up page is left on www or m** (December 2026): `/member/login` redirects to the login site, `/member/join` is a 404, and Subscribe, Like and Log In all lead there. The rules for the old popup, `/member/login`, the sign-up form and the mobile login rows were removed; `.agreement` and `.login_area .loginbox` keep the shared dialog card.
- **Age gate:** the controls are anchors: `a.btn_type9._btn_enter` (Continue, the key), `a.lk_continue._skipAgeGate` (plain underlined text), `a.lk_month`. No `<button>` rules, no `.month *` rule; `.list_month` is one frame.
- **Account:**
  - `.btn_lineset` is a switch whose knob is a `radial-gradient` layer slid by `background-position`; a `::before` knob never rendered.
  - The generic glass `:hover` list excludes `.delete_btn` (red) and `.register_btn` (amber key, the user's call). Keep any button with its own hover out of that list.
  - The nickname check / save buttons swap inline, so they need the `[style*="none"]` guard.
- **My Comments:** the items are tiles in a 2-column grid (`.my_comments ul:has(> .my_comment_item)`), each a flex column with the button row pinned to the foot (`margin-top: auto`): full-width rows of short comments left the card two-thirds empty (the user's call). Your own vote chips (`:disabled` / `.unable_alert`) stay visible as chips and static on hover (the user's call). A cast vote (`aria-pressed="true"`) gets a stronger fill plus a ring.
- **/mycreator, /favorite:** `.my_wrap.edit_mode` toggles Edit / Select All, so `.edit_mode .right .edit` and `:not(.edit_mode) .link_select_all` restate `display: none` against the pill's `inline-flex`.
- **Testing:** logged-in and coin / redeem / invite pages can't be crawled. Check them on the user's saved HTML or on injected mock markup.

### Creator Dashboard (`/<lang>/creators/…`)

- **Tokens:** its CSS paints from `--background-*` / `--foreground-*` / `--line-*`, declared light on `:root`, `::before` and `::after`. The theme re-declares them on `html[data-wt-dashboard]` **and** on its `::before` / `::after`.
- **Buttons:** inside `#wrap` / `dialog`, buttons drop the generic box. `.button.type_green` / `_black` / `_gray` / `.drop_button` restate their looks.
- **Icons:** sprite icons are inverted. Pseudo-elements can't go inside `:is()` (the entry is silently dropped), so list them separately.
- **Testing:** it needs a logged-in creator. Use the user's saved HTML (`<base href="https://www.webtoons.com/">`, scripts removed).

### Community app (`/p/community/…`)

- **Class names: the `cm` table.** The app's classes are `<hash>_<element>` (`sJVNQG_root` is HomeProfile's root). In late 2026 (found in December) the site renamed all of them at once (they used to be `HomeProfile_root__hhg8Z`) and every rule here stopped matching: the page fell back to the site-wide colours only.
  - The hashes are written once, in `const cm` above `palette`; rules say `.${cm.HomeProfile}_root`. This section names classes the same way, by component.
  - Pages look half-styled again? Run `node .claude/tools/community-classes.mjs`: it looks up every class the theme uses in the live stylesheets, without a browser or a login. Element names (`_root`, `_nickname`) survived the rename, so a new hash is found by them.
- **Scoping:** `#app.${cm.BaseLayout}_container` (popovers, toasts and tooltips are portalled outside it). The button reset is `button:where(:not(#wcc_root *))`: unscoped it beat WCC's vote colours, and a bare `:not(#wcc_root *)` adds ID weight and beat the Follow rules. Small muted text uses `--wt-text-read`.
- **Profile card layout** (the user's call): `HomeProfile_root` is a grid (`1fr auto auto 1fr`); `HomeProfile_actions` is `display: contents`, so the social button (`SocialLinkTrigger_root`, a 30 px disc) sits in row 2 after the name (`HomeProfile_nickname`, row 2 col 2) and Follow / Following spans the full width. The avatar, bio, link and metric span all columns and auto-place. An unknown direct child would auto-place into the empty cell beside the name: give it `grid-column: 1 / -1`.
  - **Patreon** (`a.HomeProfile_patreonButton`, creators with a Patreon): row 2, column 4, after the social button, a 30 px coral disc (`#f35e36`); without a social button it takes column 3. Unplaced, it auto-placed under Follow as a bare white glyph (the "|●" report).
- **Series / Followers tiles** (`CreatorBriefMetric_*`, full width, `flex: 1 1 0`): violet (wash, hairline, `#ddd6fe` label) with amber `#ffc233` figures, the user's call: grey read as filler, all-amber tiles blended into the Follow / Following key.
- **Social link button** (`SocialLinkTrigger_icon`): the network's brand fill (`--wt-sns`, picked by `:has(img[alt="INSTAGRAM"])` etc.; the alts are the site's codes, the same in every language; other networks a brighter glass disc), so it stands out beside the key. It needs `background-origin: border-box`: from the padding box the gradient repeated under the 1 px border (coloured rims at the top and bottom). With a single link it is an `<a>`, with several a `<button>`: never write `button` in its selectors.
- **Post ⋮** (`MoreActionMenu_button`): its dots are filled `var(--gw-icon-05)` in the SVG, so `svg path { fill: currentColor }`; a 36 px glass disc with bright dots.
- **Follow** (`ProfileActionButton_follow`) is an **amber key**, the user's choice. Following (`…_following`) is an amber outline with a tick.
- **Series swiper:** Swiper measures slide CSS widths, so `swiper-slide` is `calc((100% - 36px) / 3)`; `CreatorTitles_content` and `swiper-container` need `height: auto`. The type · genre line (`CreatorTitleItem_textWrap`) wraps, so a long genre (SUPERHERO) drops to its own line instead of being cut mid-word. Titles need `word-break: normal` (the site's `break-all` splits words). Only the END badge (`img[alt$="COMPLETED"]`) is inverted; the others are dark, grey or green discs already.
- **Folded bio** (`ExpandableProfileBio_folded.LinesEllipsis--clamped`): the site's `-webkit-line-clamp` is lifted (the app already cut the text; in our wider font "... more" could wrap under the clamp and vanish), and `.LinesEllipsis-ellipsis` is a green text button.
- **Popover menus** (`PopoverItem_button`: Share / Report / Block): no `min-width`, 24 px side padding, so the panel hugs its short labels.
- **Post pages:** `#wcc_root`'s tabs, list and More get 15 px side margins to sit in `DetailPost_root`'s gutter. `DetailPost_root` has 16 px on top, or the card touches the bar. Posts have one heart button (`LikeButton`, the site's `yKBira`); the old emoji reaction picker is gone, and so are its rules.

## Diagnosing a broken selector

1. Find the element's real classes on the live page, or in the crawl's DOM snapshots and bundles (`.claude/audit/dom/*.html.gz`, `.claude/audit/bundles/`, refreshed by `coverage.mjs`).
2. Confirm the class exists before you write CSS.
3. `grep -n 'class_name' webtoons-dark-mode.user.js` to find the existing rule.
4. Edit that rule (or add one), with `!important` and within the performance rules.
5. Verify with `shot.mjs`, and with `style-diff.mjs` when nothing else should change.

DevTools' Computed tab shows which rule wins.

**The site rebuilds parts without notice,** and a rebuilt part shows its light design or doubles ours. Found in December 2026:

| Page | Old markup | New markup |
|---|---|---|
| Series page, Originals | `.aside_btn .btn_type7` | `.aside_cta` (`.btn_read`, `.btn_subscribe`); CANVAS series still have the old one |
| Series page, Originals | no episode sort | `.detail_sort_area` (`.episode_count`, `.sort_area .sort_by`) |
| Community app | classes `HomeProfile_root__hhg8Z`; emoji reactions on posts | classes `sJVNQG_root` (the `cm` table); one heart button |
| Series NOTE | `.ico_note` badge | `.ico_notice`, a megaphone of its own beside ours (visually hidden) |

Known and left alone: the German edition's header has a dark promo image (`.header_image`), nearly invisible on the dark bar. A light tile behind it was offered.

## Local tools

The tools are in `.claude/tools/`, which is gitignored, so they exist on this machine only. They are Node scripts with no npm packages that drive the system Chrome over CDP.

| Tool | Purpose |
|---|---|
| `shot.mjs <script\|-> <url> <outPrefix> [selector…]` | Screenshots page regions with the script injected at document-start (`-` = theme off). Env: `W`/`H`, `JS`, `HOVER`, `RANGE`, `TOP`, `VIEW=1`, `DUMP`, `PREFS="wt_vignette=false"`. |
| `region-shots.mjs <old\|-> <new> <outDir> <jobs.json>` | Before / after close-ups of many page regions at once: one headless Chrome, 5 tabs. Per job: `name`, `url`, `sel`, and optionally `pad`, `dpr`, `press` (a real mouse press), `hover`, `js`, `dump`, `block` (URL patterns). About 3 s a shot. |
| `style-diff.mjs <old.user.js> <new.user.js> <page>…` | Computed-style diff of every element and pseudo-element; it swaps the CSS in place on the same DOM. It proves a refactor is invisible, except for hover / focus. `name=URL@mobile` uses a phone viewport. |
| `reader-checks.mjs <mode> <url> <outDir>` | The built add-on (`dist/firefox`) on a reader page in headless Firefox: covers (normal, failed, 403, genre change), episode cards, green bars, arrow keys. `side`: a series page's sidebar. `header` (a /canvas URL): the category row and panel, the search button. `update`: the add-on is updated with a tab open. `growth`: the cost of one more comment in a long list. `ADDON=<dir>` tests another build than `dist/firefox`. |
| `list-checks.mjs <script> <scratchDir>` | Tab rows, series count and sort switches on every language edition, with real clicks (about a minute). Give the folder as an absolute path: Chrome shows an error window on the user's screen for a relative one. |
| `js-checks.mjs <script>` | Live JS behaviour scenarios: storage paths including async GM, page-class timing, toggles. It takes 80 s; `HALF=0` and `HALF=1` side by side take 50 s. |
| `perf.mjs [opts] <url>…` | Theme off vs on, plus `--variant` ablations: load, idle, scroll, full-restyle cost, selector stats. |
| `perf-report.mjs [a.json] [b.json]` | Markdown tables from `perf.mjs` runs, or a comparison of two runs. |
| `coverage.mjs` | Crawls the site to find which theme selectors still match; saves bundles and DOM snapshots. Split it with `--pages`, a `--port` and an `--out` per part (about 90 s in four), copy the parts' `raw`, `dom` and `bundles` (with its subfolders) together, then `--classify-only`. |
| `swap-bench.mjs <name=script>… -- <name=URL>…` | Restyle cost of several versions on the same loaded page, taking turns, with the noise floor. The quickest honest check of a selector change (about 15 s a page); run it alone. |
| `fix-checks.mjs <script>` | Late injection, the style guard, the Greasemonkey 4 menu, Thai / Chinese bios, a short synopsis, Back (`back`, `backAsync`). One browser, about 20 s. `ONLY=late,bio` picks some. |
| `release-shots.mjs <script> <outDir> [names]` | Every page shot for the README and the stores (`comicG-view` needs `PANEL`, see the file); `readme-images.py`, `phone-images.py` and `store-images.py` turn them into the final images. The popup picture comes from `ext-test.mjs`. |
| `ext-timing.mjs` | The built extension in Chrome: when the script starts, how long it runs, first paint of the page and the popup. |
| `community-classes.mjs [script]` | Whether every community class in the `cm` table still exists on the live site (seconds, no browser). |
| `palette-contrast.mjs <script>` | WCAG / APCA ratios of every text token on every surface token. |
| `mobile-audit.mjs <script\|-> <outDir> <pages.json\|name=url…>` | m.webtoons.com sweep (phone viewport + UA): screenshots per screen, rendered DOM, text contrast vs AA, light boxes ≥ 120×6 px, faint icons, and which of our rules won `color` / `background`. Pages and opened states: `mobile-pages.json`. |
| `mobile-audit-diff.mjs <on.json> <off.json>` | Classifies theme-on findings against theme off: `ours-P1`, `ours-P3`, `gap`, `site`. |
| `mobile-components.mjs <diff.json> [--md\|--pages]` | Groups findings into components (M01…) and known false positives (occluded, artwork). |
| `perf-swap.mjs <old> <new> <name=url[@mobile]>…` | Style cost of two versions on the same DOM: parse + match, and a whole-page restyle, ABAB blocks. Run old vs old first for the noise floor. |
| `compare-sheet.mjs <beforeDir> <afterDir> <outDir>` | Before / after JPEG per page from two `mobile-audit.mjs` runs. |
| `firefox-mobile.mjs <addonDir\|-> <outDir> <pages.json\|name=url…>` | The built add-on (`dist/firefox`, temporary install) on m.webtoons.com in headless Firefox over WebDriver BiDi (no geckodriver): Android user agent, meta viewport on, 390×844. Same in-page text / light-box checks as `mobile-audit.mjs`, plus screenshots. Gecko, not a phone: Android's fonts and native pickers aren't covered. |
| `store-popup.sh <out.png> [panelIndex]` | Store screenshot 5: the built `dist/chrome` popup (menu labels from a stub; add new settings to `LABELS`) over an Office Romance Contract reader panel, 1280 × 800 RGB. Fedora machine. |

- For an "old" copy: `git show HEAD:webtoons-dark-mode.user.js > <scratch>/old.user.js`.
- **Machines differ.** On the Fedora machine the browser is `chromium-browser`. It has the mobile tools above, a smaller `style-diff.mjs` (old vs new, then swapped back to old to drop animation noise; `KEEP=` lists containers that must not change), a compatible `shot.mjs` (plus `CLIP=`, `CSS=` to prototype, `HOVER="a >> b"`, `POSTJS` / `POSTDUMP`), `perf-swap.mjs` and `key-checks.mjs` (← / → episode keys and the theme shortcut, real key events). `perf.mjs`, `js-checks.mjs`, `coverage.mjs` and `ext-test.mjs` are on the other machine.
- **On the Windows machine:** `shot.mjs`, `style-diff.mjs`, `js-checks.mjs`, `list-checks.mjs`, `reader-checks.mjs`, `perf.mjs`, `coverage.mjs`, `palette-contrast.mjs`, `ext-test.mjs`, `region-shots.mjs`, `community-classes.mjs`.
- **Firefox before the user's approval:** never build into `dist/`. Copy `extension/`, `tools/` and the userscript to a scratch folder, build there, and pass its `dist/firefox` as `ADDON`.
- **Independent checks run side by side,** at most four browsers at a time (the user's call: no slow commands, and no skipped checks).
- **Screenshot clips are page coordinates:** add `scrollY` to `getBoundingClientRect()`, or a scrolled page gives a blank image.
- **The comment ⋮ menu** (Radix) opens on a real mouse press, not on `el.click()`. Block the comic images (`*webtoon-phinf*`) when a reader test only needs the comments; otherwise the page keeps the evaluation busy past its deadline.
- **Cookie-banner clicks** in a tool need a whole-word match: `/^accept/` also clicked the series "Acception" and left the page.
- **`lang` is not the address:** test language code against the page's real `<html lang>` (the Thai edition at `/th/` says `th_TH`).
- **BiDi navigation:** wait for `interactive`, not `complete` (ad frames can keep a page from ever completing); every command needs a deadline.
- **CDP injection runs before `<html>` exists:** the injected wrapper must wait for `document.documentElement` (managers guarantee it, CDP doesn't). `m.webtoons.com` redirects to www without a mobile user agent.
- `.claude/tools/perf/` holds lower-level probes (`probe.mjs`, `summ.mjs`, `layers.mjs`, …).
- **Chrome is only ever launched with `--headless=new` and a throwaway `--user-data-dir`.** On Windows even `chrome.exe --version` opens the user's real browser. Read the version with `(Get-Item 'C:/Program Files/Google/Chrome/Application/chrome.exe').VersionInfo.ProductVersion`.

## Browser extension

The same theme also ships as a browser extension, **Toonlight: Dark Mode for WEBTOON** (short name Toonlight), for Chrome, Edge and Firefox, built from the userscript. Unlike the userscript, the extension starts dark on first run (the user's call): `gm-shim.js` seeds an empty localStorage mirror with `true`.

- `node tools/build-extension.mjs` writes `dist/chrome/` (Chrome and Edge: the same package), `dist/firefox/` and a zip of each for the stores. `dist/` is not committed.
- The extension runs `extension/gm-shim.js` and then the userscript body **unchanged**, as a `document_start` content script on www, m.webtoons.com and account.webtoon.com. `html[data-wt-ext]`, set by the shim, says the "running" mark is the extension's own: Firefox runs an updated add-on in open tabs, and only then may the new copy take the mark over. The shim provides `GM.getValue` / `GM.setValue` on `chrome.storage.local` and no `GM_getValue`, so the script takes its async path: the first paint uses the localStorage mirror, as in Greasemonkey 4. It also collects `GM_registerMenuCommand` entries for the toolbar popup (`extension/popup.*`), which lists and runs them in the open tab.
- **Never put extension-only code in the userscript.** Extension needs go in the shim or the popup.
- The Firefox manifest adds `browser_specific_settings.gecko`: an ID (`toonlight@hervad`; it can never change once the add-on is on AMO), `data_collection_permissions: { required: ["none"] }` (required by AMO) and `strict_min_version` 142.
- Icons: `python -I tools/make-icons.py` (Pillow) redraws `extension/icons/`.
- Name, description and add-on ID are constants at the top of `tools/build-extension.mjs`. The version is the userscript's `@version`.
- Test: `node .claude/tools/ext-test.mjs <outDir>` loads `dist/chrome` into headless Chrome through CDP `Extensions.loadUnpacked` (branded Chrome ignores `--load-extension`; `EXT=<dir>` tests another build), then checks the theme, the popup menu, persistence across a reload and the shortcut. Validate the Firefox build with `npx web-ext lint --source-dir dist/firefox`.

## Release workflow

Release only when the user asks.

**The user tests by hand first** (the user's call, December 2026): collect every change in the userscript, let the user paste it into Tampermonkey and approve it, and only then run `tools/build-extension.mjs`. Toonlight must be off while testing (one copy per page). The build deletes every zip in `dist/`, including earlier releases.

```bash
# 1. Bump BOTH (they must match): `// @version` (line 4) and `const VERSION` (line 35)
# 2. Add the CHANGELOG.md entry (Keep a Changelog; [Unreleased] → the new version)
# 3. Commit and tag (plain message, no Claude attribution)
git add webtoons-dark-mode.user.js CHANGELOG.md
git commit -m "vX.Y.Z: <what changed>"
git push origin main
git tag vX.Y.Z && git push origin vX.Y.Z
# 4. GitHub release
gh release create vX.Y.Z --title "vX.Y.Z — <short title>" --notes-from-tag
# 5. Extension: node tools/build-extension.mjs, THEN the source zip (the build deletes every zip in dist/)
git archive --format=zip -o dist/toonlight-X.Y.Z-source.zip HEAD
```

The store uploads (Chrome, Edge, AMO) follow "Each new version" in `extension/STORE.md`: the user does them in the browser, step by step, with Claude preparing the texts (`dist/*-notes*.txt`) and screenshots.

There are two install channels:

- **GitHub installs** auto-update from `raw.githubusercontent.com/…/main/…`, so a push to `main` ships to them.
- **Greasy Fork** (<https://greasyfork.org/scripts/577859>) rewrites the update URLs and syncs from the raw GitHub URL, about daily or on push with the webhook.
  - It publishes only versions with a bumped `@version`.
  - Its summary is `@description`; its long text is `greasyfork.md`.

## Manual test checklist

There is no automated suite. Check the pages a change touches, logged out unless noted.

**Test pages:**

- TOP comments: `/en/romance/office-romance-contract/episode-1/viewer?title_no=10487&episode_no=1`
- Creator profile: `/p/community/en/u/OutcastStudios`
- Feeds: `/p/community/en/feeds?tab=following`
- CANVAS with Patreon: Crow Time, Slack Wyrm, Spicy Mints

### Script and settings

- [ ] Hard reload: no light frame. The console shows `vX.Y.Z starting`, then `fully loaded`.
- [ ] Alt+Shift+T / Ctrl+Alt+D toggle the theme (AltGr text such as Đ / ð does not; holding the keys toggles once), Alt+Shift+N dims the panels only, Alt+Shift+V toggles edge shading. Every choice survives a reload.
- [ ] Menu entries name their action, relabel after every change (shortcuts too) and keep their order. Scroll-to-top hiding affects episode pages only, also with the theme off.
- [ ] Theme off: nothing dark left, no stray button, no added genre colours. Theme on again: everything back without a reload.
- [ ] A Windows contrast theme turns the theme off. Greasemonkey 4 / Userscripts: the theme applies and the settings persist.
- [ ] Keyboard focus shows a 2 px light-grey ring. Reduced motion: no lifts or zooms, and the strip thumbnails still load.

### Header and listing pages

- [ ] Header:
  - four large items with green icons, the active one the solid green key with white text and icon; a soft green light behind the logo;
  - on the right the same tiles, smaller: shop, creators, dashboard, Log In or the name with a caret; icons level with the capitals; under them a light search bar as wide as they are, with a Ctrl K hint and an amber search button;
  - no overlap in any language with a long account name.
- [ ] Logged in: hovering the name opens the menu under it, with icons, and it stays open on the way down.
- [ ] Logged in: no LOG IN beside the name and no LOG IN flash, also after reading an episode. Logged out: LOG IN shows.
- [ ] Rankings > Originals / CANVAS: the genres are a bar inside the covers' card, the current one solid green, all on one line in every language. /canvas: the intro line is a slim green banner with equal room above and below; the categories panel opens over it.
- [ ] Sub-nav: the names straight on the page, no block, line or seam (also at the screen's edges and on a wide screen), as much room above the names as below; header search list and account menu open over it; /search's own box and its list lie over both rows; 18 px names, weekdays (full names, Completed behind a divider with a tick) and rankings in equal tabs over the covers' width, one bright colour for opened and unopened tabs, the selected tab a white name with a green line close under it, exactly as wide as the name, the series count beside it in a light badge (also as the first and last tab of a scrolling row), a pill hover. A long category row (/canvas, Categories): only whole names, the current one always among them, and an amber "MORE CATEGORIES ▾" button at the end; it opens the rest in a panel of the page's colour under the row, with a thin edge below the row only, a green tile on hover, the row and the button stay in place, ▴, a click outside or Esc closes it, and the page doesn't move.
- [ ] Recently viewed (after reading a few episodes): numbers on the covers, everything centred, no grey tiles; closed, only the tab shows.
- [ ] Header search: a click or Ctrl+K puts the cursor in, recent searches and suggestions open under the bar at its width, a visible ×, Enter and the amber button search, Esc and a click elsewhere close the list; the account menu opens over the bar. Theme off: the site's icon and popup are back. No gap after a bold match. NOTICE is an amber chip. Footer social buttons turn brand-coloured.
- [ ] Home / /originals:
  - cards darken and the title turns green on hover, with no lift;
  - each carousel has a ‹ › capsule on its title row, right of View all (plain bold text with an arrow, no box), dimmed at either end;
  - Trending / Popular, the categories and Daily fill the row in equal tabs;
  - green counts, coloured genres;
  - /originals has a full-width sort switch; /rankings shows ranks 1–30 with green up and blue down arrows.
- [ ] Pager: 36 px glass pills with bright digits, centred chevrons, and the current page keeps its solid green pill and white digit on hover.

### /canvas checks

- [ ] Home: three matching cards 24 px apart. Recommended series has its wide ‹ • › capsule on the title row (so does the reader's Weekly round-up); a hovered cover only darkens (no ring); the heading has its green bar; the page dot is white. 6-column tiles; END / hiatus badges on covers are dark discs (also on the lists). A category click shows one row; "more" is plain bold text with a chevron, soft green on hover.
- [ ] List: the sort switch re-sorts from page 1; 4 columns with no clipped border. The rail (296 px) has identical cards 16 px apart, the filter panel covers the rank numbers, and the headers have a green bar, no pointer and no chevron. Rows are faint tiles with the rank on the cover's corner and 2-line titles; a long genre (SUPERNATURAL) leaves "Top CANVAS" whole.

### Series page checks

- [ ] Header text sits on the art with no box, readable on light (Office Romance Contract) and dark covers. A two-line title clears the share row. CANVAS (Crow Time): a content-width dark card.
- [ ] Sidebar:
  - it stays beside the list;
  - the synopsis and the QR code sit on raised tiles; a long synopsis is clamped with a full-width toggle at the tile's foot (and theme off shows it in full, with no button);
  - Originals: the read button and Subscribe fill the card at the same height, Subscribe amber, Subscribed an amber outline with a tick; the episode count (green bar) and the two sort options are one full-width bar in three equal parts;
  - CANVAS: with Continue reading, First episode is an outline;
  - Patreon is coral;
  - no empty amber box (Crow Time) and no "$0" (Spicy Mints).
- [ ] Episode list:
  - long titles (Your Throne) end in "…" and unwrap on hover without the row growing;
  - the columns align;
  - read rows are muted and light up on hover;
  - #N sits on the thumbnail;
  - the pager is inside the card from first paint.

### Reader checks

- [ ] Strip: one card with rounded outer corners and one soft shadow, no seams, colours unchanged. Edge shading only in the empty margins.
- [ ] Toolbar: 100 px tall, the comic starting right under it (also under the CANVAS age band); logo, series button (‹ and the series; only it opens the series page), the episode name under it as plain text and share discs in the 1200 px column, also on a wide screen; icons at full brightness, matching discs. End card: equal 60 px keys, Subscribe amber (an outline with a tick once subscribed), Next Episode green; Liked is deep orange with a flame burst; Report is fully clickable in the corner.
- [ ] Toolbar navigator: one centred capsule ‹ | #N | › with wide segments, a big #N with a ▾ as large as ‹ and › beside it, all on one middle line, a grey hover; on episode 1 the ‹ is dimmed in place. #N opens the dropdown strip (the same card look: titles on covers, a capsule pager, no ︿ tab) and the caret turns up; a second click on #N closes it; clicking never selects the number.
- [ ] Episode strip:
  - a card with the series title behind a green bar, a grey progress bar with "N / total" (N matches the toolbar's #N), and a wide ‹ › capsule opposite; the dropdown shows the progress without the title, its bar up to the capsule; 9 covers with titles on them (3 lines at most);
  - the current episode has a green ring and a ▶ badge, even as the first tile; hover only darkens a cover (no ring); nothing else in either strip is green;
  - on episode 1 the ‹ is dimmed; a short series is a centred row with no capsule;
  - paging matches the site;
  - thumbnails load.
- [ ] Rankings: two cards of 5 sharp covers above the comments, each heading behind the green bar; the genre menu is a grid of all genres with colour dots, no scrollbar (also on /canvas), and picking one re-renders sharp covers. Creator card: under the previous / next buttons, centred, comic width, the note under a line without a box; a click opens the profile when there is one linked creator. Mature notice (Slack Wyrm): one even dim. A second click on the genre button closes its menu. The gap down to COMMENTS is about as large as between the cards above.
- [ ] With the Chapter Preloader installed, its bubble is unchanged and nothing flickers.
- [ ] ← / → episode keys (on by default, menu): they open the previous / next episode; nothing while typing a comment, in the emoji picker's search, or with Alt / Shift held.
- [ ] Patreon card (Crow Time): badge, sentence with the figures under it, a solid coral button.
- [ ] Previous / next episode cards between the comic and the creator card: right addresses, only the big label (no episode title); one full-width card on the first / last episode; a large bare arrow at the outer edge, centred text; gone with the theme off. On the last episode the lone "Previous Episode" is centred in its card.

### Comments checks

- [ ] One full-width panel of flat rows in the system font, the date on the name's baseline.
- [ ] TOP comments are amber blocks with a dark amber chip between the name and the date; an opened thread stays inside on a fainter amber.
- [ ] "Replies N" is a white glass pill. A long comment shows 5 lines and "More". ⋮ shows Cancel under a hairline.
- [ ] Logged out: an input bar with a green arrow. Logged in: one bottom bar, send amber once you type, a fully dark emoji picker.

### Login, account, dashboard, community

- [ ] Log In (header): dark on every step, also Agree & Sign Up; Alt+Shift+T gives the site's light page. Account menu: Logout in red.
- [ ] Age gate: a single-frame month list.
- [ ] No green button anywhere has black text.
- [ ] Account: Delete turns red on hover and Redeem stays amber; one of Check / Save at a time.
- [ ] My Comments: tiles two to a row, the vote chips and trash at each tile's foot; your own chips static, a cast vote ringed. /mycreator, /favorite: Edit hides in edit mode.
- [ ] Dashboard: dark sidebar and fields, light icons, an open dropdown joins its field.
- [ ] Creator profile: the social button (and a coral Patreon disc, for creators with one, e.g. Merryweather) sits after the name and opens its menu under it; Series / Followers and Follow span the card. Amber Follow, Following as an outline with a tick, a dark toast, three equal series tiles, a folded bio ending on a whole word with a green "... more", a long genre (SUPERHERO) on its own line; ⋮ opens a narrow menu that hugs Share / Report / Block. Feeds: separate post cards. Post page: comments the card's width, votes grey. A creator with one social link (Minorinmakes) has the coloured disc too; series titles never break inside a word; heart, comment count and share are evenly spaced.

### Mobile (`m.webtoons.com`)

- [ ] The header, page titles and tab strips are dark, with the MY tab visible and a green underline on the selected tab. The home category strip is one row.
- [ ] Footer, app banner, notice, "Get the app" pill, /more tiles, series (i) sheet, share sheet and the app pop-ups are dark; green buttons are the key; search category discs are dark.
- [ ] Reader: ◀ #N ▶ inside its bar; share icons are the site's sprites.
- [ ] Comments use phone geometry, with one send arrow when logged out.
