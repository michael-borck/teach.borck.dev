# teach.borck.education

A searchable catalogue of Michael Borck's teaching: university courses, faculty-development
workshops, executive education, research talks, and classroom resources such as
[AI Toys](https://aitoys.borck.education). Static Astro site with client-side search and
category filtering — no backend, no accounts.

Part of [borck.education](https://borck.education), alongside
[tools](https://tools.borck.education), [books](https://books.borck.education),
[simulations](https://simulations.borck.education), [security](https://security.borck.education),
and [programming](https://programming.borck.education).

## Content

All catalogue entries live in `src/data/teaching.ts`. To add a session or resource, append an
entry there (id, name, category, audience, format, description, siteUrl, repoUrl, tags). The
categories are `university`, `workshop`, `exec-ed`, `research`, and `resources`.

## Development

```bash
npm install
npm run dev      # local dev server
npm run build    # static build to dist/
```

## Deployment

Pushes to `main` build and deploy via GitHub Actions to GitHub Pages at
https://teach.borck.education (custom domain configured in `public/CNAME`).

MIT licensed.
