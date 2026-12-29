# Accessibility baseline — shanyponygrrl.com

This file is the standing reference for this site's accessibility compliance.
**Any change to `index.html` or `en.html` must be checked against this file
before committing.** If a change breaks any item below, fix it in the same
commit — don't ship a regression.

Legal basis: Israeli Equal Rights for Persons with Disabilities (Service
Accessibility Adjustments) Regulations, 5773-2013; Israeli Standard ת"י 5568
(based on WCAG 2.0, Level AA).

## Pre-commit checklist

Run through this before pushing any change that touches markup, CSS, or JS:

1. **Run axe-core.** Open the page locally, inject axe-core, and run it:
   ```js
   const s = document.createElement('script');
   s.src = 'https://cdnjs.cloudflare.com/ajax/libs/axe-core/4.9.1/axe.min.js';
   document.head.appendChild(s);
   await new Promise((res, rej) => { s.onload = res; s.onerror = rej; });
   const results = await axe.run(document, { runOnly: ['wcag2a', 'wcag2aa'] });
   console.log(results.violations);
   ```
   Must return `violations: []` on both `index.html` and `en.html`. If not,
   fix every violation before shipping.

2. **Contrast-check any new color pair.** Any new text/background combo
   (including `rgba()`/opacity on a colored background, not just flat hex
   pairs) needs ≥4.5:1 for normal text, ≥3:1 for large text (≥18.66px bold
   or ≥24px regular) and UI components/icons. Compute it — don't eyeball it;
   axe-core catches most of these but double-check anything with opacity,
   since the *rendered* composite color is what matters, not the nominal one.

3. **New images need real alt text.** Not the filename, not "image" —
   describe what it is. Decorative images (none currently on this site) get
   `alt=""`.

4. **New interactive elements need an accessible name.** Any new button,
   link, or custom control needs visible text or an `aria-label`. Icon-only
   buttons (like the floating WhatsApp/accessibility buttons) always need
   `aria-label`.

5. **Keyboard check.** Tab through any new interactive element at desktop
   width (nav links hide under 900px by design — check at ≥900px). Confirm:
   it's reachable, has a visible focus ring (global `:focus-visible` handles
   this automatically unless you've set `outline: none` somewhere — don't),
   and functions without a mouse.

6. **New headings stay in hierarchy.** One `<h1>` per page (the hero name).
   Section titles are `<h2>`. Anything nested inside a section (like service
   cards) is `<h3>`. Never skip a level or use a heading tag for visual size
   alone — if you want a heading-sized look without hierarchy, style a
   `<div>` or `<p>`, don't misuse `<h2>`–`<h6>`.

7. **Landmarks stay intact.** `<header>` wraps `<nav>`, `<main>` wraps every
   content section from hero through the accessibility statement, `<footer>`
   is `<footer>`. Don't add new top-level sections outside `<main>`.

## What's implemented

### Visual/structural
- `<header>`/`<main>`/`<footer>`/`<nav>` landmark regions
- Skip-to-content link (`.skip-link`, jumps to `#home`)
- Global `:focus-visible` outline (3px coral) — don't override with `outline: none` anywhere without replacing it
- Clean heading hierarchy (single h1, h2 section titles, h3 sub-items)
- Color tokens: `--coral` (#C72B2D) and `--pink-text` (#C2366A) are specifically the WCAG-safe variants for use as *text* on the cream background — don't use `--pink` (#FFB6C2, decorative-only, too light for text on light backgrounds) for any new text-on-light usage
- All images have descriptive alt text

### Accessibility toolbar (self-built, no third-party account)
Floating button, bottom-left (`.a11y-toggle` / `#a11yToggle`), opens a panel
(`#a11yPanel`) with these tiles, grouped Navigation / Colors / Text:

- Reading guide (horizontal line follows cursor)
- Reading mask (dims everything except a band around cursor)
- Hide images
- Stop animations (also honors `prefers-reduced-motion` natively via this toggle)
- Mute media (mutes/pauses any `<video>`/`<audio>` found)
- Page structure (lists all headings, click to jump+focus)
- Read page aloud (native `window.speechSynthesis`, no API key)
- Big light/dark cursor (mutually exclusive pair)
- High contrast / invert colors / grayscale (invert and grayscale are mutually exclusive)
- Highlight links (underline)
- Increase/decrease text size (mutually exclusive pair)
- Letter spacing, line height, readable font (Arial fallback)

All toggles persist via `localStorage` (`a11y-<mode>` keys), reset button
clears all. Implementation is pure CSS classes on `<html>` + vanilla JS —
see the `<script>` block right before `</body>` in both HTML files.

### Accessibility statement
Section `#accessibility`, linked from the footer on both pages. Contains:
required regulation/standard reference, full toolbar description, honest
disclosure of known gaps (media captions), accessibility coordinator
contact (Shany, email+phone), the verified official escalation path, and a
last-updated date — **update that date whenever this file or the statement
section changes.**

Verified official escalation contact (confirmed directly against gov.il,
don't trust secondhand sources for this):
- Phone: *6763 (from abroad: 972-8-6831675)
- Email: pniotnez@justice.gov.il
- Online form: https://govforms.gov.il/mw/forms/PublicQueries@justice.gov.il

## Known open gaps (honest, not fixed)

1. ~~No captions/transcripts on embedded podcasts/videos~~ — **not actually
   applicable**: the podcast/video content on this site is all external
   links (youtu.be, Spotify, Apple Podcasts), never embedded `<iframe>`s.
   Captioning responsibility sits with those platforms, not this site. If
   an actual embed is ever added later, re-open this as a real gap.
2. **No ongoing monitoring process.** Partially mitigated: `ACCESSIBILITY.md`
   (this file) + a saved memory instruct any future Claude session working
   on this repo to run the checklist before shipping. That only covers
   AI-assisted changes, though — it's not CI-enforced, and a manual edit
   outside that workflow wouldn't be caught. No automated check blocks a
   bad push.
3. **No real screen-reader testing session** (NVDA/VoiceOver) was performed
   — only DOM/ARIA-tree inspection and automated axe-core scanning. These
   catch structural issues (missing labels, bad roles, missing landmarks)
   but not live-announcement gaps. One such gap was already found this way
   and fixed: the contact form's status message had no `aria-live`, so a
   screen reader gave zero feedback on submit success/failure — axe-core
   doesn't flag that (it's not a structural violation), only an actual
   assistive-tech session or manual ARIA review catches it. The toolbar's
   toggle buttons also lacked `aria-pressed` for the same reason — fixed.
   A real NVDA/VoiceOver walkthrough of the whole site would likely surface
   more of this category.
4. **Mobile nav has no hamburger menu** — `.nav-links` is `display: none`
   below 900px with no replacement, so nav links are unreachable (not just
   hidden-but-focusable) on mobile. Content is still reachable by scrolling,
   so this isn't a WCAG failure, but it's a real navigation gap worth fixing
   if resources allow.
5. **Not independently certified.** This is a good-faith engineering effort,
   not a legal guarantee. Full certainty requires a certified accessibility
   auditor (בודק נגישות מוסמך).

## Last audit

- Date: 2026-12-29 (statement), axe-core pass: see git log for the commit
  that fixed the last violations (`c8c1642`)
- Tool: axe-core 4.9.1, rules `wcag2a` + `wcag2aa`
- Result: 0 violations on both `index.html` and `en.html`
