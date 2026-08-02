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
open_tab → navigate → wait_for_selector → extract / get_html / get_markdown
         → (click / type) → re-extract → close_tab
```

1. **`open_tab` first**, and pass the `tab` handle it returns on every later call
   — see the rule below. It's not optional politeness; skipping it silently
   corrupts other agents' work (and yours).
2. **`navigate`.** It loads the page, waits for load, and settles past Cloudflare
   interstitials. Calling `get_html`/`run_js` with no tab fails with `NO_TAB`.
   Check the return: `{ settled, onChallenge }` — `onChallenge: true` means
   you're still on a bot-check.
3. **`wait_for_selector` before you extract or interact.** Modern pages render
   content (and ratings, prices, microdata) asynchronously *after* load. If you
   extract immediately you'll often get a skeleton. Wait for a selector that only
   exists once the real content is there.
4. **Extract**, then interact and re-extract as needed. `close_tab` when done.

## Drive your own tab — always

The browser is shared — with other agents, and with the human whose Chrome this
is. So you work only in tabs **you** opened:

1. **Open your own tab first.** `open_tab` before your first navigation; pass its
   handle as `tab` on every call after that.
2. **Keep using it.** That tab is yours for the session — don't open a fresh one
   per step.
3. **Never drive a tab you didn't open.** Not another agent's, and not one the
   human has open. `list_tabs` can show tabs that aren't yours; seeing one is not
   permission to use it.
4. **Open more if you need them — and close what you open.** Several at once is
   fine (a list page in one, details in others); `close_tab` each when done.
5. **If your tab is gone, open a new one.** A closed tab returns
   `NO_TAB: tab t2 was closed — open_tab or navigate again`. Just `open_tab` and
   carry on — never fall back to some other tab that happens to exist.

**Why it matters:** if two agents both fall back to the shared default tab they
navigate it out from under each other, and **the collision is silent** — you get
the other agent's page back under your own request, with no error and nothing in
the result to warn you. This is most common with **subagents, which typically
inherit their parent session's MCP connection and therefore share one default
tab.** Hijacking a tab the *human* is using is worse still.

> **Limitation, stated plainly:** the shared default tab has **no cross-agent
> protection**. Pluckor cannot detect which agent is calling (one connection
> carries no per-caller identity), so it cannot warn you about a collision or
> allocate a tab for you. Opening your own tab is the control — nothing else
> catches this for you.

## Tools, and when to reach for each

| Tool | Use it to… | Notes |
|---|---|---|
| `navigate {url, settleMs?}` | Go to a page | Returns `{finalUrl, settled, onChallenge}`. Settles past Cloudflare automatically. |
| `wait_for_selector {selector, timeoutMs?, visible?}` | Wait out async content | **No CDP.** Use before extracting/interacting. |
| `get_html {selector?}` | Read the rendered DOM | **No CDP, no fingerprint.** Returns `{html, url, truncated}`. Truncates ~32 MB. |
| `get_markdown {selector?, maxChars?}` | Read the page as clean Markdown | **No CDP.** Auto-detects the article/main root (skips nav/aside/footer) — ~10× fewer tokens than `get_html` for reading prose. Returns `{markdown, url, title, chars, truncated, root}`. |
| `snapshot {selector?, maxChars?}` | Map the page to act on it | **No CDP.** Ref-stamped list of actionable elements (+ heading/landmark context). Act by `ref` (e.g. `e12`) instead of guessing selectors. Refs refresh each snapshot. Returns `{tree, count, url, title, truncated}`. |
| `extract {fields, container?}` | Pull structured data | **No CDP.** `fields`: name → selector (its text) or `{selector, attr, html}`. `container` → one record per match. `href`/`src` come back absolute. Returns `{record}` or `{records, count}`. |
| `extract_links {selector?, within?, pattern?, limit?}` | Harvest URLs for crawling | **No CDP.** Absolute, deduped. `pattern` = substring the URL must contain. Returns `{links, count}`. |
| `run_js {expression, awaitPromise?, captureConsole?}` | Run JS / read computed state | Returns `{value}` (JSON-serializable). `captureConsole:true` also returns the script's own `{logs, error}`. CDP. |
| `click {selector \| ref}` | Trusted click | `isTrusted=true`. Buttons/links/checkboxes. CDP. |
| `type {selector \| ref, text, clear?}` | Trusted text entry | Fires real input events (React/Vue see it). Replaces contents unless `clear:false`. CDP. |
| `press_key {key, selector? \| ref?}` | Keyboard input | `Enter` to submit, `Escape`, `Tab`, arrows, or a char. `selector`/`ref` focuses first. CDP. |
| `select_option {selector \| ref, value?/label?/index?}` | Native `<select>` | **No CDP.** `type` can't drive a native select — use this. Fires `change`. |
| `hover {selector \| ref}` | Reveal on hover | Menus, tooltips, hover-lazy content. CDP. |
| `scroll {y?, mode?}` | Scroll (lazy-load, infinite feeds) | `wheel` default (no CDP); `gesture` for momentum (CDP). |
| `go_back` / `go_forward` / `reload {bypassCache?}` | History / refresh | **No CDP.** Waits for load + settle past interstitials. |
| `screenshot {fullPage?, scroll?, selector?, format?, quality?, filename?, save?}` | See the page (vision) / save it | Viewport by default (no CDP). `scroll:true` stitches a long shot (no CDP, triggers lazy-load); `fullPage:true` is a one-shot full page (CDP, exact); `selector` clips an element (CDP). `filename` (or `save:true`) writes it to the download folder and returns the path instead of the inline image. |
| `capture_requests {record?, stop?, pattern?, status?, …}` | See/grab network traffic | Default reads recent request metadata (**no CDP**): URLs, status, headers, timing, errors. `record:true` → act → `stop:true` captures response **bodies** (CDP). |
| `wait_for_response {pattern, status?, timeoutMs?}` | Wait for an API call | **No CDP.** Blocks until a matching request completes — smarter than `wait_for_selector` on API-driven pages. |
| `wait_for_network_idle {idleMs?, threshold?, timeoutMs?}` | Wait for the page to settle | **No CDP.** Blocks until ≤`threshold` requests are in flight for `idleMs`. Use when no single request or selector marks "done". Ignores long-poll/SSE older than 30s. |
| `wait_for_function {expression, timeoutMs?}` | Wait on a JS condition | Polls until the expression is truthy (CDP). For conditions a selector can't express. |
| `wait_for_human {reason?, until?, timeoutMs?}` | Hand off to a human | **No CDP.** For an interactive Turnstile, login, or 2FA. Blocks until the challenge clears (auto) or `until` appears. Focuses the window + notifies + shows an on-page banner. |
| `capture_console {level?, limit?}` | Read the page's console/errors | **No CDP.** The page's own `console.*` + uncaught errors, buffered since load. Filter by `level`. |
| `get_cookies {url?, name?}` / `set_cookie {name, value, …}` | Cookies | **No CDP.** Read/set cookies for the page; persist in the profile (pull an auth cookie, seed a session). |
| `get_local_storage {key?}` / `set_local_storage {key, value}` | localStorage | **No CDP.** Read (a key or all) / write the page origin's localStorage. |
| `download {url, filename?}` | Save a file | **No CDP.** Downloads a URL to disk (a "Download CSV" or media file); returns the path. `filename` is relative to the download folder (no absolute paths). |
| `save_pdf {filename?, landscape?}` | Page → PDF | Renders the page to a PDF on disk (CDP). `filename` relative to the download folder. |
| `open_tab {url?}` / `list_tabs` / `close_tab {tab}` | Work multiple tabs | **No CDP.** `open_tab` returns a `tab` handle; pass `tab` on any tool to drive that tab. **Open your own and never drive one you didn't open.** |
| `run_script {script, secrets?, from?}` | Replay a known workflow in one call | See *Scripting* below. |
| `record_start` / `record_stop` | Record a workflow into a draft script | See *Scripting* below. |
| `status` / `restart` | Daemon health / recovery | `status` reports proxy vs daemon version, `outdated`, browser connected. `restart` bounces the daemon. See *Recovering* below. |

**Every tool takes an optional `timeoutMs`** (ms) that overrides its default time
budget — raise it for a slow page or a long script, lower it to fail fast.

**Every tool takes an optional `tab`** handle (from `open_tab`) to target a
specific tab; omitting it uses your connection's *shared default* tab — which is
exactly the collision you must avoid.

## Structured extraction

Prefer **`extract`** over `run_js` for pulling data — it's declarative (no code)
and **leaves no CDP fingerprint**.

- **One record:** `extract { fields: { title: "h1", price: "[itemprop=price]" } }`
  → `{ record: {…} }`. A field is a selector (its text) or `{ selector, attr, html }`;
  `href`/`src` come back absolute.
- **A whole listing:** add a `container` — `extract { container: ".product-card",
  fields: { name: ".title", url: { selector: "a", attr: "href" } } }` →
  `{ records: […], count }`, one per card.

**The list → detail crawl** is the workhorse — `extract_links`, then `extract`:

```
navigate       the listing
extract_links  { pattern: "/products/" }   → [url, url, …]   (absolute, deduped)
  for each url:
    navigate     url
    extract      { fields: { name, price, reviews } }
```

Always `wait_for_selector` for real content before extracting. Detail pages often
hold fields the list omits (full review counts, pricing, precise ratings).

## Network capture

The data you want is often in the **JSON the page already fetched** (past
Cloudflare) — grab it directly instead of scraping the DOM.

- **What it fetched / what failed (no CDP):** `capture_requests { pattern: "/api/" }`
  lists matching requests with status, headers, and timing;
  `capture_requests { status: "failed" }` or `{ status: ">=400" }` surfaces
  errored/4xx requests. Great for debugging an empty extraction.
- **Grab a response body (CDP):** record → act → stop:
  ```
  capture_requests { record: true, pattern: "/api/" }
  navigate            (or click the thing that fires the request)
  capture_requests { stop: true }    → requests with { url, status, body, … }
  ```
- **Wait for it:** `wait_for_response { pattern: "/api/results" }` blocks until
  that request completes. `wait_for_network_idle` when no single request marks
  "done".

Bodies need the CDP recording window; metadata and the waits don't.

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

### Reading prose? Reach for `get_markdown`
For an article, blog post, doc, or any text-heavy page you want to *read* (not
scrape into fields), use `get_markdown`. It auto-detects the main content, drops
the nav/sidebar/footer chrome, and returns clean Markdown — typically ~10× fewer
tokens than the raw HTML. Use `get_html`/`extract`/`run_js` when you need
specific fields or exact structure.

### Act by ref instead of guessing selectors
When you're driving a page and don't already know solid selectors, call
**`snapshot`** first — a compact, ref-stamped map of the actionable elements:

```
snapshot            → [e3] textbox "Email"   [e4] textbox "Password"   [e7] button "Sign in"
type  {ref:"e3", text:"me@x.com"}
click {ref:"e7"}
```

Cheaper and far more reliable than dumping `get_html` and guessing a CSS
selector. Refs are re-minted on every `snapshot`; a stale ref fails with a
"snapshot again" hint — so re-`snapshot` after anything that changes the page.
`click`/`type`/`hover`/`press_key`/`select_option` all take a `ref`. (When you
*do* have a robust selector — an id, `data-*`, microdata — use it and skip the
snapshot.)

### Pick robust selectors
Visual class names change. Prefer, in order: `<script type="application/ld+json">`
(parse it), `[itemprop="…"]` microdata, `data-*` attributes, stable ids — then
fall back to classes. (Real example: a listing's star rating lived in a
`class="stars-9"` (= 4.5) element and a `<meta itemprop="ratingValue">`, never in
visible text.)

### Wait, don't guess
If `extract`/`get_html` returns a skeleton or `0` results, the content is
async-rendered. Don't retry blindly — `wait_for_selector` (or
`wait_for_response`) for the signal that real content is there, *then* extract.

### Forms
`navigate` → `wait_for_selector` for the field → `type {selector, text}` →
`click {selector}` the submit → `wait_for_selector` for the result → extract.
`click` and `type` are trusted, so they pass most form/JS handlers. Native
`<select>` needs `select_option`, not `type`.

### Seeing the page
When you can't find a selector, aren't sure of the layout, or need to read
content that lives in an image/canvas, **`screenshot`** returns the rendered page
for a vision model. Default (viewport) and `scroll:true` leave **no CDP
fingerprint**; `fullPage:true` and `selector` use CDP but are pixel-exact. Prefer
`scroll:true` on a long page that lazy-loads as you scroll (it triggers that
loading) — note it repeats any sticky header on each slice, while `fullPage`
doesn't. Images are JPEG and downscaled by default; pass `format:"png"` for
fidelity.

### Debugging an empty result
- **A script's own output:** `run_js { expression, captureConsole: true }` returns
  `{ value, logs, error }` — reach for it when a `run_js` "returns nothing".
- **The page's own console:** `capture_console { level: "error" }` surfaces
  uncaught errors buffered since load.

## Cloudflare & protected sites

- **Passive / managed / JS challenges** ("Just a moment…") clear on their own in
  a real browser; `navigate` waits them out and returns `settled:true`.
- **Tell challenge from content:** if a read looks wrong, check the page title
  and look for `#challenge-form`, a `challenges.cloudflare.com/.../challenge-platform`
  script, or `window._cf_chl_opt`. If present, you're still on the interstitial —
  give it a moment (`wait_for_selector` for real content) and re-read.
- **Interactive Turnstile (the checkbox) is a hard boundary.** A CDP-dispatched
  click can be detected, so don't try to bot through it — call **`wait_for_human`**.
  It focuses the window, notifies, shows an on-page banner, and blocks until the
  challenge clears (auto-detected), then you continue. Same tool for a **login /
  2FA** wall — pass `until` with a selector that only exists once the human is
  through: `wait_for_human { reason: "log in", until: "#dashboard" }`.

## Sessions, login, and the daemon

- The Chrome **profile persists** (`~/.pluckor-bridge/profile`): cookies and
  logins survive across runs. If a site needs a login, the cleanest flow is for
  the **user to run `plk start`, log in once** in the window that opens; every
  later session inherits the session.
- The browser is **shared** across MCP sessions via the daemon — don't assume a
  fresh tab each time. `open_tab` for your own, and `navigate` to set state
  explicitly.

## Recovering a stuck, stale, or outdated browser

The browser lives in a long-running **daemon**. It can go bad — an **older
version** than your tools (after an upgrade), **wedged**, or its **browser died**
— and then browser tools fail even though the connection looks up. Don't retry
blindly: there is a fixed recovery.

- **The signal:** a tool fails with `NO_BROWSER`, `NOT_CONNECTED`,
  `CONNECTION_LOST`, or a timeout (`TIMEOUT` / `NAV_TIMEOUT`). The error text
  will say to call `restart`.
- **The move:** call **`restart`** (stops the daemon even if its pid file is
  stale or it's an outdated version, starts a fresh one, reconnects), then
  **retry the failed tool once**. Optionally `status` first to confirm
  (`outdated: true`, or `daemon: null` / `controlReachable: false`).
- **A single `restart` is the whole fix.** A dropped socket to a healthy daemon
  reconnects on its own, so if `restart` + retry still fails the problem is the
  page/target, not the daemon — stop and report rather than restart-looping.
- **It's shared.** `restart` closes the browser for every session on the machine,
  so use it to recover, not as a routine reset.

## Scripting (replay a workflow)

Once you know a repeatable workflow, capture it as a **script** and replay it in
one call instead of re-driving it step by step — no model turn per step, and
deterministic.

- **`run_script { script, secrets?, from? }`** runs an ordered list of steps
  `[{ tool, params }]` in sequence. Value-producing steps (`extract`, `snapshot`,
  `get_*`, …) land in `data`; every step is traced in `steps` with timing and any
  error. A step's `onError: "continue"` presses past a failed action (the default
  halts). Put credentials in `secrets` and reference them as `${SECRET:name}` in
  params — they're never stored in the script.
- **Guard and verify each step with assertions.** A step takes `pre` (checked
  before it runs) and/or `expect` (its effect contract, checked after), at the
  layer that is the truth for that step:
  - `network` — a request fired: `{ method, url (glob), status }`
  - `url` — `{ path | pathEquals | hash | query | contains | equals }`
  - `selector` — `{ state: present | absent | visible }`
  - `text` — `{ contains | equals | matches }`
  - `count` — `{ min | max | equals }`

  Each assertion's `onFail` is `halt` (default — stops the run), `warn` (records
  and continues), or `retry` (safely re-checks the effect a few times; it never
  re-runs the step). Verdicts land in the `assertions` channel, never blended
  with your `data`. **Prefer `network` where a step hits a server** — it catches
  what a DOM check can't, like a page that renders "Success!" over a `402`.

  ```jsonc
  { "tool": "click", "params": { "selector": "button[type=submit]" },
    "expect": [
      { "assert": "network", "method": "POST", "url": "**/login", "status": 302 },
      { "assert": "url", "pathEquals": "/" },
      { "assert": "selector", "selector": "a[href='/logout']", "state": "present" }
    ] }
  ```

- **Recover from a halt.** A halted run returns `outcome: "halted"`, `haltedAt`,
  and a `failure` payload — the failing contract plus a page snapshot
  (structure/url/title) at the point of divergence. Fix the offending step and
  call **`run_script { script, from: haltedAt }`** to resume from the fault, not
  the top — a mutating step at the resume boundary is **not** re-fired (its state
  contracts are re-checked instead), so you won't double-submit.
- **Record instead of hand-writing.** `record_start`, do the workflow normally,
  then `record_stop` returns a draft script — your steps plus **candidate
  assertions** (marked `candidate: true`) inferred from what actually changed:
  the status a request returned, the URL it landed on, how many rows came back.
  Password fields are auto-redacted to `${SECRET:…}`. **Curate before saving:**
  trim exploratory reads, accept/edit the candidates, replace snapshot `ref`s
  with durable selectors, and add explicit `wait_for_*` steps.
- **Author for replay:** use **durable CSS selectors** (snapshot `ref`s are
  ephemeral), and add explicit `wait_for_*` steps — replay runs with no pauses
  between steps.
- **Assertions are CDP-free** (`chrome.scripting` + the passive network buffer),
  so guarding a script adds **no automation fingerprint** — assert freely,
  including on protected sites. A step only uses CDP if the step's own tool does.
- Scripts are deliberately **linear** — no loops, no branching, no data flowing
  between steps. A script does the deterministic part; the moment something needs
  a decision, that's your job again.

## Fingerprint discipline

Reads leave **no automation fingerprint** — they go through `chrome.scripting` /
tab APIs, no CDP: `navigate`, `get_html`, `get_markdown`, `wait_for_selector`,
`snapshot`, `extract`, `extract_links`, `wait_for_response`,
`wait_for_network_idle`, `wait_for_human`, `capture_console`, `select_option`,
`go_back`/`go_forward`/`reload`, cookies/localStorage, tab tools, `download`,
`capture_requests` metadata, and `screenshot`'s viewport/`scroll` modes. Script
**assertions are CDP-free too.**

The interaction tools attach `chrome.debugger` while they run — `run_js`,
`click`, `type`, `press_key`, `hover`, `wait_for_function`, `scroll` gesture
mode, `save_pdf`, `screenshot`'s `fullPage`/`selector` modes, and
`capture_requests`'s body-recording session. That shows Chrome's "started
debugging this browser" infobar and is a (small) detection surface. **Prefer
reads; escalate only when you must interact**, and on the most
aggressively-monitored targets favor `get_html`/`extract` over `run_js`.

## Gotchas checklist

- **`open_tab` first, drive only your own handle, close what you open** — a
  collision on the shared default tab returns someone else's page **silently**.
  If your tab is gone (`NO_TAB`), open a new one; never borrow an existing tab.
- **Navigate before you read**, or you get `NO_TAB`.
- **Browser tools failing with `NO_BROWSER`/`NOT_CONNECTED`/`CONNECTION_LOST`/
  timeout?** Call `restart` once, then retry — don't spin.
- **Wait for async content** before extracting — skeletons are the usual failure.
- **`run_js` returns JSON only** — no DOM nodes; return text/HTML/plain objects.
- If you build a `run_js` expression by stringifying a **compiled** function (TS/
  esbuild), it may reference an injected `__name` helper → `ReferenceError` in the
  page. Either write the expression as plain JS, or prepend
  `const __name=(f)=>f;`.
- **Large pages truncate** at ~32 MB (`get_html` sets `truncated:true`).
- A visible Chrome **window opens**; that's expected, not a bug.
