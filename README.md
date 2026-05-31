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
