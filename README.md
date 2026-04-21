# Viking Primary School — website

Static landing page for Viking Primary School in Lusaka, Zambia.
A community-run school for 40 street-connected children, founded by Mambwe
and supported by Norwegian donors.

## Structure

```
index.html        # single-page landing site
styles.css
images/           # hero photo, latest school photos, and short videos
  school-hero.jpeg
resources/        # source docs (PDFs, budget, original photo)
AGENTS.md         # workflow notes for future Codex/agent sessions
CLAUDE.md         # pointer to AGENTS.md for Claude sessions
```

## Local preview

Any static server works, for example:

```bash
npx serve .
# or
python -m http.server 5173
```

Then open the URL the server prints.

## Deploy to Vercel

Vercel auto-detects this as a static site — no settings needed.

1. Push this repo to GitHub.
2. In Vercel, **Add New → Project** and import the repo. Accept the defaults.
3. Deploy. Every push to `main` will redeploy.

Or from the CLI:

```bash
npm i -g vercel
vercel         # preview
vercel --prod  # production
```

## Updating content

All copy lives in `index.html`. Colours live as CSS custom properties at the
top of `styles.css` (`--green-800`, `--gold`, etc.).

For new media, add photos/videos to `images/`, reference them from the school
life section, and use descriptive alt text plus `loading="lazy"` on non-hero
images. Replace the hero photo at `images/school-hero.jpeg` only when the
first viewport should change.

## Contact

- Henning Olweus — holweus@gmail.com · +47 969 69 149
- Olaf Styrmoe — olafalexanderstyrmoe@gmail.com · +47 477 05 321
