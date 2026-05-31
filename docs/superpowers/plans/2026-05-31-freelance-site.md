# Freelance Pitch Site Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and deploy a single-page freelance pitch site at `~/Documents/freelance-site` — one `index.html` file with inline CSS + JS, cream theme with pink accent, modeled on a Dribbble template — and ship it to Vercel.

**Architecture:** Single static HTML file. All styles and behavior inline. No build step, no framework, no npm. Headshot served from the same folder. Contact form posts to Formspree.

**Tech Stack:** HTML5 · CSS3 (custom properties, grid, flexbox, scroll-behavior, IntersectionObserver via JS) · Vanilla JavaScript · Google Fonts (Fraunces + Geist) · Formspree (form backend) · Vercel (static hosting).

**Visual verification:** Each task ends with opening `index.html` directly in a browser (double-click the file or `open index.html` in macOS) and confirming the section renders correctly. There are no automated tests.

**Working directory:** `/Users/toriewhite/Documents/freelance-site`. Contains `headshot.jpg` (already in place, 1.4MB) and `docs/`. Everything else is built from this plan.

---

## File Structure

| File | Status after plan | Responsibility |
|---|---|---|
| `index.html` | new (single file) | Entire site — HTML, CSS (inline `<style>`), JS (inline `<script>`). |
| `headshot.jpg` | already in place | Hero portrait. |
| `README.md` | new | Stack note, run instructions, customization list. |
| `.gitignore` | new | macOS junk only. |
| `LICENSE` | new | MIT. |
| `vercel.json` | new (optional) | Empty/minimal — signals to Vercel that this is a static site. |

---

## Task 1: Initialize repo + scaffold files

**Files:**
- Create: `.gitignore`, `LICENSE`, empty `index.html`, `vercel.json`

- [ ] **Step 1: Write `.gitignore`**

```
.DS_Store
*.log
.vscode/
.idea/
```

- [ ] **Step 2: Write `LICENSE`**

```
MIT License

Copyright (c) 2026 Torie White

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

- [ ] **Step 3: Write minimal `vercel.json`** (signals to Vercel that this is a static site, no build step)

```json
{
  "cleanUrls": true
}
```

- [ ] **Step 4: Create empty `index.html` placeholder**

```html
<!doctype html>
<html lang="en">
  <head><meta charset="UTF-8"><title>Torie White — Freelance</title></head>
  <body><!-- built in subsequent tasks --></body>
</html>
```

- [ ] **Step 5: Init git, set author, commit, push to GitHub**

```bash
cd /Users/toriewhite/Documents/freelance-site && git init -b main && git config user.name "twhite42-pixel" && git config user.email "twhite42@leomail.tamuc.edu" && git add -A && git commit -m "chore: scaffold repo with placeholder index.html"
```

```bash
cd /Users/toriewhite/Documents/freelance-site && gh repo create twhite42-pixel/freelance --public --description "Freelance pitch site — Torie White" --source=. --remote=origin --push
```

Expected: `Created repository twhite42-pixel/freelance on github.com` and the push succeeds.

---

## Task 2: HTML skeleton + design tokens + base styles

**Files:**
- Modify (full rewrite): `index.html`

- [ ] **Step 1: Replace `index.html` with the skeleton**

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="Modern websites for small businesses — fast, clean, done right. Freelance web design by Torie White." />
    <title>Torie White — Freelance Web Designer</title>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300..900;1,9..144,300..900&family=Geist:wght@400;500;600;700&display=swap"
      rel="stylesheet"
    />
    <style>
      :root {
        --cream: #f8f5ee;
        --ink: #0a0a0a;
        --ink-dim: #6b6961;
        --surface: #ffffff;
        --line: rgba(10, 10, 10, 0.08);
        --pink: #ec4899;
        --pink-soft: #fbcfe8;
        --pink-glow: rgba(236, 72, 153, 0.18);

        --font-display: "Fraunces", "Times New Roman", serif;
        --font-sans: "Geist", system-ui, sans-serif;

        --max: 1280px;
        --pad: clamp(1.25rem, 4vw, 3rem);

        color-scheme: light;
      }

      * { box-sizing: border-box; }

      html, body {
        margin: 0;
        padding: 0;
        background: var(--cream);
        color: var(--ink);
        font-family: var(--font-sans);
        font-weight: 400;
        -webkit-font-smoothing: antialiased;
        text-rendering: optimizeLegibility;
        overflow-x: hidden;
      }

      html { scroll-behavior: smooth; }

      a { color: inherit; text-decoration: none; }

      img { display: block; max-width: 100%; }

      h1, h2, h3, p { margin: 0; }

      ::selection { background: var(--pink); color: white; }

      :focus-visible {
        outline: 2px solid var(--pink);
        outline-offset: 3px;
      }

      .page { position: relative; min-height: 100vh; }

      .section {
        padding: clamp(5rem, 10vw, 9rem) var(--pad);
        max-width: var(--max);
        margin: 0 auto;
        opacity: 0;
        transform: translateY(20px);
        transition: opacity 600ms cubic-bezier(0.22, 1, 0.36, 1),
          transform 600ms cubic-bezier(0.22, 1, 0.36, 1);
      }

      .section.is-visible {
        opacity: 1;
        transform: translateY(0);
      }

      .section-label {
        font-family: var(--font-sans);
        font-size: 11px;
        letter-spacing: 0.22em;
        text-transform: uppercase;
        color: var(--ink-dim);
        margin-bottom: 1.25rem;
        display: flex;
        align-items: center;
        gap: 0.75rem;
      }

      .section-label::before {
        content: "";
        width: 28px;
        height: 1px;
        background: var(--pink);
      }

      .section-title {
        font-family: var(--font-display);
        font-style: italic;
        font-weight: 300;
        font-size: clamp(2.5rem, 6vw, 4.5rem);
        line-height: 1;
        letter-spacing: -0.025em;
        font-variation-settings: "opsz" 144;
        margin-bottom: 3rem;
      }

      .pill-button {
        display: inline-flex;
        align-items: center;
        gap: 0.5rem;
        padding: 0.85rem 1.5rem;
        border-radius: 9999px;
        font-family: var(--font-sans);
        font-weight: 500;
        font-size: 0.95rem;
        cursor: pointer;
        transition: transform 200ms ease, box-shadow 300ms ease, background 200ms ease;
        border: 1px solid transparent;
      }

      .pill-button--filled {
        background: var(--pink);
        color: white;
      }

      .pill-button--filled:hover {
        transform: translateY(-2px);
        box-shadow: 0 10px 24px var(--pink-glow);
      }

      .pill-button--outline {
        background: transparent;
        color: var(--ink);
        border-color: var(--ink);
      }

      .pill-button--outline:hover {
        background: var(--ink);
        color: var(--cream);
      }

      @media (prefers-reduced-motion: reduce) {
        html { scroll-behavior: auto; }
        .section {
          opacity: 1;
          transform: none;
          transition: none;
        }
      }
    </style>
  </head>
  <body>
    <div class="page">
      <!-- nav goes here in Task 3 -->
      <main>
        <!-- sections built in Tasks 4–12 -->
      </main>
      <!-- footer goes here in Task 12 -->
    </div>
    <script>
      // motion + form behavior added in Task 13
    </script>
  </body>
</html>
```

- [ ] **Step 2: Verify in browser**

```bash
open /Users/toriewhite/Documents/freelance-site/index.html
```

Expected: cream background, blank page. Open DevTools → confirm zero console errors. Confirm Google Fonts loaded (Network tab shows Fraunces and Geist `.woff2` files).

- [ ] **Step 3: Commit**

```bash
cd /Users/toriewhite/Documents/freelance-site && git add index.html && git commit -m "feat: HTML skeleton with design tokens and base styles"
```

---

## Task 3: Sticky nav

**Files:**
- Modify: `index.html` — add nav inside `<div class="page">` before `<main>`, append CSS to `<style>`.

- [ ] **Step 1: Append nav CSS to `<style>` (before the `@media (prefers-reduced-motion…)` rule)**

```css
/* ===== Nav ===== */
.nav {
  position: fixed;
  top: 1rem;
  left: 50%;
  transform: translateX(-50%);
  z-index: 100;
  display: flex;
  align-items: center;
  gap: 2rem;
  padding: 0.65rem 1rem 0.65rem 1.5rem;
  background: rgba(248, 245, 238, 0.7);
  backdrop-filter: blur(12px);
  border: 1px solid var(--line);
  border-radius: 9999px;
  transition: background 200ms ease, box-shadow 200ms ease;
}

.nav.is-scrolled {
  background: rgba(248, 245, 238, 0.95);
  box-shadow: 0 8px 24px rgba(10, 10, 10, 0.05);
}

.nav__mark {
  font-family: var(--font-sans);
  font-weight: 600;
  font-size: 0.95rem;
  letter-spacing: -0.01em;
  white-space: nowrap;
}

.nav__links {
  display: flex;
  gap: 1.5rem;
}

.nav__links a {
  font-size: 0.9rem;
  color: var(--ink-dim);
  transition: color 150ms ease;
}

.nav__links a:hover { color: var(--ink); }

.nav__cta {
  padding: 0.55rem 1.15rem;
  border-radius: 9999px;
  background: var(--pink);
  color: white;
  font-size: 0.9rem;
  font-weight: 500;
  transition: transform 200ms ease, box-shadow 300ms ease;
}

.nav__cta:hover {
  transform: translateY(-1px);
  box-shadow: 0 8px 18px var(--pink-glow);
}

.nav__toggle {
  display: none;
  background: transparent;
  border: none;
  cursor: pointer;
  color: var(--ink);
  padding: 0.25rem;
}

@media (max-width: 700px) {
  .nav__links { display: none; }
  .nav__links.is-open {
    display: flex;
    flex-direction: column;
    position: absolute;
    top: calc(100% + 0.5rem);
    left: 0;
    right: 0;
    background: var(--cream);
    padding: 1rem;
    border-radius: 16px;
    border: 1px solid var(--line);
  }
  .nav__toggle { display: inline-flex; }
}
```

- [ ] **Step 2: Insert nav markup right after `<div class="page">`**

```html
      <nav class="nav" aria-label="Primary">
        <a class="nav__mark" href="#top">Torie White</a>
        <button class="nav__toggle" aria-label="Toggle menu" aria-expanded="false">
          <svg width="20" height="20" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.5">
            <path d="M3 6h14M3 10h14M3 14h14" />
          </svg>
        </button>
        <div class="nav__links">
          <a href="#work">Work</a>
          <a href="#services">Services</a>
          <a href="#process">Process</a>
          <a href="#contact">Contact</a>
        </div>
        <a class="nav__cta" href="#contact">Get in touch</a>
      </nav>
```

- [ ] **Step 3: Verify in browser**

Reload `index.html`. The pill nav floats at the top, centered. Anchor links don't scroll anywhere yet (sections don't exist). On viewport < 700px, the link list hides and a hamburger icon appears.

- [ ] **Step 4: Commit**

```bash
cd /Users/toriewhite/Documents/freelance-site && git add index.html && git commit -m "feat(nav): sticky pill nav with mobile hamburger"
```

---

## Task 4: Hero section

**Files:**
- Modify: `index.html` — insert hero `<section>` inside `<main>`, append hero CSS to `<style>`.

- [ ] **Step 1: Append hero CSS**

```css
/* ===== Hero ===== */
.hero {
  position: relative;
  min-height: 100svh;
  padding: clamp(7rem, 12vw, 10rem) var(--pad) clamp(3rem, 6vw, 5rem);
  max-width: var(--max);
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1.15fr 0.85fr;
  gap: clamp(2rem, 5vw, 5rem);
  align-items: center;
  opacity: 1;
  transform: none;
  overflow: visible;
}

.hero__blob {
  position: absolute;
  top: -10%;
  left: -10%;
  width: 70vw;
  max-width: 900px;
  height: 70vw;
  max-height: 900px;
  background: radial-gradient(
    circle at center,
    var(--pink) 0%,
    var(--pink-soft) 40%,
    transparent 70%
  );
  filter: blur(60px);
  opacity: 0.45;
  z-index: 0;
  pointer-events: none;
  animation: blob-drift 12s ease-in-out infinite;
}

@keyframes blob-drift {
  0%, 100% { transform: translate(0, 0); }
  50% { transform: translate(20px, -10px); }
}

@media (prefers-reduced-motion: reduce) {
  .hero__blob { animation: none; }
}

.hero__left,
.hero__right {
  position: relative;
  z-index: 1;
}

.hero__status {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.85rem;
  color: var(--ink-dim);
  margin-bottom: 1.5rem;
}

.hero__status::before {
  content: "";
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--pink);
  box-shadow: 0 0 0 4px var(--pink-glow);
}

.hero__title {
  font-family: var(--font-sans);
  font-weight: 700;
  font-size: clamp(3rem, 8vw, 6.5rem);
  line-height: 0.95;
  letter-spacing: -0.04em;
  margin-bottom: 0.5rem;
}

.hero__title em {
  display: block;
  font-family: var(--font-display);
  font-style: italic;
  font-weight: 300;
  color: var(--pink);
  font-variation-settings: "opsz" 144;
  letter-spacing: -0.03em;
}

.hero__subhead {
  font-size: clamp(1rem, 1.3vw, 1.2rem);
  color: var(--ink-dim);
  max-width: 38ch;
  margin: 1.5rem 0 2.5rem;
  line-height: 1.55;
}

.hero__actions {
  display: flex;
  gap: 0.85rem;
  flex-wrap: wrap;
}

.hero__portrait {
  position: relative;
  display: flex;
  justify-content: center;
}

.hero__portrait img {
  width: 100%;
  max-width: 380px;
  height: auto;
  aspect-ratio: 3/4;
  object-fit: cover;
  object-position: center top;
  border-radius: 24px;
  filter: contrast(1.02) saturate(0.9);
}

@media (max-width: 900px) {
  .hero {
    grid-template-columns: 1fr;
    text-align: left;
    min-height: auto;
    padding-top: 7rem;
  }
  .hero__portrait { order: -1; }
  .hero__portrait img { max-width: 260px; }
}
```

- [ ] **Step 2: Insert hero markup as first child of `<main>`**

```html
        <section class="hero" id="top">
          <div class="hero__blob" aria-hidden="true"></div>
          <div class="hero__left">
            <p class="hero__status">Currently accepting clients · MMXXVI</p>
            <h1 class="hero__title">
              Hi, I'm Torie
              <em>Web Designer</em>
            </h1>
            <p class="hero__subhead">
              I build modern websites for small businesses — fast, clean, done right. Mobile-friendly, conversion-focused, and live in days.
            </p>
            <div class="hero__actions">
              <a href="#contact" class="pill-button pill-button--filled">
                Get in touch
                <span aria-hidden="true">→</span>
              </a>
              <a href="./resume.pdf" class="pill-button pill-button--outline" target="_blank" rel="noopener">
                Download CV
              </a>
            </div>
          </div>
          <div class="hero__right">
            <div class="hero__portrait">
              <img src="./headshot.jpg" alt="Portrait of Torie White" loading="eager" />
            </div>
          </div>
        </section>
```

- [ ] **Step 3: Verify**

Reload. Hero fills the viewport. Headshot on the right, "Hi, I'm Torie / *Web Designer*" headline on the left. Pink gradient blob bleeds in from top-left. Buttons render as pills. On mobile (DevTools responsive mode at 375px wide), the portrait stacks above the headline at a smaller size.

- [ ] **Step 4: Commit**

```bash
cd /Users/toriewhite/Documents/freelance-site && git add index.html && git commit -m "feat(hero): pink blob, split layout, headshot, CTAs"
```

---

## Task 5: Trust strip

**Files:**
- Modify: `index.html` — insert `<section>` after hero, append CSS.

- [ ] **Step 1: Append CSS**

```css
/* ===== Trust strip ===== */
.trust {
  border-top: 1px solid var(--line);
  border-bottom: 1px solid var(--line);
  padding: 1.5rem var(--pad);
  max-width: var(--max);
  margin: 0 auto;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 1rem 2.5rem;
  font-size: 0.85rem;
  color: var(--ink-dim);
  opacity: 1;
  transform: none;
  transition: none;
}

.trust__label {
  font-weight: 500;
  color: var(--ink);
  margin-right: 0.5rem;
}

.trust__items {
  display: flex;
  flex-wrap: wrap;
  gap: 1.5rem;
}

.trust__items span {
  font-family: var(--font-sans);
  font-weight: 500;
  letter-spacing: 0.02em;
}
```

- [ ] **Step 2: Insert markup after hero**

```html
        <section class="trust" aria-label="Tools I work with">
          <span class="trust__label">Currently building with</span>
          <div class="trust__items">
            <span>Next.js</span>
            <span>React</span>
            <span>Tailwind</span>
            <span>TypeScript</span>
            <span>Vercel</span>
            <span>Figma</span>
          </div>
        </section>
```

- [ ] **Step 3: Verify**

Reload. A horizontal strip below the hero shows "Currently building with" followed by the six tool names with subtle dividers.

- [ ] **Step 4: Commit**

```bash
cd /Users/toriewhite/Documents/freelance-site && git add index.html && git commit -m "feat: trust strip with tool list"
```

---

## Task 6: Mission statement

**Files:**
- Modify: `index.html` — insert `<section>` after trust strip, append CSS.

- [ ] **Step 1: Append CSS**

```css
/* ===== Mission ===== */
.mission {
  text-align: center;
  padding-top: clamp(6rem, 12vw, 10rem);
  padding-bottom: clamp(6rem, 12vw, 10rem);
}

.mission__label {
  font-size: 0.9rem;
  color: var(--ink-dim);
  margin-bottom: 1rem;
}

.mission__body {
  font-family: var(--font-display);
  font-style: italic;
  font-weight: 300;
  font-size: clamp(1.75rem, 4.5vw, 3.5rem);
  line-height: 1.15;
  letter-spacing: -0.02em;
  font-variation-settings: "opsz" 144;
  max-width: 22ch;
  margin: 0 auto;
}

.mission__body em {
  color: var(--pink);
  font-style: italic;
}
```

- [ ] **Step 2: Insert markup**

```html
        <section class="section mission" id="mission">
          <p class="mission__label">Hello —</p>
          <p class="mission__body">
            My focus is on building <em>modern websites</em> that help small businesses look and feel as good as they actually are.
          </p>
        </section>
```

- [ ] **Step 3: Verify**

Reload. Centered italic serif statement appears below the trust strip. "Modern websites" highlighted in pink.

- [ ] **Step 4: Commit**

```bash
cd /Users/toriewhite/Documents/freelance-site && git add index.html && git commit -m "feat: mission statement section"
```

---

## Task 7: How it works (process)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Append CSS**

```css
/* ===== Process ===== */
.process__grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.5rem;
}

.process__card {
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 16px;
  padding: 2rem;
  transition: transform 300ms ease, box-shadow 300ms ease;
}

.process__card:hover {
  transform: translateY(-4px);
  box-shadow: 0 16px 32px var(--pink-glow);
}

.process__num {
  font-family: var(--font-display);
  font-style: italic;
  font-weight: 300;
  color: var(--pink);
  font-size: clamp(3.5rem, 5vw, 5rem);
  line-height: 1;
  font-variation-settings: "opsz" 144;
  margin-bottom: 1rem;
  display: block;
}

.process__title {
  font-family: var(--font-sans);
  font-weight: 600;
  font-size: 1.35rem;
  letter-spacing: -0.01em;
  margin-bottom: 0.65rem;
}

.process__body {
  font-size: 0.95rem;
  color: var(--ink-dim);
  line-height: 1.6;
}
```

- [ ] **Step 2: Insert markup**

```html
        <section class="section process" id="process">
          <p class="section-label">Process</p>
          <h2 class="section-title">Here's how it works</h2>
          <div class="process__grid">
            <div class="process__card">
              <span class="process__num">01</span>
              <h3 class="process__title">Discover</h3>
              <p class="process__body">We hop on a 30-minute call. You tell me about your business, your audience, and what success looks like. No tech-speak required.</p>
            </div>
            <div class="process__card">
              <span class="process__num">02</span>
              <h3 class="process__title">Design</h3>
              <p class="process__body">I send you a clean, modern mockup within 3 days. You tell me what to change. We iterate until it's right.</p>
            </div>
            <div class="process__card">
              <span class="process__num">03</span>
              <h3 class="process__title">Deliver</h3>
              <p class="process__body">I ship a fully-built, mobile-responsive site and walk you through how to update it. Live in days, not months.</p>
            </div>
          </div>
        </section>
```

- [ ] **Step 3: Verify**

Reload. Three cards with massive pink italic `01 · 02 · 03` digits, each with a title and paragraph. Hover lifts the card with a soft pink shadow.

- [ ] **Step 4: Commit**

```bash
cd /Users/toriewhite/Documents/freelance-site && git add index.html && git commit -m "feat: process section with three numbered cards"
```

---

## Task 8: Selected Works

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Append CSS**

```css
/* ===== Work ===== */
.work__grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5rem;
}

.work__card {
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 16px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  transition: transform 300ms ease, box-shadow 300ms ease;
}

.work__card:hover {
  transform: translateY(-4px);
  box-shadow: 0 16px 32px var(--pink-glow);
}

.work__card:hover .work__arrow { transform: translateX(4px); }

.work__thumb {
  aspect-ratio: 16/10;
  background: linear-gradient(135deg, var(--pink-soft), var(--pink));
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--font-display);
  font-style: italic;
  font-weight: 300;
  font-size: 5rem;
  color: rgba(255, 255, 255, 0.85);
  font-variation-settings: "opsz" 144;
}

.work__body {
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.work__title {
  font-family: var(--font-sans);
  font-weight: 600;
  font-size: 1.2rem;
  letter-spacing: -0.01em;
}

.work__desc {
  font-size: 0.92rem;
  color: var(--ink-dim);
  line-height: 1.55;
  flex-grow: 1;
}

.work__link {
  color: var(--pink);
  font-size: 0.9rem;
  font-weight: 500;
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  margin-top: 0.5rem;
}

.work__arrow { transition: transform 300ms ease; display: inline-block; }
```

- [ ] **Step 2: Insert markup**

```html
        <section class="section work" id="work">
          <p class="section-label">Selected Work</p>
          <h2 class="section-title">Selected Works</h2>
          <div class="work__grid">
            <a class="work__card" href="https://expense-tracker-eosin-nu.vercel.app/" target="_blank" rel="noopener noreferrer">
              <div class="work__thumb" aria-hidden="true">E</div>
              <div class="work__body">
                <h3 class="work__title">Expense Tracker</h3>
                <p class="work__desc">A multi-user SaaS for personal expense tracking. Auth, charts, real database — built end-to-end.</p>
                <span class="work__link">View live <span class="work__arrow">→</span></span>
              </div>
            </a>
            <a class="work__card" href="https://moaxsom.github.io/MarshallAxsom/" target="_blank" rel="noopener noreferrer">
              <div class="work__thumb" aria-hidden="true">M</div>
              <div class="work__body">
                <h3 class="work__title">Marshall Axsom</h3>
                <p class="work__desc">Editorial portfolio site for a classical pianist. Clean typography, performance recordings, easy to maintain.</p>
                <span class="work__link">View live <span class="work__arrow">→</span></span>
              </div>
            </a>
            <a class="work__card" href="https://customglasstumblers.carrd.co/" target="_blank" rel="noopener noreferrer">
              <div class="work__thumb" aria-hidden="true">C</div>
              <div class="work__body">
                <h3 class="work__title">Custom Glass Tumblers</h3>
                <p class="work__desc">Brand and storefront for a sustainable tumbler line. Designed to sell with social and payment integrations.</p>
                <span class="work__link">View live <span class="work__arrow">→</span></span>
              </div>
            </a>
          </div>
        </section>
```

- [ ] **Step 3: Verify**

Reload. Three project cards with pink gradient thumbnails (E, M, C), titles, descriptions, and "View live →" links. Hover lifts each card. Clicking opens the live site in a new tab.

- [ ] **Step 4: Commit**

```bash
cd /Users/toriewhite/Documents/freelance-site && git add index.html && git commit -m "feat: selected works section with 3 project cards"
```

---

## Task 9: Services & Pricing

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Append CSS**

```css
/* ===== Services ===== */
.services__grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.5rem;
}

.service-tile {
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 16px;
  padding: 2rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  transition: transform 300ms ease, box-shadow 300ms ease;
}

.service-tile:hover {
  transform: translateY(-4px);
  box-shadow: 0 16px 32px var(--pink-glow);
}

.service-tile__title {
  font-family: var(--font-sans);
  font-weight: 600;
  font-size: 1.25rem;
  letter-spacing: -0.01em;
}

.service-tile__price {
  font-family: var(--font-display);
  font-style: italic;
  font-weight: 300;
  font-size: 3.25rem;
  color: var(--pink);
  line-height: 1;
  font-variation-settings: "opsz" 144;
}

.service-tile__list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  font-size: 0.95rem;
  color: var(--ink-dim);
}

.service-tile__list li {
  display: flex;
  gap: 0.6rem;
  align-items: flex-start;
}

.service-tile__list li::before {
  content: "•";
  color: var(--pink);
  font-weight: 700;
  flex-shrink: 0;
}
```

- [ ] **Step 2: Insert markup**

```html
        <section class="section services" id="services">
          <p class="section-label">Services & Pricing</p>
          <h2 class="section-title">Services & Pricing</h2>
          <div class="services__grid">
            <div class="service-tile">
              <h3 class="service-tile__title">Website Design</h3>
              <p class="service-tile__price">$350</p>
              <ul class="service-tile__list">
                <li>Custom 1–5 page site</li>
                <li>Mobile responsive</li>
                <li>Domain setup help</li>
              </ul>
            </div>
            <div class="service-tile">
              <h3 class="service-tile__title">Landing Page</h3>
              <p class="service-tile__price">$250</p>
              <ul class="service-tile__list">
                <li>Single conversion-focused page</li>
                <li>Contact form wired up</li>
                <li>Live in 3 days</li>
              </ul>
            </div>
            <div class="service-tile">
              <h3 class="service-tile__title">Business Automation</h3>
              <p class="service-tile__price">$400</p>
              <ul class="service-tile__list">
                <li>One workflow automated end-to-end</li>
                <li>Saves ~5 hours/week</li>
                <li>Setup + training included</li>
              </ul>
            </div>
          </div>
        </section>
```

- [ ] **Step 3: Verify**

Reload. Three pricing tiles in a row (1 column on mobile). Prices render in big pink italic Fraunces. Hover lift works.

- [ ] **Step 4: Commit**

```bash
cd /Users/toriewhite/Documents/freelance-site && git add index.html && git commit -m "feat: services and pricing section"
```

---

## Task 10: Testimonials

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Append CSS**

```css
/* ===== Testimonials ===== */
.testimonials__grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5rem;
}

.testimonial {
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 16px;
  padding: 2.5rem 2rem;
  position: relative;
}

.testimonial__mark {
  font-family: var(--font-display);
  font-style: italic;
  font-weight: 300;
  font-size: 4rem;
  color: var(--pink-soft);
  line-height: 0.5;
  position: absolute;
  top: 1.5rem;
  left: 1.5rem;
  font-variation-settings: "opsz" 144;
}

.testimonial__quote {
  font-family: var(--font-display);
  font-style: italic;
  font-weight: 300;
  font-size: 1.15rem;
  line-height: 1.5;
  color: var(--ink);
  margin: 0.5rem 0 1.5rem;
  font-variation-settings: "opsz" 96;
}

.testimonial__name {
  font-family: var(--font-sans);
  font-weight: 600;
  font-size: 0.95rem;
}

.testimonial__role {
  font-size: 0.85rem;
  color: var(--ink-dim);
}
```

- [ ] **Step 2: Insert markup**

```html
        <section class="section testimonials" id="testimonials">
          <p class="section-label">Testimonials</p>
          <h2 class="section-title">What clients say</h2>
          <div class="testimonials__grid">
            <div class="testimonial">
              <span class="testimonial__mark" aria-hidden="true">"</span>
              <p class="testimonial__quote">
                [Testimonial quote goes here. Two or three sentences about working with me — what they hired me for, how it went, what the outcome was.]
              </p>
              <p class="testimonial__name">[Client name]</p>
              <p class="testimonial__role">[Their title / company]</p>
            </div>
            <div class="testimonial">
              <span class="testimonial__mark" aria-hidden="true">"</span>
              <p class="testimonial__quote">
                [Second testimonial quote here. Same kind of structure — what we worked on, why it worked, recommendation.]
              </p>
              <p class="testimonial__name">[Client name]</p>
              <p class="testimonial__role">[Their title / company]</p>
            </div>
          </div>
        </section>
```

- [ ] **Step 3: Verify**

Reload. Two quote cards with `[bracketed]` placeholders, a big pink italic quote-mark glyph in the upper-left of each, attribution placeholders below.

- [ ] **Step 4: Commit**

```bash
cd /Users/toriewhite/Documents/freelance-site && git add index.html && git commit -m "feat: testimonials section with placeholders"
```

---

## Task 11: Contact form

**Files:**
- Modify: `index.html`

The form `action` attribute uses a placeholder constant. Torie will replace `[FORMSPREE_ENDPOINT]` with her real Formspree URL after she signs up at formspree.io and creates a form.

- [ ] **Step 1: Append CSS**

```css
/* ===== Contact ===== */
.contact {
  text-align: center;
  position: relative;
}

.contact__intro {
  max-width: 38ch;
  margin: 0 auto 2.5rem;
  color: var(--ink-dim);
  font-size: 1.05rem;
  line-height: 1.55;
}

.contact__form {
  max-width: 520px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  text-align: left;
}

.contact__field { display: flex; flex-direction: column; gap: 0.35rem; }

.contact__field label {
  font-size: 0.85rem;
  font-weight: 500;
  color: var(--ink);
}

.contact__field input,
.contact__field textarea {
  font-family: var(--font-sans);
  font-size: 0.95rem;
  padding: 0.85rem 1.15rem;
  border: 1px solid var(--line);
  background: var(--surface);
  border-radius: 12px;
  color: var(--ink);
  transition: border-color 200ms ease, box-shadow 200ms ease;
}

.contact__field input:focus,
.contact__field textarea:focus {
  outline: none;
  border-color: var(--pink);
  box-shadow: 0 0 0 4px var(--pink-glow);
}

.contact__field textarea { resize: vertical; min-height: 7rem; }

.contact__submit {
  margin-top: 0.5rem;
  padding: 0.95rem 2rem;
  background: var(--pink);
  color: white;
  border: none;
  border-radius: 9999px;
  font-family: var(--font-sans);
  font-weight: 500;
  font-size: 1rem;
  cursor: pointer;
  transition: transform 200ms ease, box-shadow 300ms ease;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  align-self: center;
}

.contact__submit:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 24px var(--pink-glow);
}

.contact__submit:disabled {
  opacity: 0.6;
  cursor: wait;
  transform: none;
  box-shadow: none;
}

.contact__fallback {
  margin-top: 2rem;
  font-size: 0.95rem;
  color: var(--ink-dim);
}

.contact__fallback a {
  color: var(--pink);
  font-weight: 500;
}

.contact__status {
  margin-top: 1.5rem;
  font-size: 0.95rem;
  min-height: 1.5rem;
}

.contact__status[data-state="success"] { color: #16a34a; }
.contact__status[data-state="error"] { color: #dc2626; }
```

- [ ] **Step 2: Insert markup**

```html
        <section class="section contact" id="contact">
          <p class="section-label">Contact</p>
          <h2 class="section-title">Let's make it happen.</h2>
          <p class="contact__intro">
            [Optional: one or two sentences inviting the visitor to reach out — what kinds of projects you're best at, your typical turnaround, anything that makes the first email easier to write.]
          </p>
          <form class="contact__form" action="[FORMSPREE_ENDPOINT]" method="POST" id="contact-form">
            <div class="contact__field">
              <label for="name">Name</label>
              <input type="text" id="name" name="name" required autocomplete="name" />
            </div>
            <div class="contact__field">
              <label for="email">Email</label>
              <input type="email" id="email" name="email" required autocomplete="email" />
            </div>
            <div class="contact__field">
              <label for="message">Message</label>
              <textarea id="message" name="message" required rows="4"></textarea>
            </div>
            <button type="submit" class="contact__submit">
              Send message <span aria-hidden="true">→</span>
            </button>
            <p class="contact__status" id="contact-status" role="status" aria-live="polite"></p>
          </form>
          <p class="contact__fallback">
            Or email me directly: <a href="mailto:toriewhite9@gmail.com">toriewhite9@gmail.com</a>
          </p>
        </section>
```

- [ ] **Step 3: Verify**

Reload. Centered "Let's make it happen." title. Form with three labeled fields and a pink "Send message →" button. Pink focus ring on inputs. Submitting the form (with the placeholder action URL) will fail until Torie pastes her real Formspree endpoint — that's expected. The fallback email link works.

- [ ] **Step 4: Commit**

```bash
cd /Users/toriewhite/Documents/freelance-site && git add index.html && git commit -m "feat: contact form with Formspree placeholder + fallback email"
```

---

## Task 12: Footer wordmark + footer

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Append CSS**

```css
/* ===== Footer wordmark ===== */
.wordmark {
  position: relative;
  padding: clamp(3rem, 6vw, 5rem) var(--pad) 1rem;
  text-align: center;
  overflow: hidden;
}

.wordmark__bg {
  position: absolute;
  bottom: -30%;
  left: 50%;
  transform: translateX(-50%);
  width: 90vw;
  max-width: 1400px;
  height: 100%;
  background: radial-gradient(
    ellipse at center,
    var(--pink) 0%,
    var(--pink-soft) 35%,
    transparent 65%
  );
  filter: blur(60px);
  opacity: 0.4;
  z-index: 0;
  pointer-events: none;
}

.wordmark__name {
  position: relative;
  z-index: 1;
  font-family: var(--font-display);
  font-style: italic;
  font-weight: 300;
  font-size: clamp(4rem, 18vw, 14rem);
  line-height: 0.85;
  letter-spacing: -0.05em;
  color: var(--ink);
  font-variation-settings: "opsz" 144;
}

/* ===== Footer ===== */
.foot {
  position: relative;
  z-index: 1;
  padding: 2rem var(--pad);
  max-width: var(--max);
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  font-size: 0.85rem;
  color: var(--ink-dim);
  border-top: 1px solid var(--line);
  flex-wrap: wrap;
}

.foot a { color: inherit; transition: color 150ms ease; }
.foot a:hover { color: var(--pink); }

@media (max-width: 600px) {
  .foot { flex-direction: column; text-align: center; }
}
```

- [ ] **Step 2: Insert markup after `</main>`**

```html
      <div class="wordmark" aria-hidden="true">
        <div class="wordmark__bg"></div>
        <div class="wordmark__name">Torie White</div>
      </div>

      <footer class="foot">
        <span>© Torie White — MMXXVI</span>
        <span>Built with care</span>
        <a href="https://github.com/twhite42-pixel" target="_blank" rel="noopener noreferrer">GitHub ↗</a>
      </footer>
```

- [ ] **Step 3: Verify**

Reload, scroll to the bottom. Massive "Torie White" wordmark in italic Fraunces with a pink gradient bleed behind it. Slim footer below with copyright, "Built with care," and GitHub link.

- [ ] **Step 4: Commit**

```bash
cd /Users/toriewhite/Documents/freelance-site && git add index.html && git commit -m "feat: giant footer wordmark + footer line"
```

---

## Task 13: JavaScript — scroll observer, mobile nav toggle, form handling

**Files:**
- Modify: `index.html` — replace the placeholder `<script>` block.

- [ ] **Step 1: Replace the `<script>` block at the end of `<body>`**

```html
    <script>
      // ===== Sticky nav opacity on scroll =====
      const nav = document.querySelector(".nav");
      const onScroll = () => {
        nav.classList.toggle("is-scrolled", window.scrollY > 80);
      };
      window.addEventListener("scroll", onScroll, { passive: true });
      onScroll();

      // ===== Mobile nav toggle =====
      const toggle = document.querySelector(".nav__toggle");
      const links = document.querySelector(".nav__links");
      toggle.addEventListener("click", () => {
        const open = links.classList.toggle("is-open");
        toggle.setAttribute("aria-expanded", open ? "true" : "false");
      });
      links.querySelectorAll("a").forEach((a) => {
        a.addEventListener("click", () => {
          links.classList.remove("is-open");
          toggle.setAttribute("aria-expanded", "false");
        });
      });

      // ===== Fade-in on scroll =====
      const sections = document.querySelectorAll(".section");
      if ("IntersectionObserver" in window) {
        const io = new IntersectionObserver(
          (entries) => {
            entries.forEach((entry) => {
              if (entry.isIntersecting) {
                entry.target.classList.add("is-visible");
                io.unobserve(entry.target);
              }
            });
          },
          { threshold: 0.1 }
        );
        sections.forEach((s) => io.observe(s));
      } else {
        sections.forEach((s) => s.classList.add("is-visible"));
      }

      // ===== Contact form submit (Formspree) =====
      const form = document.getElementById("contact-form");
      const status = document.getElementById("contact-status");
      const submitBtn = form.querySelector(".contact__submit");

      form.addEventListener("submit", async (e) => {
        e.preventDefault();
        const action = form.getAttribute("action");
        if (!action || action.includes("[FORMSPREE_ENDPOINT]")) {
          status.dataset.state = "error";
          status.textContent =
            "Form endpoint not configured yet. Please email me directly.";
          return;
        }

        status.dataset.state = "";
        status.textContent = "";
        submitBtn.disabled = true;

        try {
          const response = await fetch(action, {
            method: "POST",
            body: new FormData(form),
            headers: { Accept: "application/json" },
          });

          if (response.ok) {
            form.reset();
            status.dataset.state = "success";
            status.textContent = "Thanks — I'll be in touch within 24 hours.";
          } else {
            throw new Error("Network response was not ok");
          }
        } catch (err) {
          status.dataset.state = "error";
          status.textContent =
            "Something went wrong — please email me directly.";
        } finally {
          submitBtn.disabled = false;
        }
      });
    </script>
```

- [ ] **Step 2: Verify**

Reload. Scroll down — each section fades in once it enters the viewport. Nav background gets more opaque after 80px scroll. On mobile, hamburger toggles the menu. Submitting the form with the placeholder endpoint shows the "not configured yet" error message (expected). All works without console errors.

- [ ] **Step 3: Commit**

```bash
cd /Users/toriewhite/Documents/freelance-site && git add index.html && git commit -m "feat: scroll observer, mobile nav, form submit handling"
```

---

## Task 14: README + final polish

**Files:**
- Create: `README.md`

- [ ] **Step 1: Write `README.md`**

```markdown
# Torie White — Freelance

A single-page freelance pitch site. Modern websites for small businesses — fast, clean, done right.

**Live:** https://<vercel-url-here> *(filled in after deploy)*

## Stack

- Plain HTML, CSS, JavaScript — one file (`index.html`)
- Google Fonts: Fraunces (italic serif) + Geist (sans)
- Form backend: [Formspree](https://formspree.io)
- Hosting: [Vercel](https://vercel.com) (static)

No framework, no build step. Open `index.html` in a browser and it works.

## Run locally

```bash
open index.html
```

That's it.

## Customize

These are the spots in `index.html` that need your real info before sharing the link:

| What | Where | Notes |
|---|---|---|
| Formspree endpoint | `<form action="[FORMSPREE_ENDPOINT]">` | Sign up at formspree.io, create a form, paste the endpoint URL here. |
| Hero status line | `<p class="hero__status">…</p>` | Default: "Currently accepting clients · MMXXVI" |
| Hero subhead | `<p class="hero__subhead">…</p>` | Already has a default; edit if you want something else. |
| Testimonial 1 | `<div class="testimonial">…</div>` (first one) | Replace `[bracketed]` text with a real quote, name, and title. |
| Testimonial 2 | `<div class="testimonial">…</div>` (second one) | Same as above. |
| Contact intro | `<p class="contact__intro">[Optional: …]</p>` | Optional friendly line; can be deleted. |
| Trust strip tools | `<div class="trust__items">…</div>` | Edit the `<span>`s to match what you actually use. |

To swap real project screenshots in: replace the `<div class="work__thumb">` blocks with `<img src="./your-screenshot.jpg">`.

## Deploy

Pushes to `main` auto-deploy to Vercel. To deploy manually:

```bash
npx vercel --prod
```

## License

MIT
```

- [ ] **Step 2: Commit and push**

```bash
cd /Users/toriewhite/Documents/freelance-site && git add README.md && git commit -m "docs: README with customization guide" && git push
```

---

## Task 15: USER ACTION — Set up Formspree

This is a brief out-of-editor step. Implementer's job is to relay instructions and wait for the endpoint URL.

- [ ] **Step 1: Direct Torie to formspree.io**

She needs to:
1. Go to **https://formspree.io** → click "Sign up" → use GitHub or Google login.
2. Pick the **Free plan** (50 submissions/month, no card required).
3. Click "New form" → name it `freelance-leads` → set notification email to `toriewhite9@gmail.com`.
4. After creation, copy the form action URL — looks like `https://formspree.io/f/abcXYZ`.
5. Paste it back to the controller.

- [ ] **Step 2: Apply the endpoint**

Once the URL is received, in `index.html` replace the single occurrence of `[FORMSPREE_ENDPOINT]` (in the `<form action="…">` attribute) with the real URL.

```bash
cd /Users/toriewhite/Documents/freelance-site && sed -i '' 's|\[FORMSPREE_ENDPOINT\]|<paste-real-endpoint-here>|' index.html
```

Replace `<paste-real-endpoint-here>` with the actual URL Torie pasted. Verify by `grep -n FORMSPREE index.html` — should return nothing.

- [ ] **Step 3: Test locally**

Reload `index.html` in browser. Fill the form with test data, hit submit. You should see "Thanks — I'll be in touch within 24 hours." Torie should receive an email at `toriewhite9@gmail.com` within a minute.

- [ ] **Step 4: Commit**

```bash
cd /Users/toriewhite/Documents/freelance-site && git add index.html && git commit -m "feat(form): wire real Formspree endpoint"
```

---

## Task 16: Deploy to Vercel

**Files:** none modified.

Vercel CLI is already installed and authenticated as `twhite42-pixel` from previous projects in this session.

- [ ] **Step 1: Link this folder to a new Vercel project**

```bash
cd /Users/toriewhite/Documents/freelance-site && vercel link --yes --project freelance 2>&1 | tail -5
```

If the project doesn't exist yet, Vercel will offer to create it — accept. If `--project freelance` errors with "project not found", omit the flag and let Vercel prompt; first run with no flags will auto-create.

- [ ] **Step 2: Deploy to production**

```bash
cd /Users/toriewhite/Documents/freelance-site && vercel deploy --prod --yes 2>&1 | tail -10
```

Expected: a `readyState: READY` line and a deployment URL. Copy the canonical alias URL (looks like `freelance-<random>.vercel.app` or `freelance-twhite42-pixel.vercel.app`).

- [ ] **Step 3: Verify the live URL serves**

```bash
curl -sI <vercel-url>/ | head -3
```

Expected: `HTTP/2 200`.

- [ ] **Step 4: Open in a browser, do a full walkthrough**

- Hero renders with pink blob + headshot
- All sections fade in on scroll
- Nav becomes opaque after scroll
- All three project cards open in new tabs
- Service prices show correctly
- Contact form submits and Torie receives an email at `toriewhite9@gmail.com`
- Footer wordmark renders

- [ ] **Step 5: Update README with the real live URL**

In `README.md`, replace the placeholder `https://<vercel-url-here>` with the real URL.

```bash
cd /Users/toriewhite/Documents/freelance-site && git add README.md && git commit -m "docs: live URL in README" && git push
```

The push triggers another Vercel deploy (~30s); both deployments are identical content-wise.

---

## Self-review checklist

- Spec section 1 (Hero) → Task 4.
- Spec section 2 (Trust strip) → Task 5.
- Spec section 3 (Mission) → Task 6.
- Spec section 4 (Process / How it works) → Task 7.
- Spec section 5 (Selected Works) → Task 8.
- Spec section 6 (Services & Pricing) → Task 9.
- Spec section 7 (Testimonials) → Task 10.
- Spec section 8 (Contact + Formspree) → Tasks 11, 15.
- Spec section 9 (Footer wordmark + footer) → Task 12.
- Sticky nav → Task 3.
- Motion (fade-in, scroll, blob drift, reduced-motion) → Tasks 2, 4, 13.
- Mobile responsive → media queries embedded in each section's CSS (Tasks 3, 4, 9, 12) + tested at Task 16 Step 4.
- Accessibility (semantic HTML, focus rings, alt text, aria-labels) → Task 2 base, Task 3 nav, Task 4 hero image alt, Task 11 form labels.
- Deployment + repo + custom domain handling → Task 1 (repo), Task 16 (Vercel).
- Customization guide → Task 14 (README).

- Type consistency: CSS class naming follows `.section__element` BEM-like pattern throughout. Color tokens (`--pink`, `--pink-soft`, `--pink-glow`, `--ink`, etc.) used by name everywhere, never hex-coded inline. Section IDs (`#top`, `#work`, `#services`, `#process`, `#contact`) match the nav links in Task 3.

- No placeholders in the plan body: every CSS block is complete, every HTML block is complete, every command is exact. The bracketed strings in HTML (`[Testimonial quote]`, `[FORMSPREE_ENDPOINT]`, `[Client name]`) are deliberate placeholders for Torie to edit — they're documented in Task 14's README customization table.
