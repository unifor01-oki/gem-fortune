# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

"보석 운세": a Korean-language fortune app based on saju (four pillars) and gemstones. A single `index.html` holds all HTML, CSS and vanilla JS. No build step, dependencies, network requests, linter or test suite. Run it by opening `index.html` in a browser.

## Architecture

Two `<script>` blocks:

1. **`<script id="engine">`**: pure calculation, no DOM access. Keep it that way so it can be extracted and run in Node.
   - Dates are integer Julian day numbers (`toJdn` / `fromJdn`). Lunar input is converted with the embedded table `LUNAR` (1900-2049, five hex digits per year: leap month number << 13, then one bit per month for 30 days). Do not go back to the `Intl` `dangi` calendar: its output format varies by browser, and it is one day off for lunar 2017-02.
   - Pillars are `{ s, b }` (stem 0-9, branch 0-11). The year pillar changes at 입춘 and the month pillar at solar terms, via `sunLongitude`.
   - `buildSaju(jdn, hour)` returns pillars, element counts, and `fav` (how favourable each of the 5 elements is, -1..1).
   - `fortune(saju, tab, jdn)` returns everything a period view needs. `business(saju, jdn, today)` builds the monthly business view (five `BIZ_NAMES` scores, recommended dates, 12-month flow); the '사업' area score is the mean of those five. `match(mine, yours, today)` does the same for compatibility; its score must be symmetric when the two people are swapped.
   - `GEMS` is the gem data; every element needs at least two gems because `match` picks two different ones.
2. **UI script**: reading texts, then `gemSvg` (gem drawings), state, view builders, image card, form.
   - State: `birth` and `saju` (each `{ me, partner }`), `editing` (`'me'`, `'partner'` or `null`), `tab`, `anchor` (the viewed date). `unit()` maps the `biz` tab to month navigation.
   - The page always opens on the registration form (`editing = 'me'`), with empty fields (`EMPTY`). 1950-01-01 appears only as a faint placeholder and must never be registered as a value. `#reset` only empties the fields; the result changes on submit. The menu is visible in every state; `openTab(k)` submits the form first when it is showing my details.
   - `#home` (logo and name) returns to the opening form, keeping what was entered during this visit. The mark (crescent holding a gem) is drawn twice, inline in the header and as the data-URI favicon, so change both together.
   - `render()` rebuilds the result view from state with `replaceChildren`. `openForm(who)` shows the shared input form for either person.
   - `paint(gem)` sets `--h` / `--s`; every colour in the page derives from the current gem.
   - `drawPage(label)` copies the rendered hero and result sections onto a canvas at their on-screen positions (text, boxes, borders, bars, SVGs). It skips `#sharing` and `details`. New visual CSS such as gradients, background images or pseudo-elements will not appear in the image unless `drawElement` handles it. Canvas size is capped for phones. No birth date digits in it.
   - Sharing: `#share-site` shares `SITE_URL`; `#share-page` shares only the current page as an image, then falls back to text (`asText` turns charts into ■□ bars; extend it when adding a new chart type), then to copying. Saved files are JPEG with ASCII-only names, because phones rejected the earlier PNG with a Korean name.
   - Saving (`#save-image`, one button; the user rejected a separate "open in default browser" button): iOS uses the share sheet with files only, because a web page cannot write to Photos directly. Android browsers use `a[download]`. `ANDROID_APP` (in-app browsers, which block downloads) calls `saveOutside()`, which hands the page to the default browser through `#open=` in the URL hash; `restoreFromLink()` validates it, clears the address and saves automatically. Never move that data to the query string, which would reach the server. The last resort is an on-page image to long-press. On touch devices the image is made in advance when the buttons scroll into view, so that iOS does not refuse the share sheet.
   - `#share-site` and `#share-page` must always be visible, because many phone in-app browsers lack file sharing.

`localStorage` keys: `gem-fortune-partner` only. My own birth date is deliberately not saved: the user wants every visit to start from an empty form. The old `gem-fortune` key is removed on load. Keep the partner format `{ cal, y, m, d, leap, hour, name? }` backwards compatible.

## Text tables

- `THEME` is keyed by the ten gods (십신). Items in `y` end in "-기" and `n[0]` ends in "것", because `flow()` embeds them in sentences.
- Never show saju jargon on screen (비견, 정재, 간지, 천간, 지지, 육합, 일간, 오행 and so on). The user found it hard to understand. Those names are internal keys only: show `EASY[name]` for the ten gods, plain element names from `EL_NAME`, and clock times from `hourLabel`. `EASY` values must end in a final consonant because "이" is appended directly. The one exception is the old hour name in brackets in the birth-time list.
- `BIZ` is the business counterpart of `THEME`; `k` is a short label for the month list.
- 5-item arrays follow the order 비겁, 식상, 재성, 관성, 인성. 3-item arrays follow the order high, middle, low (`LEVEL`).
- Attach particles to variable words with `josa(word, '이/가')`. It does not handle digits.
- Texts should be concrete: name a situation and an action rather than a vague mood.

## Conventions

- UI text and code comments are in Korean.
- User text (the partner's name) is only ever set as text through `el()`. `innerHTML` is used only for `gemSvg`, whose input is the fixed `GEMS` data.
- Colours need both light and dark values. The header (`.velvet`) is dark in both themes. `.bar-top` (logo row and menu row) is sticky at the top; keep `scroll-padding-top` larger than its height.
- Minimum touch target is 44px, focus is moved deliberately after view changes, and `prefers-reduced-motion` is respected.
- Fonts are local stacks only (Noto Serif KR for headings, with fallbacks). Do not add web fonts or CDNs.

## Checking changes

- Engine: extract the `engine` script and run it in Node. Known values: 2000-01-01 is a 무오 day; 1990-05-15 미시 is 경오 신사 경진 계미; lunar 2024-01-01 is 2024-02-10; lunar 1963-04-01 is 1963-04-24 and leap 1963-04-01 is 1963-05-23; lunar 2017-02-01 is 2017-02-26; the year pillar changes on 2024-02-04 at about 17:27 KST.
- UI: check all six tabs and the registration form at 320, 360, 768 and 1200px for horizontal overflow, in light and dark mode, plus image saving.
- Serve over a temporary local port when testing so the user's saved `file://` data is not touched.
- Update `README.md` when user-visible features change.
