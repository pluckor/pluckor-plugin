---
name: pluckor
description: >-
  Extract data from web pages an agent otherwise can't reach — sites that block
  headless/Playwright/datacenter scraping, Cloudflare-protected pages, or content
  behind a login — by driving a real Chrome through the Pluckor MCP tools
  (navigate, get_html, run_js, wait_for_selector, click, type, scroll). Use when
  asked to scrape or extract from a "hard"/protected/Cloudflare site, a logged-in
  site, or whenever the user says to use Pluckor or "the browser" for extraction.
---

# Pluckor: driving a real browser to extract data

Pluckor gives you a **real Chrome** running on the user's machine (real profile,
residential IP). Reads happen through a content script — no CDP, no
`navigator.webdriver` — so you get through sites that block headless browsers,
Playwright, and Cloudflare. The data comes back to you as structured values.

## When to use it (and when not)

**Use Pluckor when:** the target blocks normal scraping (Cloudflare, "Just a
moment…", 403s, headless detection), needs a logged-in session, or renders
content with client-side JavaScript that a plain HTTP fetch won't see.

**Don't reach for it when:** there's a public API or the page is static HTML a
simple fetch handles — that's faster and cheaper. Pluckor opens a real browser
window; use it when you actually need a browser.

## The golden path

Almost every task follows this loop. **Do the steps in order — skipping them is
the #1 cause of empty/garbage results.**

```
navigate  →  wait_for_selector  →  get_html / run_js  →  (click / type)  →  re-extract
```

1. **`navigate` first, always.** It opens/repoints the controlled tab, waits for
   load, and settles past Cloudflare interstitials. Calling `get_html`/`run_js`
   before `navigate` fails with `NO_TAB`. Check the return: `{ settled,
   onChallenge }` — `onChallenge: true` means you're still on a bot-check.
2. **`wait_for_selector` before you extract or interact.** Modern pages render
   content (and ratings, prices, microdata) asynchronously *after* load. If you
   extract immediately you'll often get a skeleton. Wait for a selector that only
   exists once the real content is there.
3. **Extract**, then interact and re-extract as needed.

## Tools, and when to reach for each

| Tool | Use it to… | Notes |
|---|---|---|
| `navigate {url, settleMs?}` | Go to a page | Returns `{finalUrl, settled, onChallenge}`. Settles past Cloudflare automatically. |
| `wait_for_selector {selector, timeoutMs?, visible?}` | Wait out async content | Read-only (no CDP). Use before extracting/interacting. |
| `get_html {selector?}` | Read the rendered DOM | **No CDP, no fingerprint.** Returns `{html, url, truncated}`. Truncates ~32 MB. |
| `run_js {expression, awaitPromise?}` | Extract structured data / read computed state | Returns `{value}` — **must be JSON-serializable**. Uses CDP (debugger infobar). |
| `click {selector}` | Trusted click | `isTrusted=true`. For buttons/links/checkboxes. |
| `type {selector, text, clear?}` | Trusted text entry | Fires real input events (React/Vue see it). Replaces contents unless `clear:false`. |
| `scroll {y?, mode?}` | Scroll (lazy-load, infinite feeds) | `wheel` default (no CDP); `gesture` for momentum. |

## Extraction patterns

### Read with `get_html`, compute with `run_js`
- **`get_html`** is the stealthy reader (content script, no CDP). For
  fingerprint-sensitive targets, prefer `get_html` and parse the HTML on your
  side over `run_js`.
- **`run_js`** is the convenient structured-extractor: run a DOM query in the
  page and get JSON back. Example:
  ```js
  // run_js expression — returns a JSON array straight to you
  Array.from(document.querySelectorAll('.product-card')).map(c => ({
    name: c.querySelector('[itemprop="name"]')?.textContent.trim(),
    href: c.querySelector('a[href*="/product/"]')?.getAttribute('href'),
  }))
  ```
  `run_js` returns values **by value**, so they must be JSON-serializable — you
  can't return a DOM node. Return `.textContent` / `.outerHTML` / plain objects.

### Pick robust selectors
Visual class names change. Prefer, in order: `<script type="application/ld+json">`
(parse it), `[itemprop="…"]` microdata, `data-*` attributes, stable ids — then
fall back to classes. (Real example: a listing's star rating lived in a
`class="stars-9"` (= 4.5) element and a `<meta itemprop="ratingValue">`, never in
visible text.)

### Wait, don't guess
If `run_js`/`get_html` returns a skeleton or `0` results, the content is
async-rendered. Don't retry blindly — `wait_for_selector` for the element that
signals real content, *then* extract.

### Multi-page (list → detail) in one session
The browser persists across calls, so do list pages and detail pages in the same
session: `navigate` the list → extract item URLs → for each, `navigate` the
detail page → extract. Detail pages often hold fields the list omits (full review
counts, pricing, precise ratings).

### Forms
`navigate` → `wait_for_selector` for the field → `type {selector, text}` →
`click {selector}` the submit → `wait_for_selector` for the result → extract.
`click` and `type` are trusted, so they pass most form/JS handlers.

## Cloudflare & protected sites

- **Passive / managed / JS challenges** ("Just a moment…") clear on their own in
  a real browser; `navigate` waits them out and returns `settled:true`.
- **Tell challenge from content:** if a read looks wrong, check the page title
  and look for `#challenge-form`, a `challenges.cloudflare.com/.../challenge-platform`
  script, or `window._cf_chl_opt`. If present, you're still on the interstitial —
  give it a moment (`wait_for_selector` for real content) and re-read.
- **Interactive Turnstile (the checkbox) is a hard boundary.** A
  CDP-dispatched click can be detected, so don't try to bot through it — surface
  it as needing a human.

## Sessions, login, and the daemon

- The Chrome **profile persists** (`~/.pluckor-bridge/profile`): cookies and
  logins survive across runs. If a site needs a login, the cleanest flow is for
  the **user to run `plk start`, log in once** in the window that opens; every
  later session inherits the session.
- The browser is **shared** across MCP sessions via the daemon — don't assume a
  fresh tab each time. `navigate` to set state explicitly.

## Fingerprint discipline

Reads (`navigate`, `get_html`, `wait_for_selector`) leave **no automation
fingerprint** — they're content-script / tab APIs, no CDP. The interaction tools
(`run_js`, `click`, `type`, `scroll` gesture) attach `chrome.debugger`, which
shows Chrome's "started debugging this browser" infobar and is a (small)
detection surface. **Prefer reads; escalate only when you must interact**, and on
the most aggressively-monitored targets favor `get_html` + parse over `run_js`.

## Gotchas checklist

- **Navigate first**, or you get `NO_TAB`.
- **Wait for async content** before extracting — skeletons are the usual failure.
- **`run_js` returns JSON only** — no DOM nodes; return text/HTML/plain objects.
- If you build a `run_js` expression by stringifying a **compiled** function (TS/
  esbuild), it may reference an injected `__name` helper → `ReferenceError` in the
  page. Either write the expression as plain JS, or prepend
  `const __name=(f)=>f;`.
- **Large pages truncate** at ~32 MB (`get_html` sets `truncated:true`).
- A visible Chrome **window opens**; that's expected, not a bug.
