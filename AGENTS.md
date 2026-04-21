# Agent Notes

## Project

This is a static website for Viking Primary School in Lusaka, Zambia.

- Main page: `index.html`
- Styling: `styles.css`
- Media: `images/`
- Source documents: `resources/`
- Vercel config: `vercel.json`

No build step is required. The site can be previewed with any static server, for example:

```powershell
python -m http.server 5173
```

## Working Rules

- Keep the site static unless the user explicitly asks for a framework.
- Preserve the warm school/donor tone and the existing green/gold visual identity.
- Use real school photos and videos from `images/` when adding visual sections.
- Prefer accessible image alt text and lazy loading for non-hero media.
- Keep copy factual. Do not invent payment details, registration status, or new statistics.
- Avoid destructive git commands and do not revert user changes unless explicitly asked.

## Permissions And Commands

Routine commands that are expected for this repo:

```powershell
git status -sb
git diff
git add index.html styles.css README.md AGENTS.md CLAUDE.md images resources
git commit -m "Improve Viking Primary School website"
git push origin main
```

Safe validation commands:

```powershell
python -m http.server 5173
```

Ask before running destructive filesystem operations, force pushes, history rewrites, package installs, or commands that need network access beyond `git push`.

## Deployment

The repo deploys from GitHub to Vercel. Pushing `main` is expected to trigger a production redeploy.
