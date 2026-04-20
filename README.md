# Viking Primary School — website

Static landing page for Viking Primary School in Lusaka, Zambia.
A community-run school for 40 street-connected children, founded by Mambwe
and supported by Norwegian donors.

## Structure

```
public/
  index.html      # single-page landing site
  styles.css
  images/
    school-hero.jpeg
resources/        # source docs (PDFs, budget, original photo)
vercel.json       # serves ./public as static site
```

## Local preview

Any static server works, for example:

```bash
npx serve public
# or
python -m http.server -d public 5173
```

Then open `http://localhost:3000` (or whichever port the server prints).

## Deploy to Vercel

1. Push this repo to GitHub.
2. In Vercel, **Add New → Project** and import the repo.
3. Framework preset: **Other**. Build command: *(leave empty)*.
   Output directory: **public** (already set in `vercel.json`).
4. Deploy. Every push to `main` will redeploy.

Or from the CLI:

```bash
npm i -g vercel
vercel         # preview
vercel --prod  # production
```

## Updating content

All copy lives in `public/index.html`. Colours live as CSS custom properties at
the top of `public/styles.css` (`--green-800`, `--gold`, etc.). Replace the
hero photo at `public/images/school-hero.jpeg` — keep the same filename and
aspect ratio-wise-ish a landscape-ish portrait composition for the crop to
look right.

## Contact

- Henning Olweus — holweus@gmail.com · +47 969 69 149
- Olaf Styrmoe — olafalexanderstyrmoe@gmail.com · +47 477 05 321
