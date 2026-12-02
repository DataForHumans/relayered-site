# Relayered Design website

The one-page site for Relayered Design, at https://relayered.design.

Plain HTML and CSS, with no build step and no JavaScript. Hosted on Netlify, which deploys every push to `main`.

## Files

- `index.html`: the home page
- `thanks.html`: shown after someone submits the contact form
- `styles.css`: all styles
- `favicon.svg`, `images/`, `fonts/`: logo, photos, and self-hosted Atkinson Hyperlegible
- `_redirects`: Netlify redirects (`/tactile-maps` goes to the tactile maps section)

## Preview locally

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000. The contact form only works on Netlify.

## Contact form

The form uses Netlify Forms. Submissions appear in the Netlify dashboard under Forms, in the form named "interest".

## Accessibility

The site is built to meet WCAG 2.2 AA. Check changes with axe, pa11y, or Lighthouse, and by tabbing through the page, before pushing.
