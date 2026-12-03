# Site Review Remediation Plan — 2026-07-30 (v2, post-Codex verification)

Compiled from three independent read-only audits (design, motion, security), then verified
against the codebase by Codex. **Codex found 7 outright false positives and ~20 corrections;
all are folded in below.** Items removed in verification are listed at the end so they are not
re-raised later.

Every item carries a `file:line` anchor, a severity, and a category. **[DESIGN.md]** marks
code↔doc conflicts requiring a documentation change per CLAUDE.md.

**Status: awaiting user approval. No site code has been changed.**

Scope: `index.html`, `contact.html`, `resume.html`, `case-study-wyatt.html`, `aiplaylists.html`,
`medialog.html`, `sandbox.html`, `projects/*/`, `portfolio/`, `src/**`, `worker/**`,
`scripts/encrypt-portfolio.mjs`. Excluded as non-build-inputs: `cursor-lab.html`, `styleguide.html`.

---

## Phase 0 — Security

### S1. Gated-portfolio passwords are low-entropy against a permanent public ciphertext archive
**Severity: HIGH** · `scripts/encrypt-portfolio.mjs:25,73-92`, `src/sections/portfolio-gate.js:38-69`, `public/data/portfolios/*.enc.json`

The crypto construction is **verified correct**: PBKDF2-HMAC-SHA256 @ 600,000 iterations (OWASP's
2026 floor), 16-byte salts, 12-byte IVs, zero salt or IV reuse across all ~80 historical blobs,
600k from the first commit `5fbff23`. The weakness is password entropy plus permanence.

~80 distinct historical `.enc.json` blobs exist across all refs. Git history is public and
`gh-pages` is the serving branch, so every blob is permanently downloadable and decryptable with
whatever password was live at that commit.

**Rotation alone remediates nothing already published.** One crack exposes a client's entire
editorial history.

Live passwords are short, single-token, dictionary-range. Cost: PBKDF2 @ 600k ≈ 2,500 guesses/sec/GPU;
8-GPU rig ≈ 20k/sec; a 10⁹-candidate wordlist+rules run finishes in ~14 hours.

*Exploit:* fetch `/data/portfolios/<slug>.enc.json` or clone the repo, extract salt/IV/ciphertext,
run hashcat mode 10900 offline. No request touches the site, so the unlock notification never fires.

> **⚠️ Corrected by Codex — the original plan's order was destructive.**

**Blockers to clear first:**
1. ✅ **DECIDED (2026-07-30): retire `every`.** `every.enc.json` is live but
   `portfolio-data/every.json` and its password are gone, so it cannot be re-encrypted. Delete
   `public/data/portfolios/every.enc.json` and the `portfolio/every/` page; remove the slug from
   `Projects.json` and `KNOWN_SLUGS` in `worker/portfolio-unlock/src/index.js`.
2. **`git-filter-repo` is not installed.** `brew install git-filter-repo`.
3. Do the rewrite in a **fresh clone**, not this working tree.

**✅ DECIDED (2026-07-30): full rewrite + rotate.** Both parts authorized, including force-push to
`dev` and `gh-pages`. Re-clone required on the other machine afterward.

**Corrected sequence (order matters):**
1. Retire `every` (delete ciphertext, page, and slug registrations).
2. Install `git-filter-repo`; take a full backup clone.
3. **Rewrite history first** — purge `public/data/portfolios/` from all refs.
4. **Then** generate new 20+ char / 6+ diceware passwords and re-encrypt, committing only the
   fresh blobs. Encrypting before filtering would delete the new ciphertext too.
5. Force-push `dev` and `gh-pages`; re-clone on the other machine (MacBook/Mac Studio pair).

**Honest framing:** history rewriting is **exposure reduction, not complete remediation.**
Already-published ciphertext may persist in forks, CDN caches, the Wayback Machine, and any prior
clone. Treat previously-gated content as potentially compromised regardless.

> **Requires explicit user sign-off** — history rewrite + force-push to the production branch.

### S2. Portfolio password travels in the query string and is server-logged
**Severity: MEDIUM** · `src/sections/portfolio-gate.js:163-164`, cleanup at `:81-87`

`clearPasswordFromUrl()` runs *after* the document request completes — it sanitizes the address bar
only. `GET /portfolio/design/?p=SECRET` reaches Cloudflare (which logs full request URIs) and the
GitHub Pages origin with the password in the request line.

*Exploit:* a convenience link shared with a client puts the plaintext password into Cloudflare log
retention, GitHub Pages access logs, the recipient's synced browser history, and any corporate
TLS-inspecting proxy. Combined with S1, that yields the full history.

**Fix:** read from `location.hash` (`#p=…`) instead of `location.search`. Fragments are never
transmitted to servers. Re-issue any shared links.

### S3. `homepage-visit` worker accepts unauthenticated, unrate-limited D1 writes
**Severity: MEDIUM** · `worker/homepage-visit/src/index.js:63-84`, guard at `worker/shared/utils.js:22-26`

`guardRequest` checks only `Origin`/`Referer` — both attacker-controlled. **No rate limiting of any
kind**; each accepted request `INSERT`s into D1. Bot filters are ineffective:
`cf.botManagement?.score` (`:19`) is `undefined` without paid Bot Management (dead branch), and
`BOT_UA_RE` (`:27`) is defeated by a normal Chrome UA.

*Exploit:* a `curl` loop with spoofed `Origin` and Chrome UA saturates D1 row quota and write billing
from one host, and poisons all analytics. SQL is parameterized and fields `trunc()`-capped — this is
cost/availability, not injection.

> **Corrected:** the original fix assumed a KV binding that **does not exist** in
> `worker/homepage-visit/wrangler.toml`, and copying the unlock limiter verbatim (1 event / 30 min)
> would discard legitimate repeat analytics.

**Fix — decide policy first, then implement:**
1. Choose the rate policy (suggested: ~1 write per IP-hash per 5 min for pageview dedup, plus a
   separate daily global write cap as a cost circuit-breaker — these are two different mechanisms).
2. Provision a KV namespace for this worker **or** use a Cloudflare rate-limiting rule at the edge
   (cheaper, no binding needed, and it rejects before the worker bills).

### S4. Unlock notifications are forgeable
**Severity: LOW-MEDIUM** · `worker/portfolio-unlock/src/index.js:9-42,86-119`

Same spoofable header guard. `KNOWN_SLUGS` is public.

> **Corrected:** the limiter permits **one notification per slug/IP per 30 min**, not three.

The limiter does hold (`CF-Connecting-IP` is Cloudflare-set, unspoofable), so this is unbounded only
with rotating IPs. The damage is signal quality: unlock alerts are the **only** detection mechanism
for gated access, and can be flooded with fabricated events until the owner stops trusting them —
cover for a real unlock.

> **Corrected:** a shared HMAC secret in browser JavaScript is public and therefore forgeable —
> it is not a fix.

**Fix:** Cloudflare Turnstile, or another server-verifiable challenge.

### S5. ~~`escHtml()` used in attribute contexts~~ — **REMOVED, false positive**
Both `src/main-medialog.js:42` and `src/main-aiplaylists.js:38` define **local** `escHtml()`
functions that escape `& < > " '`. Neither imports the weaker helper from `src/utils/escape.js`.
Independently verified. No action.

### S6. Playwright a11y dumps tracked in `public/` and deployed
**Severity: LOW** · 14 tracked files under `public/images/portfolio/*/.playwright-cli/`; confirmed in `dist/`

Contents are a11y snapshots of the **public homepage only** — no gated content, no credentials. The
lesson is that anything in `public/` is silently published; a future dump of an *unlocked* portfolio
page would be a direct content leak.

> **Corrected:** `.gitignore:187` **already contains** `.playwright-cli/` — no new rule needed. And
> `git rm --cached` leaves the files on disk, so local Vite builds keep copying them into `dist/`.

**Fix:** delete the tracked files normally (`git rm -r`, not `--cached`).

### S7. Dev fail-open branch ships in the production bundle
**Severity: INFORMATIONAL** · `src/sections/portfolio-gate.js:214-218`

`if (payload.dev === true)` unlocks with any password. Not currently exploitable —
`portfolioDevServer()` (`vite.config.js:52-74`) registers only `configureServer`, so unlike
`portfolioCleanUrlRedirect` it never runs under `vite preview` or production, and production
`.enc.json` files are static. But the bypass ships.

> **Corrected:** guarding only the branch leaves `isDev = payload.dev === true`, so downstream
> tracking logic still treats a production payload as dev.

**Fix:** `const isDev = import.meta.env.DEV && payload.dev === true;` then branch on `isDev`.

### S8. No security response headers
**Severity: INFORMATIONAL** · sequence **last**

No `public/_headers`, no meta CSP, no worker-set headers. Missing CSP, `X-Frame-Options` /
`frame-ancestors`, `Referrer-Policy`, `X-Content-Type-Options`, HSTS. GitHub Pages cannot set
headers — **Cloudflare Transform Rules can**, and the domain is already proxied.
`Referrer-Policy: no-referrer` also hardens S2.

> **Corrected — sequenced too early originally.** A global CSP must first inventory: Typekit
> (`use.typekit.net`), Google Fonts, `fonts.cdnfonts.com`, YouTube embeds, Formspree, the media CDN
> and raw R2, and inline styles. **Resolve D2 and D3 first** so the allowlist doesn't have to cover
> fonts you're about to delete.

Related: `experiments/*/index.html` (deployed via `vite.config.js:94`) hardcode the raw R2 endpoint
`https://pub-722bb50dc4774406afca73534059fdd8.r2.dev/...` — an unintended second origin bypassing
the CDN. **Corrected:** "repoint at `CDN_BASE`" isn't directly possible in static HTML — use the
literal `media.randycounsman.com` hostname, or populate from JS.

**Fix:** inventory origins → author the Transform Rule → deploy → test with CSP report-only first.

### Security — verified clean (do not re-investigate)
- **Crypto construction** — 600k iterations from first commit, zero salt/IV reuse across ~80 blobs,
  AES-256-GCM auth tag *is* the password check (no separate comparison to attack), GCM verification
  is constant-time and moot for an offline attacker anyway.
- **Git history plaintext leak — genuine all-clear.** `portfolio-data/` never committed on any ref
  (`.gitignore:206`); `public/data/portfolios/` has only ever held `*.enc.json`; the three
  `portfolio/<slug>/index.html` were empty JS-populated shells from initial commits (`5fbff23`,
  `9588979`, `2e18a44`); `.env` never tracked.
- **Hardcoded secrets** — full tracked scan, all hits false positives. `wrangler.toml` holds only
  KV/D1 IDs (IAM-gated); `RESEND_API_KEY` read from `env`.
- **CORS / SSRF / open proxy** — no ACAO header in `worker/`; both workers return bare `204`s; only
  outbound fetch is a hardcoded Resend URL; unlocking is entirely client-side so there is no
  server-side secret to brute-force; D1 writes parameterized; IPs hashed and dropped.
- **Contact form** — plain POST to Formspree; `src/main-contact.js` uses only `.value` /
  `.textContent`, no `innerHTML`.
- **`target="_blank"`** — every instance carries `rel="noopener"`.
- **Dependencies** — 3 highs (`postcss`, `js-yaml`, `brace-expansion`), all devDependency
  transitives, none shipped to the browser. `npm audit fix` is non-breaking; hygiene, not urgency.

---

## Phase 1 — P0 breakage

### A1. Reduced-motion users permanently lose the hero name, subtitle, and all three hero links
**P0 · defect + [DESIGN.md]** · `src/sections/hero-aperture-dual.js:85` (branch `:82-100`)

The RM branch sets every element to its **scrub-timeline end state**, and `.hero-content`'s end state
is `autoAlpha: 0` — inline `opacity:0; visibility:hidden`, which beats any stylesheet. The function
returns at `:99` and nothing restores it. `reduced-motion.css` only touches
`animation-duration`/`transition-duration` and cannot rescue inline `visibility:hidden`.

`.hero-social` is a child of `.hero-content` (`index.html:288` → `:303`) with three real links —
LinkedIn, Vimeo, contact. Under `prefers-reduced-motion` they are invisible *and* out of the tab
order, permanently. DESIGN.md's Reduced Motion Contract specifies "`opacity: 1` immediately."

> **Corrected — the original one-line fix does not work.** Setting only the parent's `autoAlpha: 1`
> leaves `.hero-name`, `.hero-subtitle`, and `.hero-social` at their own CSS `opacity: 0`, and would
> additionally leave the About content, marquee, and fixed name visible simultaneously — overlapping
> states.

**Fix:** build **one coherent reduced-motion state** — explicitly show the hero children *and* hide
the About/fixed-name overlays. No conflict with the non-RM timeline: the branch returns early.

### A2. Video scrub bar is a `<div>` with a click handler — keyboard-inoperable
**P0 · defect** · `src/styles/project.css:203`, `src/sections/project-video.js:100-108`

`.project-hero__timeline` has `cursor: pointer` and a click-to-seek listener but no `role`, no
`tabindex`, no keyboard handler, and no `:focus-visible` rule (the focus block at `project.css:54-62`
omits it). WCAG 2.1.1 (A).

> **Corrected:** ships on **four** video project pages, not five — `projects/upnext-news/` has no
> video hero.

**Fix:** styled `<input type="range">`, or `role="slider"` + `tabindex="0"` + arrow-key handling +
`aria-valuenow`/`aria-valuemin`/`aria-valuemax`.

---

## Phase 2 — Accessibility

### A3. Four of five project pages have no heading element at all
**P1 · defect** · `projects/pope/index.html:88` *(corrected from :97)*, plus `men-who-built-america/`, `sitting-bull/`, `wyatt-earp/`

Titles render as `<div class="project-credits__title">`; hero titles are bare `<span>`s
(`project.css:140`). No injected headings from the project section modules. Only
`projects/upnext-news/index.html:42` has an `<h1>`. WCAG 1.3.1 / 2.4.6.

**Fix:** `<h1 class="project-credits__title">` in each page **and in `scripts/scaffold-project.mjs`**
— the scaffold is the root cause and propagates to every new page.

### A4. `resume.html` starts at `<h3>`
**P1 · defect** · 6 × `h3`, nothing above; name/title are divs (`resume.css:57`)
**Fix:** name → `<h1>`, each `.section-title` → `<h2>`.

### A5. `case-study-wyatt.html` has no `<h1>`
**P1 · defect** · one `<h2>` only; `.project-title` is not a heading
**Fix:** promote `.project-title` to `<h1>`.

### A10. Project hero videos have no captions track
**P1 · defect** *(raised from P2)* · the **four** video project pages *(corrected from all `projects/*`)*

Narrated trailers, `<video autoplay muted playsinline>`, no `<track kind="captions">`.

> **Corrected:** prerecorded synchronized captions are **WCAG Level A (1.2.2)**, not AA — and a
> standalone transcript does **not** satisfy 1.2.2. Timed VTT is required.

**Fix:** author a per-project `.vtt` and add `<track kind="captions" src="…">`.

### A8. Text-only project-page controls below the 24×24 minimum
**P1 · defect** · `src/styles/project.css:96`, `:187`, `:238`

`.project-hero__close`, `.project-hero__credits-btn`, `.project-hero__sound-btn` are 0.875rem text
with no padding → ~19px hit areas. WCAG 2.5.8 (AA) requires 24×24. `.project-hero__play-btn`
(`:147`, 36px) passes 2.5.8 but fails 2.5.5 (AAA, 44px).

**Fix:** `padding: 0.5rem` or `min-height: 44px; display: inline-flex; align-items: center`.

### A6. Portfolio pages skip `h1` → `h3`
**P2 · defect** · `src/sections/portfolio-gate.js:131`, `src/sections/portfolio-rows.js:859`
Gate renders `<h1>Portfolio</h1>`; rows emit `<h3>` with no `h2` between. If the gate is removed on
unlock, the page has `h3`s and no `h1`.
**Fix:** section headers → `<h2>`; persistent `<h1>` in the unlocked view.

### A7. Homepage `Featured` and `Work` sections have no accessible name
**P2 · defect** · `index.html:345`, `:357-359` — the Work `<h2 class="section-title">` is commented out
**Fix:** `aria-label` on both `<section>`s, or restore a visually-hidden `<h2>`. *(Note: restoring the
heading makes `index.css:690` live again — do not delete it as dead CSS. See D1.)*

### A9. `html { font-size: 16px }` overrides user text-size preference
**P2 · defect** · `src/styles/base.css:17` · WCAG 1.4.4
**Fix:** `font-size: 100%`, or delete the rule.

---

## Phase 3 — Contrast

**Root cause:** DESIGN.md's opacity ramps encode text alphas (0.3, 0.35, 0.4) that fail WCAG AA on
these backgrounds. The AA floor is ~0.55 alpha (dark bg) / ~0.62 (light bg). **Fix D-D9 first**, then
the files.

> **Corrected:** C1 is *not* "the worst on the site" — C7 (1.70:1) and C9 (1.15:1) are worse.
> Two proposed fixes were mathematically wrong; recomputed values below.

| # | Anchor | Current | Ratio | Fix | Sev |
|---|---|---|---|---|---|
| C9 | `src/styles/resume.css:11` `--line` | `oklch(0.21)` on `oklch(0.115)` | **1.15:1** | **`oklch(0.48 0 0)` → 3.12:1** *(0.34 was wrong — gives 1.73:1)* | P1 |
| C7 | `src/styles/index.css:994` newsletter input border | alpha 0.2 | **1.49:1** | **alpha `0.5`** → 4.17:1 vs section, 3.74:1 vs input fill *(0.35 = 2.45:1 and 0.36 = 2.54:1 both fail)* | P1 |
| C8 | `src/styles/index.css:1060` `.cta-contact-btn` border | alpha 0.3 | **2.06:1** | **alpha `0.5`** → 4.17:1 *(0.4 = 2.93:1, still fails)* | P1 |
| C2 | `src/styles/index.css:1004` `::placeholder` | alpha 0.35 | **2.95:1** | alpha `0.62` | P1 |
| C3 | `src/styles/index.css:1360` `.footer-copyright` | alpha 0.3, 0.75rem | **2.45:1** | alpha `0.62` | P1 |
| C6 | `src/styles/medialog.css:8` `--ml-dim` | alpha 0.46 | **3.23:1** | alpha `0.62` | P1 |
| C1 | `src/styles/index.css:646` `--credits-muted` | alpha 0.5 on `--credits-bg` | **3.67:1** | alpha `0.62` | P1 |
| C5 | `src/styles/hero-aperture-dual.css:9` `.about-stub__label` | alpha 0.4 | **3.53:1** | alpha `0.55` | P1 |
| C4 | `src/styles/index.css:1333` `.footer-col-label` | alpha 0.45 | **4.19:1** | alpha `0.55` | P1 |

C1 drives `.credit-row__icon` (`:731`), `.credit-row__platform`/`.credit-row__role` (`:802`, 12.8px),
`.credit-row__detail-desc` (`:944`). The dark state (`:1691`, alpha 0.6 = 6.74:1) passes — only the
default light state fails, i.e. the state every visitor sees first.

C7/C8/C9 are non-text (WCAG 1.4.11, 3:1 floor). C9 is the **only** separator between `.contact-item`
rows and `.experience-item` blocks, so the resume's structure is invisible to low-vision users.

**Correction history — three fixes were mathematically wrong and have been recomputed:**
C9 (`0.34` → 1.73:1, now `0.48` → 3.12:1), C7 (`0.35`/`0.36` → 2.45/2.54:1, now `0.5`), and
C8 (`0.4` → 2.93:1, now `0.5`). Border ratios are computed against **both** the section background
and the composited input fill (offwhite/0.08 over nearblack), taking the worse of the two.
All values still require browser verification — the OKLCH→sRGB math is sensitive near threshold.

---

## Phase 4 — Centered text (project rule: `text-align: left`)

> **Corrected: both downgraded P1 → P2.** These violate the project's visual rule but are not
> accessibility failures or functional defects.

| # | Anchor | Sev | Notes |
|---|---|---|---|
| T1 | `src/styles/index.css:954` | P2 | `.cta-section` cascades to `.cta-heading`, `.cta-subtext`, newsletter form, `.cta-contact-btn`. **Corrected — do not delete the `margin: 0 auto` rules.** `.cta-section` has no horizontal container padding, so removing `.cta-content { margin: 0 auto }` (`:959`) slams the 480px block flush against the viewport edge; and `.cta-divider`'s `margin: 2rem auto` (`:1048`) also carries its *vertical* spacing. **Fix:** delete `text-align: center` at `:954`, convert `.cta-content` to grid/container alignment, and change the divider to `margin: 2rem 0`. |
| T2 | `src/styles/case-study.css:79` | P2 | `.case-study__intro-text`, live on `projects/upnext-news/index.html:55`. Delete `text-align: center`; keep `max-width: 900px`; verify the `margin: 0 auto` at `:78` isn't load-bearing before removing. |
| T3 | `src/styles/index.css:1115` | P2 | `.stat` — dead code, removed with the D1 block. |
| T4 | ~~`project.css:575`~~ | — | **REMOVED.** `justify-content: center` centers a footer *link group*, not text within it — not a `text-align` violation. Optional design change only. (Anchor was also wrong: line 574.) |

No inline `style="…text-align…"` in any deployed HTML.

---

## Phase 5 — Motion

### M1. Gallery pin distance computed once, never invalidated
**P1 · defect** · `src/sections/gallery.js:218-231`

`trackWidth`/`viewportWidth`/`scrollDistance` are read once inside `gsap.context()`. Both
`end: () => '+=' + scrollDistance` and `x: () => -scrollDistance` are functions, so
`invalidateOnRefresh: true` re-runs them — but they close over a value that never recomputes. Repro:
resize desktop **without** crossing 1024px; `handleResize` (`:174`) calls `ScrollTrigger.refresh()`,
both closures re-run, both return the stale number. Pin length and x-travel both wrong.

**Fix:** compute inside the closures —
`const dist = () => track.scrollWidth - window.innerWidth + GALLERY_SCROLL_BUFFER`.

### M2. Desktop gallery never resumes video after the lightbox closes
**P1 · defect** · `src/sections/gallery.js:192-205` vs `:217-263`; dispatched at `src/components/video-lightbox.js:36`

The `gallery:lightbox-close` listener exists **only** in the compact/RM path. The desktop horizontal
path never subscribes, so after closing the lightbox every visible card sits on a paused
`currentTime: 0` frame with `.is-playing` stale. Partially masked by `setupVideoHover` (`:255`)
restarting on hover — but scrolling away without hovering leaves dead cards.

**Fix:** move the `onLightboxClose` wiring above the compact/desktop branch; remove it in both
`destroy`s.

### M6. JS smooth-scroll ignores `prefers-reduced-motion`
**P1 · defect** · `src/sections/nav.js:104-111`, `src/sections/project-video.js:113,:120`

A JS `behavior: 'smooth'` **overrides** CSS `scroll-behavior`, so `reduced-motion.css:8`'s
`scroll-behavior: auto !important` is not a safety net. `nav.js` has no RM check anywhere and runs a
0.9s `power2.out` scroll tween. The correct pattern already exists at
`src/sections/portfolio-rows.js:1029,:1042`.

**Fix:** mirror that ternary in `project-video.js`; in `nav.js` jump via `smoother.scrollTop(...)`
when `prefersReducedMotion()`.

### M7. Preloader has no reduced-motion path
**P1 · defect + [DESIGN.md]** · `src/components/preloader.js` (exit `:219-283`, 24fps countdown `:170`)

DESIGN.md: "Every animation module checks `prefers-reduced-motion`." The preloader checks nothing.
It is the first thing every first-time visitor sees.

> **Corrected:** skipping only `animateExit` still leaves RM users the animated 24fps countdown and
> the growing 16:9 rectangle during asset load.

**Fix:** keep the asset-readiness gate, render a **static** loading state (no countdown animation, no
rectangle growth), then remove it without animation.

### M5. Scrub-driven timeline uses eased tweens
**P2 · defect** *(downgraded from P1)* · `src/sections/featured-work.js:98,111,124,140,142,149,155,157,161` vs `scrub: 1.5` at `:172`

Nine tweens carry `power1.inOut` / `power2.out` / `power1.in` while scrub-linked. DESIGN.md: "Scrub-driven
animations always use `ease: 'none'`." Reachable only from `main-wyatt.js` (`case-study-wyatt.html`),
which DESIGN.md lists under *Deferred pages* — so not a doc conflict, and **downgraded**: a deferred
legacy page with no demonstrated user-visible failure.

> **Corrected:** `defaults: { ease: 'none' }` on the timeline **will not work** — timeline defaults do
> not override explicit per-tween `ease` values.

**Fix:** remove or replace the nine explicit `ease` values individually.

### M3. Marquee allocates a new tween every scroll frame
**P2 · defect (perf)** *(downgraded from P1 — unmeasured)* · `src/sections/hero-aperture-marquee.js:61-70`

`onUpdate` constructs a `gsap.to(marqueeTween, { timeScale, overwrite: true })` per scroll frame,
allocating and killing a tween ~60×/sec for the height of the hero scene.

**Fix:** hoist one `gsap.quickTo(marqueeTween, 'timeScale', {...})`. **Route hover and scroll changes
through the same setter** or they will fight as competing overwrite tweens. **Profile first** — reclassify
to P1 only with frame-time evidence.

### M4. Custom cursor forces two layout reads per frame for 900ms after any scroll
**P2 · defect (perf)** *(downgraded from P1 — unmeasured)* · `src/components/custom-cursor.js:288-295` (with `:113`, `:277-278`)

`onTick` runs `document.elementFromPoint()` (hit-test + forced layout flush) every frame for 900ms
after *any* scroll; when framing it also calls `getBoundingClientRect()`. Reads interleaved with
ScrollSmoother's transform writes. Behavior is intended per DESIGN.md; the per-frame budget is not.

**Fix:** throttle the re-resolve to every 3rd–4th tick, or fire only on `scrollChanged` with the tail
cut to ~200ms. **Profile first.**

### M8. Preloader handoff wastes ~1.25s of dead time before the hero
**P2 · defect (perceptual)** · `src/main.js:66,:90` → `src/sections/hero-aperture-dual.js:419-421`

The hero name is not legible until ~4.7s after assets settle (2.2s exit + `delay: 0.3` +
`duration: 2.2`), and the last ~1.25s of the preloader is a fade over an empty black frame.

> **Corrected:** `preloader.js` does **not** dispatch `loadingComplete` — `src/main.js` dispatches it
> from the Promise's `.finally()` after removal. "Move the dispatch at `preloader.js:274`" is not an
> implementable change.

**Fix:** add an explicit fade-start callback to the preloader that `main.js` can hook, while retaining
Promise resolution/removal at exit completion. No race with already-initialized sections was found.

### M11. Case-study parallax uses raw `scrub: true` while `SCRUB` constants exist
**P2 · defect** · `src/sections/project-case-study.js:140,:224,:360`
Unsmoothed, follows the wheel 1:1, reads jittery against the hero's `SCRUB.smooth` (`:29`) on the same page.
**Fix:** use `SCRUB.smooth`.

### M12. Color-trail clone offsets frozen at creation
**P2 · defect** · `src/animations/color-trail.js:49`
`clone.style.top = word.offsetTop + 'px'` is correct at creation, but clones are retained for the life
of the page for the velocity ticker (`hero-aperture-dual.js:436,:498`). Any resize or late font swap
re-wraps the hero name and trails stay at old line offsets.
**Fix:** recompute on resize / `ScrollTrigger.refresh`, or position via `y` transform relative to the word.

### M14. Animations and listeners registered outside `gsap.context()`
**P2 · cleanup hygiene** *(reframed)* · `src/sections/gallery.js:115,:125`; `src/sections/nav.js:97-113`; `src/sections/project-case-study.js:304-323`; `src/sections/credits.js:556`

`ctx.revert()` reverts GSAP state only — it does not remove DOM listeners.

> **Corrected both directions:** the credits scope is **understated** — the empty `gsap.context()`
> fails to own several later animations, not just the tween at `:556`. But calling these MPA-unload
> listeners a "leak" **overstates** impact: the document is normally discarded.

**Fix:** inventory *all* out-of-context animations in `credits.js` (not just `:556`), then push
`removeEventListener` calls into the existing cleanup arrays. Treat as hygiene, not a leak.

---

## Phase 6 — DESIGN.md reconciliation

| # | Anchor | Conflict | Resolution |
|---|---|---|---|
| D-D9 | DESIGN.md Opacity Ramp | Ramps encode text alphas (0.3, 0.35, 0.4) that **fail AA** — the source of all nine Phase 3 failures | Raise the documented text floor to 0.55 (dark bg) / 0.62 (light bg). **Do this before Phase 3.** |
| D-M1 | `src/animations/scroll-defaults.js:7` | `gsap.defaults({ ease: 'power2.out', duration: 0.5 })` applies site-wide to every un-eased tween (e.g. `custom-cursor.js:77,:84`) but is undocumented — so the Easing Palette isn't authoritative | Document it, or drop it and make each tween declare its ease |
| D-M2 | `src/animations/scroll-defaults.js:6` | Doc claims `Flip` + `SplitText` registered here. `Flip` is registered **nowhere**; `SplitText` is ad-hoc in `text-mask-rise.js:5` and `hero-aperture-dual.js:16`. CLAUDE.md also requires a centralized `ScrollTrigger.defaults()` — **no such call exists** | Remove `Flip` from the doc; move `SplitText` registration into `scroll-defaults.js`. **Corrected:** decide *what the defaults should be* first — adding an empty `ScrollTrigger.defaults()` call solves nothing |
| D-M4 | `index.css:462,499,623,720,1000,1077,1295,1347` | Eight transitions use bare `ease` instead of the easing tokens. `:462` is the gallery card video cross-fade — the most visible hover on the homepage | Replace with `var(--ease-out-expo)` |
| D-M5 | `src/sections/credits.js:556-563`, `:660-672` | Code has `filter: blur(4px)` on the child stagger and a full row-entrance animation; doc lists `opacity 0, y 16` with no blur and no row entrance | **Update the doc** — the blur is good work, the doc is behind |
| D-M6 | `src/sections/credits.js:309-438` | Doc says the CA hover flash is a CSS keyframe; code reads ~20 custom properties via `getComputedStyle` and drives a chained GSAP sequence with a `bloom` branch (`:398`) the doc never mentions | **Update the doc**; cache `getComputedStyle` (runs per hover) if the row list grows |
| D-D1 | `src/styles/project.css:321` | `.project-credits__line` uses `--project-text` at full opacity (17.8:1) for a 1px rule; the ramp tops out at 0.4 non-text, 0.15 footer border | `oklch(0.959 0.003 165 / 0.2)`, or add a divider row |
| D-D2 | `project.css:105,191,246,153,314,377`; `index.css:820,1333`; `hero-aperture-dual.css:104,193,320` | Undocumented opacity values (0.8, 0.9, 0.78, 0.44, 0.72, 0.5, 0.45) against ramps presented as exhaustive | Snap to nearest step **or** extend both ramp tables — pick one |
| D-D3 | `hero-aperture-dual.css:320`, `:338` | Doc says marquee alpha 0.35; code uses 0.5. **Code is correct** — 0.35 = 2.95:1 (fail), 0.5 = 4.95:1 (pass). Separately `:338` sets `font-size: 0.65rem` ≤480px, below the `--text-marquee` clamp floor and against Typography Rule 4 | Update doc 0.35 → 0.5; delete the `:338` override, lower the clamp floor |
| D-D4 | `hero-aperture-dual.css:317` | `var(--ff-body, 'Inter', sans-serif)` — doc says "no third font." Fallback unreachable (`--ff-body` always defined) | `var(--ff-body)` |
| D-D5 | `src/styles/index.css:67-68` | `.bg-columns` uses `rgba(247, 244, 240, 0.15)`; doc: "All colors use OKLCH" | `oklch(0.968 0.006 75 / 0.15)` |
| D-D6 | `video-lightbox.css:76`, `portfolio-lightbox.css:134`, `cursor.css:18` | `z-index: 100000` to beat `.custom-cursor-dot` at 10000; the doc's Elevation table stops at 10000 | Define a named scale in `tokens.css`; add the lightbox row to the doc. **Corrected:** the claimed `#tweakpane-mount`/cursor collision is **false** — portfolio pages load Tweakpane but never initialize the custom cursor. Drop that as justification |
| D-D7 | DESIGN.md Homepage Type Scale | Documents `.card-role` and `.card-year`; neither appears in `index.html`, `build/inject-gallery.js`, or any module | Remove both rows, **or** add the markup if intended |
| D-D8 | DESIGN.md Project Footer | Doc lists `.project-footer__back`; code uses `.project-footer__back-btn`. **Corrected — also incomplete:** doc names `.project-footer__socials`, code uses `.project-footer__links` | Correct both in the doc |
| D-M3 | ~~`reduced-motion.css:5-6`~~ | **REMOVED, false positive.** The live About marquee is GSAP-driven and its module exits under RM; the project ticker explicitly uses `animation: none`; the legacy `.marquee-track` also gets `animation: none`. No deployed marquee snaps to a final keyframe | No action |

**Also correct CLAUDE.md:** its claim that `prefers-reduced-motion` is respected in *all* GSAP
sections is inaccurate — missing in `preloader.js` (M7), `nav.js` and `project-video.js` (M6).

---

## Phase 7 — Cleanup

### D1. Dead CSS in the homepage bundle
**P2 · defect**

> **Corrected on two counts.** `#tweakpane-mount` (`portfolio.css:477-482`) is **LIVE** —
> `portfolio-rows.js:922` dynamically imports Tweakpane under `?debug=1` and all portfolio pages
> contain the mount. **Do not delete it.** And `index.css:690` is only dead *if* A7 is resolved with
> `aria-label` rather than a restored heading — sequence accordingly.

- `index.css:1102-1130` — `.clients-section`, `.about-stats`, `.stat`, `.stat.revealed`.
  **Corrected: range is incomplete** — also covers the remainder of `.stat-number` and `.stat-label`.
- `index.css:1165-1187` — `.marquee-track`, `.marquee-item`, `@keyframes marquee`: live markup uses
  `about-intro__marquee-*` (styled in `hero-aperture-dual.css`), so these never match.
- `index.css:1189-1229` — `.clients-heading`, `.clients-summary`, `.cta-link`. `.clients-summary:1204`
  is the only consumer of `--color-cream`, which DESIGN.md correctly calls "Reserved."
- **Added:** the dead `.network-marquee` block (omitted from the original ranges).

**Verify each selector against the built output before deleting** — the original ranges were wrong twice.

### D2. `sandbox.html` is a production build input
**P2 · informational** *(downgraded from P1)* · `vite.config.js:89` *(corrected from :93)*, `sandbox.html:7-27`

Ships a GSAP text playground at `/sandbox.html` with its own hex palette (`--bg: #0b0d12`,
`--accent: #f06b4a`) and **Fraunces + IBM Plex Mono from Google Fonts**, neither used elsewhere. No
`<meta name="robots">`, unlike the portfolio pages.

> **Corrected:** removing the input **won't break the build** (nothing references the output), but it
> **conflicts with `README.md:12` and `AGENTS.md:60`, which both explicitly document sandbox as a
> deployed build input.** This is a deliberate decision, not an oversight to silently reverse.

**✅ DECIDED (2026-07-30): remove from the build.** Drop the `sandbox` entry from
`rollupOptions.input` (matching `cursor-lab.html` / `styleguide.html`) and update `README.md:12`
and `AGENTS.md:60` to reflect that it is dev-only. This also removes Fraunces, IBM Plex Mono, and
the Google Fonts origins from the S8 CSP allowlist — **do it before S8.**

### D3. `resume.html` loads three extra font families, one from an unofficial CDN
**P2 · defect** *(downgraded from P1)* · `resume.html:9-13`

Schibsted Grotesk + Reddit Sans (Google Fonts) and **Geist from `fonts.cdnfonts.com`** — a third-party
mirror, no preconnect, no SRI, render-blocking in `<head>`. With ivypresto-display + aktiv-grotesk the
site ships 5 families. DESIGN.md §102 excludes the resume from governance, so this is design
consistency plus supply-chain hygiene, not a doc conflict.

**Fix:** restyle `resume.css` on `--ff-display` / `--ff-body`; drop all three `<link>`s. **Do this
before S8** so the CSP allowlist doesn't need to cover them.

### D5. Dead event dispatch
**P2** · `src/sections/featured-work.js:174-180` dispatches a `parallaxProgress` CustomEvent every
scroll frame with zero listeners in the repo. Delete.

### D4. ~~Hardcoded hex duplicating tokens~~ — **REMOVED, false positive**
`#050505` **is** the 8-bit sRGB rendering of `oklch(0.115 0 0)`; the text color differs by roughly one
channel step. The anchors were also wrong (UpNext is line 21, `portfolio/0626` line 12). Adding
"drift" comments to duplicated inline colors doesn't prevent drift anyway. No action.

---

## Removed in verification — do not re-raise
| Item | Why |
|---|---|
| S5 — `escHtml` in attribute contexts | Both pages define local `escHtml` escaping `" '`. Independently confirmed. |
| M9 — credits image needs refresh | `.credit-row__detail-image` has fixed `aspect-ratio: 16/10`; a successful load doesn't change panel height. The error path refreshes because it *removes* the wrapper. |
| M10 — five refreshes per toggle | A normal toggle performs **one**. Open/close and RM/non-RM branches are mutually exclusive; a second refresh occurs only on image failure. |
| M13 — nav fade duplicates pin distance | GSAP resolves relative `end: '+=230%'` against the **scroller size** (the viewport), not the trigger's height. `innerHeight * 2.3` and `+=230%` are equivalent. Verified against `node_modules/gsap/ScrollTrigger.js`. |
| D-M3 — RM marquees snap to end keyframe | No deployed marquee does this; all use `animation: none` or are GSAP-driven with an RM exit. |
| D4 — resume hex/token mismatch | `#050505` ≡ `oklch(0.115 0 0)` at 8-bit. |
| T4 — footer `justify-content: center` | Centers a link group, not text. Not a `text-align` violation. |

## Motion — verified clean
- **`IntersectionObserver` under ScrollSmoother** — the only two uses (`portfolio-rows.js:640`, `:999`)
  are reachable solely via `main-portfolio.js`, which never creates ScrollSmoother. Correct as written.
- **Pin overlap** — exactly two homepage pins, sequential, non-overlapping, both `anticipatePin: 1`.
- **Stagger vs individual `fromTo`** — `text-mask-rise.js:121`/`:146` both use `stagger`, so from-values
  land identically across originals and their four clones. Correct per the CLAUDE.md gotcha.
- **`reduced-motion.css` import chain** — `aiplaylists.css` doesn't import it but self-covers. Not a gap.

## Design — verified clean
Breakpoint discipline enforced (480/768/1024/1025 across all nine governed files). Token layer is clean
OKLCH with two brand families. `contact.html` is the strongest page in the repo — skip link, `<h1>`,
real `<label for>` pairs, `role="status" aria-live="polite"`. Alt text on every `<img>`, no exceptions.

---

## Revised execution order

| Step | Work | Notes |
|---|---|---|
| 1 | Retire `every`; `brew install git-filter-repo`; backup clone | Decided ✅ |
| 2 | **S1**: rewrite history → re-encrypt with strong passwords → force-push `dev` + `gh-pages` | Decided ✅ · re-clone the other machine |
| 3 | S2 (`#p=` hash), S6 (delete tracked dumps), S7 (`isDev` guard) | Self-contained |
| 4 | **A1, A2** — P0 user-facing breakage | Highest user impact |
| 5 | D-D9 (doc ramp) → Phase 3 contrast | Every value browser-verified |
| 6 | Phase 4 centered text | T1 needs a layout replacement, not deletion |
| 7 | A3–A10 | Fix `scripts/scaffold-project.mjs` **before** the four existing pages |
| 8 | M1, M2, M6, M7 (correctness) → profile M3/M4 → M5, M8, M11, M12, M14 | Profile before acting on perf items |
| 9 | D2 (remove sandbox + update README/AGENTS), D3 (resume fonts), D1/D5 cleanup | Decided ✅ · both precede S8 |
| 10 | S3 (define rate policy, provision KV or edge rule), S4 (Turnstile) | Needs a policy call at the time |
| 11 | **S8 last** — origin inventory → CSP report-only → enforce | Depends on D2 + D3 landing first |
| 12 | Phase 6 DESIGN.md + CLAUDE.md reconciliation | One doc commit |

Verify with `playwright-cli` only. Animations are deferred by `fonts.ready` / rAF / `ctx.add()` —
determine the real animation window before capturing, or screenshots are false positives.
`npm run lint` before each commit. One logical change per commit.

**Codex's overall verdict on v1:** *"not safe to execute as written… false positives, ineffective
fixes, missing infrastructure and one unsafe history-rewrite sequence."* All cited issues are
addressed above.
