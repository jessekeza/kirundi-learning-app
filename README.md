# Kirundi learning app

An interactive course for learning Kirundi, the language of Burundi.

**Live site:** https://jessekeza.github.io/kirundi-learning-app/

## What's in it (Phase 1)

- A guided lesson path that awards XP and keeps a daily streak
- A morpheme builder for putting verbs together from prefixes, roots and suffixes, with each part colour-coded
- Spaced-repetition flashcards that schedule reviews for you
- Greeting and market dialogues

Your progress is saved in your browser's local storage, so it stays on the device you use.

## How it's built

The whole app is a single static file, `index.html`. It loads React, Tailwind CSS and Babel from a CDN and compiles its JSX in the browser, so there's no build step and nothing to install.

## Run it locally

Open `index.html` in a browser. If you'd rather serve it over HTTP, which is closer to how GitHub Pages serves it, run this from the repository folder:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deployment

`.github/workflows/deploy-pages.yml` publishes the site to GitHub Pages whenever a change lands on `main`. You can also start it by hand from the **Actions** tab with **Run workflow**.

It only works once Pages is set to use GitHub Actions: go to **Settings → Pages** and set **Source** to **GitHub Actions**.
