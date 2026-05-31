# Freelance Pitch Site — Design Spec

**Date:** 2026-05-31
**Owner:** Torie White
**Project path:** `~/Documents/freelance-site`
**Repo:** `twhite42-pixel/freelance` (public)
**Status:** Approved design, ready for implementation plan

---

## Goal

A single-page freelance pitch site that converts small-business owners into contact-form leads. Lives alongside Torie's editorial portfolio (which is for job search) — this one is purely for client acquisition. Deliberately simple, fast-loading, easy to share over text or email.

## Audience and outcome

- **Audience:** small-business owners and managers who need a website or business automation but don't have a dev team. Not recruiters. Not other designers.
- **Primary outcome:** visitor submits the contact form within a single session.
- **Secondary outcome:** visitor sees enough proof in the projects section to trust Torie can ship.

## Non-goals

- Multi-page routing — single scrolling page.
- A blog or CMS.
- Authentication or user accounts.
- A framework — plain HTML/CSS/JS in a single file.
- A custom domain — deferred until the Vercel `.vercel.app` URL stops feeling sufficient.
- Analytics, tracking, cookie banners — out of scope for v1.

## Positioning

- **Hero headline pattern (Dribbble template):** "Hi, I'm Torie" (bold sans) + "Web Designer" (italic serif). The italic serif role is the visual moment.
- **Tone:** clear, confident, business-pragmatic. No "AI" buzzwords (deliberate — saturated and reads gimmicky to the target audience). No tech jargon.
- **Voice:** Torie talking like a person, not corporate.

## Aesthetic direction

Inspired by the Dribbble shot at `dribbble.com/shots/26641268-Personal-Portfolio-Website` — cream background with a vibrant accent gradient blob in the hero, italic serif paired with bold sans, headshot featured prominently. The Dribbble's accent green is replaced with **vibrant pink** at Torie's request.

### Palette

| Token | Value | Usage |
|---|---|---|
| `--cream` | `#F8F5EE` | Page background |
| `--ink` | `#0A0A0A` | Primary text |
| `--ink-dim` | `#6B6961` | Secondary text, captions |
| `--surface` | `#FFFFFF` | Cards, tiles, form fields |
| `--line` | `rgba(10,10,10,0.08)` | Hairline borders, dividers |
| `--pink` | `#EC4899` | Accent — CTAs, italic serif numbers, link hovers, gradient blob center |
| `--pink-soft` | `#FBCFE8` | Gradient blob outer fade, hover backgrounds |
| `--pink-glow` | `rgba(236, 72, 153, 0.18)` | Soft shadow on hover, button glow |

### Typography

- **Display (italic serif):** **Fraunces** with `font-style: italic` and high optical size (`opsz` 144). Used for: the italic word in the hero headline ("Web Designer"), section labels like "Selected Works," the giant footer wordmark, big numbered step markers, and price values.
- **Headline (bold sans):** **Geist** at weight 600–700. Used for: "Hi, I'm Torie," card and tile titles, mission statement.
- **Body:** **Geist** at weight 400. Used for: paragraphs, navigation, button labels, form labels, captions.
- All three loaded via Google Fonts.

### Spacing, radius, shadows

- 8-point grid throughout.
- Card and tile radius: 16px.
- Button and input radius: 9999px (pill — matches the Dribbble's pill aesthetic).
- No shadows at rest. Hover: soft pink-tinted shadow on cards and CTAs.

### Distinctive visual moves (matching Dribbble)

- **Hero pink gradient blob** — large soft radial gradient anchored top-left of the hero, pink center fading to transparent. Creates the "personality" of the page.
- **Italic serif + bold sans pairing** — the headline alternates between the two within the same line.
- **Numbered step cards** with massive italic pink Fraunces digits.
- **Massive name wordmark** in the footer with a pink gradient bleed behind — same as Dribbble's "Elian Ross" moment.

## Page structure (top to bottom)

### Sticky nav

- Pill-shaped, floating, semi-transparent cream background with a hairline border. Sits at the top of the viewport with a small margin (~16px from the top edge).
- Left: "Torie White" wordmark (Geist semibold).
- Right: anchor links — `Work`, `Services`, `Process`, `Contact` — followed by a pink-filled "Get in touch" pill button that scrolls to the contact section.
- Becomes more opaque once user scrolls past 80px.
- On mobile (<700px): collapses to a hamburger that reveals an overlay menu.

### 1. Hero

- Full viewport height (`100svh`).
- **Pink gradient blob** positioned top-left, ~60vw wide, blurred radial gradient from `--pink` center to transparent edges.
- Above the headline, small Geist mono-ish text: `Currently accepting clients · MMXXVI` (placeholder she can edit).
- **Headline (large):**
  - Line 1: "Hi, I'm Torie" (Geist bold, ~6rem clamp).
  - Line 2: "Web Designer" (Fraunces italic, ~6rem clamp, pink color).
- Subhead (Geist 400, muted): `[Subhead — short one-liner that elaborates on what you do]` — placeholder.
- Two pill buttons stacked horizontally:
  - **"Get in touch"** — pink filled, white text, scrolls to contact.
  - **"Download CV"** — outlined, ink text, links to `/resume.pdf` (or omitted if no PDF; the file will be copied in during implementation).
- **Headshot on the right** — 380px tall, rounded `16px`, sits over the pink gradient blob so the photo's left edge fades into the pink. Slight desaturation filter to harmonize with the cream theme.
- On mobile (<700px): the headshot moves below the headline; the gradient blob compresses but stays.

### 2. Trust strip

- Cream bg with hairline dividers above and below.
- Small Geist text on the left: "Building with" or "Currently using" — placeholder copy.
- Row of 5–6 small text logos (or just word marks): `Vite`, `Next.js`, `React`, `Tailwind`, `Vercel`, `Figma` — Torie can edit. No image assets needed; pure text in light gray.

### 3. Mission statement

- Cream bg, generous vertical padding (~12rem).
- Small Geist label above: "Hello —"
- Centered serif italic block in Fraunces, ~3.5rem clamp:
  > *"My focus is on building modern websites that help small businesses look and feel as good as they actually are."*

### 4. How it works

- Section label: small Geist uppercase, with a pink hairline accent.
- Section title: italic Fraunces large — *"Here's how it works"*
- Three numbered cards in a 3-column grid (1 col on mobile, 2 cols on tablet, 3 cols on desktop):

| # | Title | Body |
|---|---|---|
| **01** | Discover | We hop on a 30-minute call. You tell me about your business, your audience, and what success looks like. No tech-speak required. |
| **02** | Design | I send you a clean, modern mockup within 3 days. You tell me what to change. We iterate until it's right. |
| **03** | Deliver | I ship a fully-built, mobile-responsive site and walk you through how to update it. Live in days, not months. |

- The `01 · 02 · 03` digits render in massive italic pink Fraunces (~5rem) at the top of each card.
- Cards: white surface, 16px radius, hairline border, hover lifts 4px with soft pink shadow.

### 5. Selected Works

- Section label: small Geist uppercase, pink hairline accent.
- Section title: italic Fraunces — *"Selected Works"*
- Three project cards in a responsive grid (1 col mobile, 2 cols tablet, 3 cols desktop):

| Project | Title | Description | URL |
|---|---|---|---|
| 1 | Expense Tracker | A multi-user SaaS for personal expense tracking. Auth, charts, real database — built end-to-end. | `https://expense-tracker-eosin-nu.vercel.app/` |
| 2 | Marshall Axsom | Editorial portfolio site for a classical pianist. Clean typography, performance recordings, easy to maintain. | `https://moaxsom.github.io/MarshallAxsom/` |
| 3 | Custom Glass Tumblers | Brand and storefront for a sustainable tumbler line. Designed to sell with social and payment integrations. | `https://customglasstumblers.carrd.co/` |

- Each card:
  - Top: solid pink-tinted block (height ~200px) with the project's first letter in massive Fraunces italic (cream color, semi-transparent). Easy to swap for a real screenshot by replacing the placeholder `<div>` with an `<img>`.
  - Project name (Geist 600).
  - Description (Geist 400, muted).
  - "View live →" link (pink, with arrow that slides on hover).
- Card hover: lifts 4px with soft pink shadow.

### 6. Services & Pricing

- Section label + title pattern (italic Fraunces): *"Services & Pricing"*
- Three tiles in a 3-column grid (1 col mobile):

| Service | Price | What's included |
|---|---|---|
| Website Design | **$350** | Custom 1–5 page site · Mobile responsive · Domain setup help |
| Landing Page | **$250** | Single conversion-focused page · Contact form wired up · Live in 3 days |
| Business Automation | **$400** | One workflow automated end-to-end · Saves ~5 hours/week · Setup + training included |

- Prices render in big italic pink Fraunces.
- Bullet points: small Geist with a `•` separator inline (matches Dribbble's tight info density).
- Tile hover: 4px lift, soft pink shadow.

### 7. Testimonials

- Section label + title (italic Fraunces): *"What clients say"*
- Two quote cards side-by-side (stacks on mobile):
  - Quote in `[brackets]`: `[Testimonial quote goes here. Two or three sentences about working with me.]`
  - Attribution: `[Client name]`, `[Their title / company]`
  - Small italic Fraunces opening-quote glyph in the top-left of each card (pink, semi-transparent).

### 8. Contact — "Let's Make It Happen"

- Section label (small Geist).
- Section title: italic Fraunces, large — *"Let's make it happen."*
- Short intro line: `[Optional: one or two sentences inviting the visitor to reach out.]`
- Contact form:
  - `name` — required, text, pill input.
  - `email` — required, email, pill input.
  - `message` — required, textarea, 4 rows, rounded.
  - Submit button: pink pill, white text, "Send message" with an arrow.
- Form posts to **Formspree** — endpoint URL Torie provides during implementation.
- Below the form: "Or email me directly: **toriewhite9@gmail.com**" (mailto link, pink hover).
- After successful submit: in-page confirmation ("Thanks — I'll be in touch within 24 hours."). On error: "Something went wrong — please email me directly."

### 9. Footer wordmark + footer

- Above the actual footer line: a giant **"Torie White"** wordmark in Fraunces italic, ~12rem clamp, sitting over a soft pink gradient that bleeds in from the bottom — same gesture as the Dribbble's "Elian Ross."
- Below the wordmark, slim footer:
  - © Torie White MMXXVI
  - Center: "Built with care"
  - Right: GitHub link (`https://github.com/twhite42-pixel`)

## Motion + UX details

- **Smooth scroll** between sections via CSS `scroll-behavior: smooth` and anchor links.
- **Sticky nav** with opacity transition once scrolled past 80px.
- **Fade-in-on-scroll** for each section using `IntersectionObserver`. Sections start `opacity: 0; transform: translateY(20px)`, animate to `opacity: 1; transform: translateY(0)` over 600ms when ≥10% of the section enters viewport. Plays once.
- **Pink hero gradient blob** has a very subtle ambient drift — `transform` oscillating ±10px over 12s, looped (CSS keyframes). Disabled on `prefers-reduced-motion`.
- **Hover states:** cards lift 4px with pink-tinted shadow; CTA pills brighten; nav links underline with pink.
- **Reduced motion:** fades become instant, scroll becomes `auto`, blob drift disabled.

## Technical approach

- **Single file.** One `index.html` with `<style>` and `<script>` in `<head>` / `<body>`. No separate CSS or JS files. No build step. No package.json. No npm.
- **Google Fonts** loaded via `<link>` in `<head>`.
- **No frameworks**, no dependencies.
- **Static assets:** `headshot.jpg` already in place in `~/Documents/freelance-site/` (1.4MB). Will be referenced as `./headshot.jpg` from the HTML.
- **Resume:** Torie can later copy `resume.pdf` into the project root; the "Download CV" button links to `./resume.pdf` and gracefully 404s until the file exists.
- **Deploy:** Vercel as a static site. It auto-detects there's no framework and serves `index.html` directly.

## Repo structure

```
freelance-site/
├── index.html      # Everything: HTML, CSS, JS
├── headshot.jpg    # Already in place
├── resume.pdf      # Torie drops in later (optional)
├── README.md       # Stack note, run instructions, customization list
├── .gitignore      # macOS junk
├── LICENSE         # MIT
└── docs/superpowers/
    ├── specs/2026-05-31-freelance-site-design.md   (this file)
    └── plans/2026-05-31-freelance-site.md          (next)
```

## Hosting + deployment

- New GitHub repo: `twhite42-pixel/freelance`.
- Vercel project: imported from the repo. Auto-deploys on push to `main`.
- Public URL: assigned by Vercel (likely `freelance-<random>.vercel.app`). Can be renamed in Vercel project settings to something cleaner like `toriewhite.vercel.app`.

## What Torie needs to provide during implementation

These render as bracketed placeholders by default. Once she provides them, we replace them in the HTML directly.

| Item | Where in the file | Default placeholder |
|---|---|---|
| Formspree form endpoint URL | `<form action="...">` | `[FORMSPREE_ENDPOINT]` — form won't submit until swapped |
| Hero subhead text | Below the "Hi, I'm Torie · Web Designer" headline | `[Subhead — short one-liner that elaborates on what you do]` |
| Hero status line | Above the headline | `Currently accepting clients · MMXXVI` (editable default) |
| Mission statement copy | Section 3 | Live default copy already provided; she can edit |
| "How it works" step copy | Section 4 | Live default copy already provided; she can edit |
| Testimonial 1 — quote, name, title | Section 7 | `[Testimonial quote …]` / `[Client name]` / `[Their title / company]` |
| Testimonial 2 — same | Section 7 | Same as above |
| Contact intro copy | Section 8 | `[Optional: one or two sentences …]` |
| Trust-strip logo names | Section 2 | Editable defaults |
| Resume PDF (optional) | `./resume.pdf` | If absent, the "Download CV" button 404s — recommend hiding or omitting until the file exists |

The README reproduces this list for easy reference after deploy.

## Accessibility

- Semantic HTML — `<nav>`, `<header>`, `<main>`, `<section>`, `<footer>`, `<h1>`–`<h3>`.
- All interactive elements keyboard-reachable with visible focus rings (pink outline on focus).
- Color contrast: near-black on cream meets WCAG AAA. Pink on cream meets AA for large text — used on CTAs, italic serif moments, and links only.
- Form fields have associated `<label>` elements.
- `prefers-reduced-motion: reduce` honored — fades, scroll, blob drift all disabled.
- Headshot has alt text: `"Portrait of Torie White"`.

## Out of scope

- Light mode / theme toggle (already light).
- Internationalization.
- A blog or case-study sub-pages.
- A custom domain (deferred).
- Real screenshots in project cards — placeholder blocks for now; swap to real images later.

## Success criteria

- Page loads in under 1 second on broadband (single HTML file, no JS framework).
- Lighthouse scores: Performance ≥ 95, Accessibility ≥ 95.
- Form submission delivers an email to Torie within 60 seconds.
- All three project links open the live site in a new tab.
- Looks polished on mobile (375px wide), tablet (768px), and desktop (1280px+).
- Headshot renders crisply (source is 1.4MB JPEG, sufficient resolution).

## Open questions

None blocking. The Formspree endpoint is the only deferred value, and it has a concrete placeholder until provided.
