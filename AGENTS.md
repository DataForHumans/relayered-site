# Instructions for agents working in this repo

This is the website for Relayered Design, a small design and fabrication studio in Byron, Minnesota. Relayered Design is a DBA of Data for Humans LLC. The live site is https://relayered.design.

The site is one page plus a thanks page. Keep it that small and that simple. Most requests will be copy edits or small layout changes. If a request seems to need a framework, a build step, a new page, or JavaScript, stop and ask the owner first.

## Stack and files

Plain HTML and CSS. No framework, no build step, no package.json, no JavaScript.

- `index.html`: the home page. Sections in order: intro (H1), Tactile maps (`#tactile-maps`, dark band), Other work (`#work`), How we work, About (`#about`), Get in touch (`#contact`, white, holds the form).
- `thanks.html`: shown after a form submission.
- `styles.css`: all styles. No inline styles in the HTML.
- `favicon.svg`: the logo mark.
- `images/`: web-sized photos, each as a JPEG and a WebP.
- `fonts/`: self-hosted Atkinson Hyperlegible, weights 400 and 700.
- `_redirects`: Netlify redirect rules.
- `assets-in/`: full-size originals and the design mockup. It is gitignored. Never commit it.

`index.html` and `thanks.html` share the same header and footer. When you change one, make the same change in the other.

## Hosting and deploys

- Hosted on Netlify. There is no build command, and the publish directory is the repo root.
- Every push to `main` deploys to production. Never push to `main` directly. Work on a branch and open a pull request.
- The contact form uses Netlify Forms. Keep these exactly as they are: `name="interest"`, `method="POST"`, `data-netlify="true"`, `netlify-honeypot="bot-field"`, `action="/thanks.html"`, the hidden `form-name` input, and the hidden honeypot field. If you add, rename, or remove a form field, tell the owner, because Netlify only picks up form changes on the next deploy.
- `_redirects` rules are matched top to bottom. Domain redirects go above path redirects.

## Brand rules

Colors. Use only these:

| Role | Color |
|---|---|
| Text | `#141414` |
| Page background | `#F6F4EF` |
| Form section background | `#FFFFFF` |
| Secondary text on light backgrounds | `#333333` |
| Links and focus outlines on light backgrounds | `#1B4FD1` (hover `#0F2F86`) |
| Accent, signal yellow | `#FFD000` (hover `#FFE566`) |
| Muted text on dark backgrounds | `#DCD9D2` |
| Rule lines | `#B9B5AD` |

Use the yellow only on `#141414` backgrounds. Never use it as text, lines, or outlines on a light background.

Type: Atkinson Hyperlegible 400 and 700, with Arial, sans-serif as the fallback. Set type sizes in rem, not px.

Do not add:

- Small uppercase "eyebrow" or kicker labels above headings
- Emoji or decorative icons
- Gradients or shadows
- Animation or transitions. Smooth scrolling is allowed only inside `prefers-reduced-motion: no-preference`.

## Writing rules

- Voice: plain, calm, and specific. No marketing language, superlatives, or hype.
- Never use em dashes or en dashes, in copy, alt text, titles, comments, or commit messages. Use commas, colons, or periods. Hyphens in compound words are fine.
- Use copy the owner gives you exactly as written. Ask before rewording it.
- The copyright line is `© 2026 Relayered Design`, written as plain text. Do not make it update itself. Change the year only when the owner asks, for example to `2026-2027` after an update in a later year.

## Accessibility

The site targets WCAG 2.2 AA, and the footer says so. Every change has to keep that true.

- One H1 per page, and no skipped heading levels.
- Keep the landmarks (header, nav with `aria-label`, main, footer) and the "Skip to main content" link as the first focusable element on the page.
- Every text and background pair needs at least 4.5:1 contrast for body text, and 3:1 for large text and for UI parts such as borders and focus outlines. Check any new pair before you use it.
- Never remove focus outlines. Use 3px `#1B4FD1` on light backgrounds and 3px `#FFD000` on dark ones.
- Touch targets must be at least 44 by 44 px. Links inside a sentence are the only exception.
- Form fields need visible labels, never placeholder-only labels. Write "(required)" and "(optional)" as text, and put the `required` attribute on required fields.
- Give every meaningful image alt text that describes what it shows. Decorative images get `alt=""`. The inline logo stays `aria-hidden` because the name is written next to it.
- The layout must work at 320 px wide and at 400% zoom, with no horizontal scrolling and no overlapping text.

## Images

Resize new photos before committing them: about 480 px wide for small images and 1200 px for large ones. Save each one as an optimized JPEG and a WebP, and use a `<picture>` element with the JPEG as the fallback. Always set `width` and `height` on the `<img>`. Use `loading="lazy"` for images below the first screen.

## Checking your work

Preview locally:

```sh
python3 -m http.server 8000
```

Before you open a pull request:

1. Look at the page at 320, 768, and 1280 px wide.
2. Tab through both pages and check that every control shows its focus outline.
3. Run an automated check, for example `npx @axe-core/cli http://localhost:8000/ http://localhost:8000/thanks.html`. It should report 0 violations.
4. Search your changes for em dashes and en dashes. There should be none.

Install tools such as axe, pa11y, or Lighthouse with `npx` or in a temporary folder. Do not add a package.json or node_modules to the repo.

## Pull requests

- Keep each pull request to one purpose, with a short description of what changed and how you checked it.
- Never commit secrets, credentials, `.netlify/`, or files from `assets-in/`.
