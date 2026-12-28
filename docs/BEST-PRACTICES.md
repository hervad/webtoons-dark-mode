# Best practices for this project

What current sources say about writing a large injected theme, a userscript and a small Manifest V3 extension, and what each point means for this code. Read it before a refactor or an optimisation, and look a question up here before researching it again.

- **Checked:** 28 December 2026. Browser facts age: check a row again when it is more than about six months old and a decision depends on it.
- **Status:** **Do** = follow it in new code. **Done** = the code already works this way; keep it. **Measure** = only with a number that shows a gain. **Don't** = considered and rejected for this project, with the reason.
- The project's own rules and the reasons behind them are in `CLAUDE.md` ("Performance rules", "Global rules") and `CONTRIBUTING.md`. This file is the evidence behind them.

## In short

1. **The number of elements restyled per page change matters most**, then how fast each selector is matched. The size of the stylesheet hardly matters: parsing all of it takes a few milliseconds.
2. **End every selector in a class, id or tag.** `[class*=…]`, `*` and a long `:is(…)` at the end of a selector are tried on every element.
3. **Keep `:has()` on small components**, with a `>` or `+` argument, never on `html`, `body` or a page container.
4. **One observer, one pass per frame**, and never measure the same element twice.
5. **Measure before and after.** An optimisation that doesn't beat the noise isn't one.

## CSS

| Status | Practice | Why | Source |
|---|---|---|---|
| **Do** | Reduce the number of elements restyled per DOM change before polishing single rules. | The worst case is elements × selectors. In Blink about half of the time goes to matching, half to building the style. | [web.dev](https://web.dev/articles/reduce-the-scope-and-complexity-of-style-calculations) |
| **Do** | Find slow rules with DevTools' *CSS selector stats* (time, match attempts, slow-path share), and turn it off again for timing. | It names the selector that costs time; it also slows the page down while it records. | [DevTools](https://developer.chrome.com/docs/devtools/performance/selector-stats), [insight](https://developer.chrome.com/docs/performance/insights/slow-css-selector) |
| **Do** | End a selector in an id, class or tag. Split a list `:is(a, b)` at the end into separate selectors. | Blink files each rule by its last part. It looks inside `:is()` / `:where()` only when they hold one selector; otherwise the rule is tried on every element. | [rule_set.cc](https://chromium.googlesource.com/chromium/src/+/HEAD/third_party/blink/renderer/core/css/rule_set.cc) |
| **Do** | Write `.name`, not `[class*="name"]`, when the class is a plain one. | Every rule ending in `[class*=]` is a candidate for every element that has a class. | [rule_set.cc](https://chromium.googlesource.com/chromium/src/+/HEAD/third_party/blink/renderer/core/css/rule_set.cc) |
| **Done** | Start with a specific ancestor (`#id`, `.component`, `html[data-wt-…]`). | Blink rejects a rule early when the ancestor isn't there. | [selector_filter.h](https://chromium.googlesource.com/chromium/src/+/HEAD/third_party/blink/renderer/core/css/selector_filter.h) |
| **Done** | A class or attribute that changes must lead to a specific element, never to `*` below it. | Without a name to look for, the browser restyles the whole subtree. | [style-invalidation.md](https://chromium.googlesource.com/chromium/src/+/HEAD/third_party/blink/renderer/core/css/style-invalidation.md) |
| **Done** | `:has()` on a small component, argument tightened with `>` or `+`. | With a broad anchor, any change inside it is checked again. | [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:has), [Igalia (2023)](https://blogs.igalia.com/blee/posts/2023/05/31/how-blink-invalidates-styles-when-has-in-use.html) |
| **Done** | Test `:has()` on long, changing lists in Firefox as well. | The comment list was measured (below): it grows in step with its length. An open Firefox bug grows roughly with the square of the list for one `:has()` + sibling pattern, much faster than Chrome. | [bug 2083741](https://bugzilla.mozilla.org/show_bug.cgi?id=2083741) |
| **Measure** | `content-visibility: auto` only on repeated blocks below the fold, with `contain-intrinsic-size`, and never where something hangs over the edge. | It also clips shadows and outlines and makes a stacking context. Chrome 85, Firefox 125, Safari 18. | [web.dev](https://web.dev/articles/content-visibility), [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Containment/Using) |
| **Measure** | `contain` on the site's own markup. | It changes what fixed and absolute children are placed against, and clips. | [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Containment/Using) |
| **Measure** | Shadows, filters and masks: judge by area and by how often they repaint. | There is no current general rule; the known study is from about 2013. | [web.dev (2013)](https://web.dev/articles/css-paint-times) |
| **Done** | `backdrop-filter` on a few large surfaces, never on repeated elements. | What lies behind is filtered again for each one. | [web.dev](https://web.dev/articles/backdrop-filter) |
| **Done** | Animate `transform` and `opacity`; no `will-change` without a measured problem. | Those two need no layout or paint. | [web.dev](https://web.dev/articles/animations-guide) |
| **Done** | `color-scheme: dark` on the root from the start. | Scrollbars, form fields and the empty page are dark before anything else loads. | [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color-scheme) |
| **Done** | Step aside completely under forced colours (Windows contrast themes). | The browser replaces the colours and drops shadows and backgrounds. | [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/forced-colors) |
| **Done** | Reduced motion: remove only the movement the theme adds; colour fades may stay. | Zooming and sliding cause trouble, fades don't. | [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion) |

## JavaScript and userscript managers

| Status | Practice | Why | Source |
|---|---|---|---|
| **Done** | One `MutationObserver`, a cheap callback, the work once per frame in `requestAnimationFrame`. | Records arrive in batches; a frame callback also pauses in a background tab. | [MDN](https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide) |
| **Do** | Remember a measurement, a negative one too. | Reading `scrollHeight` or a computed style after a change forces layout straight away. | [web.dev](https://web.dev/articles/avoid-large-complex-layouts-and-layout-thrashing) |
| **Don't** | Use the mutation records to skip steps of the pass. | It saves queries but easily misses a change, and the whole pass takes about 4 ms on a reader page (below). | [MDN](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver/observe) |
| **Done** | State per element in a `WeakMap` / `WeakSet`; a `data-` attribute only where the CSS reads it. | It is freed with the element, and the page can't see it. | [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap) |
| **Do** | Treat `document-start` as "usually": code that waits for `DOMContentLoaded` also needs the case where it has already happened. | Safari's Userscripts and ScriptCat don't promise it, and Tampermonkey had a version that injected late. | [Userscripts 459](https://github.com/quoid/userscripts/issues/459), [ScriptCat](https://docs.scriptcat.org/en/docs/dev/meta/), [Tampermonkey 2887](https://github.com/Tampermonkey/tampermonkey/issues/2887) |
| **Do** | At `document-start` attach to `document.documentElement`: there is no `<head>` yet. | | [Tampermonkey `@run-at`](https://www.tampermonkey.net/documentation.php?q=run_at) |
| **Do** | Grant exactly what is used, in both spellings where both paths exist. Greasemonkey 4 has only `GM.registerMenuCommand`, with no way to remove an entry. | Managers inject only granted functions. | [Greasemonkey source](https://raw.githubusercontent.com/greasemonkey/greasemonkey/master/src/bg/api-provider-source.js), [Violentmonkey](https://violentmonkey.github.io/api/metadata-block/) |
| **Do** | Say in the README which settings need a menu. Userscripts (Safari) has none. | | [Userscripts](https://raw.githubusercontent.com/quoid/userscripts/main/README.md) |
| **Do** | Keep the script well under 1 MB. | Violentmonkey's "alternative page mode", which gives a real `document-start`, is meant for less than 1 MB per page. | [v2.46.0](https://github.com/violentmonkey/violentmonkey/releases/tag/v2.46.0) |
| **Done** | Unminified, under 2 MB, `@version` raised with every published change. | Greasy Fork's rules. | [Greasy Fork](https://greasyfork.org/en/help/code-rules) |
| **Done** | Fill a `<style>` with `textContent`; build elements with `createElement`. | In Firefox a page's security policy blocks styles filled with `innerText`. No HTML strings also means no Trusted Types trouble. | [bug 1822067](https://bugzilla.mozilla.org/show_bug.cgi?id=1822067), [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API) |
| **Done** | No `unload` listener, and settings read again on `pageshow` when `event.persisted` is true. | An `unload` listener keeps the page out of the back/forward cache. A page that comes back from it doesn't run the script again, so it kept the settings it was left with. | [web.dev](https://web.dev/articles/bfcache) |

## Browser extension (Manifest V3)

| Status | Practice | Why | Source |
|---|---|---|---|
| **Done** | One static content script at `document_start`, which inserts the `<style>`. | It runs before the page's own content, needs no extra permission, and the theme can be switched off by removing the element. | [Chrome](https://developer.chrome.com/docs/extensions/develop/concepts/content-scripts) |
| **Done** | `localStorage` for the first paint, extension storage as the truth. | Extension storage only answers later. The page's storage is lost when site data is cleared. | [Chrome](https://developer.chrome.com/docs/extensions/develop/concepts/storage-and-cookies) |
| **Do** | Expect extension calls to throw after an update: wrap them in `async` functions. | In Chrome the old script stays in open tabs without its extension functions. | [Chrome](https://developer.chrome.com/docs/extensions/reference/api/runtime) |
| **Do** | Test an update with a tab open, in both browsers. | Chrome doesn't add the new script to open tabs; Firefox does. | [webextensions 617](https://github.com/w3c/webextensions/issues/617) |
| **Do** | When the popup can't reach the page, tell the reader to reload it. | Right after installing, open tabs have no script yet (Chrome, Edge). | [webextensions 617](https://github.com/w3c/webextensions/issues/617) |
| **Do** | Keep the keyboard focus when the popup redraws its buttons. | A replaced button loses the focus. | [Chrome](https://developer.chrome.com/docs/extensions/how-to/ui/a11y) |
| **Do** | Same bytes from every machine: LF line endings in the package. | Mozilla's reviewers rebuild the add-on and compare. | [Extension Workshop](https://extensionworkshop.com/documentation/publish/source-code-submission/) |
| **Do** | `web-ext lint` before each Firefox upload. | | [web-ext](https://extensionworkshop.com/documentation/develop/web-ext-command-reference/) |
| **Done** | `data_collection_permissions: none` and Firefox 142 as the minimum. | Required for new add-ons since 3 November 2025. | [Extension Workshop](https://extensionworkshop.com/documentation/develop/firefox-builtin-data-consent/) |
| **Measure** | Firefox for Android on a real phone. | Mozilla still recommends Manifest V2 there. | [Extension Workshop](https://extensionworkshop.com/documentation/develop/developing-extensions-for-firefox-for-android/) |

## Don't do this here

Each of these was looked at and rejected. The last column says what would reopen the question.

| Idea | Why not | Reopen if |
|---|---|---|
| `@layer` to get rid of `!important` | A layered rule without `!important` loses to every rule of the site. With it the order turns around: the earliest layer wins, whatever the specificity. ([MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/%40layer)) | never, for a theme over someone else's CSS |
| `@scope` | Firefox has it only from 146, and it doesn't beat a more specific rule. ([web.dev](https://web.dev/blog/web-platform-12-2025)) | the minimum Firefox is 146 or later, and it solves a real problem |
| `adoptedStyleSheets` | Firefox content scripts can use it only from 153, and parsing isn't the cost. ([Firefox 153](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/153)) | parsing ever shows up in a profile |
| The theme as manifest `css` | It can't be switched off without a condition on every rule, and the userscript can't do it. ([Chrome](https://developer.chrome.com/docs/extensions/reference/manifest/content-scripts)) | the extension stops sharing the userscript's file |
| Native nesting or `:is()` "for speed" | They change specificity and can make a rule slower to find. ([MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Nesting/Nesting_and_specificity)) | never for speed |
| `light-dark()` | The light look is the site's own; the theme has only a dark one. ([MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/light-dark)) | the theme gets a light variant |
| `@property` for the colour tokens | It helps only for a value that changes at run time and isn't inherited. ([web.dev](https://web.dev/blog/at-property-performance)) | a token is animated |
| Minifying | Greasy Fork forbids it, the stores prefer readable code, and it saves nothing measurable. | never |
| `scheduler.postTask` / `yield` for the page pass | The pass has to be finished before the next paint. ([Chrome](https://developer.chrome.com/blog/use-scheduler-yield)) | the pass ever takes more than 50 ms |
| `chrome.scripting.registerContentScripts` | It needs another permission and a background script, for the same result. ([Chrome](https://developer.chrome.com/docs/extensions/reference/api/scripting)) | the sites have to be chosen at run time |
| `minimum_chrome_version` | People below it silently stop getting updates. ([Chrome](https://developer.chrome.com/docs/extensions/reference/manifest/minimum-chrome-version)) | an old Chrome really breaks |
| Settings synced live between open tabs | The maintainer's decision (December 2026): other tabs follow on their next page load. Back and Forward are covered. | asked for by users |

## Ideas not taken up yet

- **A small `.meta.js` for `@updateURL`**, so an update check doesn't fetch the whole script. It has to be kept in step with `@version`, or updates stop silently. ([Userscripts](https://raw.githubusercontent.com/quoid/userscripts/main/README.md))
- **Site access in Firefox.** Readers can refuse or withdraw it, and the theme then does nothing. The popup could notice this and ask for it. Untested. ([MDN](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/permissions/request))
- **`@sandbox DOM`** (Tampermonkey) / **`@inject-into content`**: the script needs only the page's elements, so it could run apart from the page's own code. The timing would have to be checked in every manager. ([Tampermonkey](https://www.tampermonkey.net/documentation.php?q=sandbox))

## Not settled by any source found

- How much an SVG mask costs to draw, and how many are too many.
- How Firefox and Safari sort rules internally. The selector advice above comes from Chrome's source code.
- How long `chrome.storage.local` takes to answer, and whether Chrome caches compiled content scripts. (The start-up times below don't separate the two.)
- What Tampermonkey promises about `document-start` in each of its injection modes.

## Measurements, 28 December 2026

Headless Chrome on one Windows PC, logged out, theme on, medians of three runs. **Before** is the last commit without the clean-up; **after** is the same version with it.

| Page | Whole-page restyle, theme off | Before | After | Style work while loading, before | After |
|---|---|---|---|---|---|
| Home | 1.7 ms | 2.9 ms | 2.7 ms | 24 ms | 21 ms |
| Originals | 3.1 ms | 5.0 ms | 4.4 ms | 23 ms | 20 ms |
| A series | 0.7 ms | 1.6 ms | 1.4 ms | 25 ms | 24 ms |
| Reader | 2.6 ms | 5.2 ms | 4.5 ms | 63 ms | 65 ms |
| CANVAS | 1.3 ms | 2.2 ms | 2.1 ms | 21 ms | 24 ms |

- **Restyling** is 3 to 10 % faster when both versions take turns on the same loaded page (noise ±2 %). The loading columns differ by no more than the noise, and so do the page load times.
- **File size:** 682 KB before, about 657 KB after. Most of the difference is the rules for login pages that no longer exist.
- **The page pass** takes about 4 ms in all on a reader page (18 passes while it loads). The slowest single step is the weekday names on Originals, 6 ms, once.
- **CANVAS** needs about 8 ms more layout while loading, for measuring the category row. Accepted.
- **Splitting `:is()` lists at the end of a selector** (the advice above) gave nothing beyond the noise here, so existing ones stay. Follow it in new rules.
- **Firefox, one comment added to a long list** (theme on / off): 25 comments 3 / 2 ms, 100 comments 8 / 4 ms, 400 comments 25 / 16 ms. It grows with the length of the list, not with its square.
- **Extension in Chrome:** the script starts about 7 ms after the page's first byte and runs for about 6 ms; the page's first paint comes at 63 to 68 ms. The toolbar menu paints after 12 ms.
