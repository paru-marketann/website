# Marketann website

The marketann.ai landing page, built with [Astro](https://astro.build). It's a static site:
`npm run build` outputs plain HTML/CSS/JS to `dist/`, which can be hosted anywhere.

## Deploying

The site is hosted on Netlify, which builds it from this GitHub repo (settings in `netlify.toml`):

- **Push or merge to `main`** and Netlify builds and deploys to production.
- **Open a pull request** and Netlify posts a deploy preview link on it, so changes can be checked
  before they're merged.

Day-to-day: make a branch, commit, push it, open a pull request, check the preview, merge.

## Commands

| Command           | What it does                                  |
| ----------------- | --------------------------------------------- |
| `npm install`     | Install dependencies                          |
| `npm run dev`     | Dev server with hot reload at localhost:4321  |
| `npm run build`   | Production build into `dist/`                 |
| `npm run preview` | Serve the production build locally            |

## Structure

```
src/
  layouts/Base.astro           <head>, fonts, global styles
  styles/global.css            design tokens, reset, Apercu @font-face
  pages/
    index.astro                the homepage
    work-with-us.astro         Work with us page
    about.astro                About page (built, not linked or indexed yet: see the TODOs)
    privacy.astro              privacy placeholder
  components/
    Header.astro, Hero.astro, WorkWithUs.astro, WorkPoints.astro, Quadrado.astro,
    TwoWays.astro, WhyUs.astro, Footer.astro, Logo.astro
    ContactForm.astro          contact section + form (see below)
    WaitlistForm.astro         email signup (see below)
    BrandEngine/               the hero animation (markup, namespaced CSS, timeline in TS)
public/
  fonts/                       Apercu .woff2 (web licence) + Holiday Journey logo font
```

Component styles are scoped by Astro. The one exception is `BrandEngine/brand-engine.css`,
which is global because the animation creates elements at runtime, so every selector in it
is prefixed with `.be`.

## Forms (Formspree)

All three forms post to one Formspree form: the brand check email box (hero), the Quadrado
early access email box (Quadrado section) and the contact form. Copy `.env.example` to `.env`
and set `PUBLIC_FORM_ENDPOINT` to its URL (`https://formspree.io/f/...`), then restart the dev
server. The same variable needs setting on the host, since it's baked in at build time.

Every submission includes `form: "brand-check"`, `form: "beta"` or `form: "contact"`. The two
email boxes send just an email; contact entries add name, company and message. Each sets `_subject` so the notification
emails are easy to tell apart.

If the variable is unset, the email boxes just show its thank-you message (storing nothing) and the
contact form opens a pre-filled email to info@marketann.ai. The contact form also has a hidden
"website" field that catches bots: anything that fills it in is quietly dropped.

## Fonts

The brand font is Apercu (Colophon Foundry), licensed for web use and self-hosted as .woff2 in
`public/fonts/` (regular, medium, bold). Headings use Holiday Journey, the logo typeface.
Figtree from Google Fonts is the fallback if the Apercu files fail to load.

## Animation debugging

In the browser console, `__beSeek(t)` freezes the hero animation at `t` seconds, and
`__beTotal` holds the loop length.
