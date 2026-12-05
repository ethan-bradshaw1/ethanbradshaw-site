# Ethan Bradshaw portfolio

Static site, no build step. Netlify publishes the repository root (see `netlify.toml`).

- `index.html`: the whole page (styles, data and script)
- `photos/`: stills, in the order listed in `STILLS` in `index.html`
- `media/`: social clips, hosted long form clips and YouTube thumbnails

Changes go on a branch with a pull request. Netlify builds a deploy preview for review,
and merging to `main` publishes the live site.
