# Ajit Yadav — Portfolio

This repository contains a single-page portfolio site `myProject.html` for Ajit Yadav.

## What's included

- `myProject.html` — cleaned and consolidated single-page portfolio using Tailwind CSS and Font Awesome.
- Profile image referenced as `ajit.jpg` (not included).

## Publish to GitHub Pages

Recommended: publish from the `main` branch using the `docs/` folder, or from `gh-pages` branch.

Option A — serve from `main` using `docs/`:

```bash
# move file into docs/ then push
mkdir -p docs
mv myProject.html docs/index.html
git add docs/index.html
git commit -m "Publish portfolio to GitHub Pages (docs)"
git push origin main
```

Then enable GitHub Pages in the repository settings -> Pages -> Source: `main` / `docs`.

Option B — use `gh-pages` branch:

```bash
# deploy using a simple branch
git checkout --orphan gh-pages
git reset --hard
mv myProject.html index.html
git add index.html
git commit -m "Deploy portfolio to gh-pages"
git push -u origin gh-pages --force
```

## Next steps I can do for you

- Replace the demo video URL and `ajit.jpg` with your assets.
- Add a `CNAME` file for a custom domain.
- Create a small CI workflow to auto-deploy on push.

Additional notes:

- Add a `resume.pdf` file at the repository root to enable the "Resume" download link in the navbar.
- Replace the demo YouTube URL in `myProject.html` with your real demo video.
- If you want, I can create a GitHub Actions workflow to auto-deploy to GitHub Pages on push.

Tell me which you'd like and I will proceed.
