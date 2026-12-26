# Prasad Bhalerao · Portfolio

Personal site: [prasadbhalerao.vercel.app](https://prasadbhalerao.vercel.app)

React 18 · TypeScript · Vite · Tailwind CSS · Framer Motion. Light (cream) and dark themes.

## Run

```bash
npm install
npm run dev      # http://localhost:8080
npm run build    # client build, SSR build, then prerender (scripts/prerender.js)
```

## Editing content

Everything on the site comes from `src/data/`:

| File | What |
| ---- | ---- |
| `profile.ts` | Intro, CGPA, stack, education, roles, socials |
| `projects.ts` | Selected work and "also built" list |
| `achievements.ts` | Hackathons, organised events, courses and certificates |

Achievements: add an object to `entries` with a unique `slug`. Optional fields:

- `cert`: `<year>/<slug>` of an image in `public/certs/<year>/` (full size) and `public/certs/<year>/thumb/` (≈640px)
- `original`: link to the original PDF/PNG in `public/certs/<year>/originals/`
- `photos`: paths in `public/events/<year>/`
- `result`: one or two words (`Winner`, `Finalist`, `3rd place`, `Selected`, `Organiser`). Wins, places, finals and selections are highlighted.
- `links`: `{ label, url }` pairs shown under the entry (source, live demo)
- `credentialId` / `verifyUrl`: shown with the certificate and added to structured data

In the grid view, tile size comes from the content: winners and finalists with photos get a large tile, entries with photos get tall or wide tiles, certificate-only entries get small ones.

## Structure

```text
src/
├── components/
│   ├── home/           Hero, Work, Stack, LogTeaser, About, Contact
│   └── achievements/   LogView (list), Bento (grid), EntryBody, EntryDialog, Lightbox
├── data/               Site content
└── pages/              Index, Achievements, NotFound
```

## Build output and SEO

`npm run build` prerenders every route to static HTML, so crawlers and AI tools read the full content without running JavaScript. `scripts/prerender.js` also writes, from the same data:

- `sitemap.xml` with every certificate image and event photo
- `llms.txt` and `llms-full.txt`: a plain-text profile, projects and every achievement with links
- an IndexNow ping on production deploys (key file in `public/`)

Structured data: `WebSite` and `Person` in `index.html`; `ProfilePage` and the project list on the home page; `Event` (with photos and links), `BreadcrumbList` and `EducationalOccupationalCredential` on the achievements page. `public/robots.txt` allows the main AI crawlers.

Vercel serves clean URLs and a real 404 status for unknown paths (`vercel.json`).
