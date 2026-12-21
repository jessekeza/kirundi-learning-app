# Kirundi learning app

An interactive course for learning Kirundi, the language of Burundi.

**Live site:** https://jessekeza.github.io/kirundi-learning-app/

## What's in it (Phase 1)

- A guided lesson path that awards XP and keeps a daily streak
- A morpheme builder for putting verbs together from prefixes, roots and suffixes, with each part colour-coded
- Spaced-repetition flashcards that schedule reviews for you
- Greeting and market dialogues
- A feedback page for general suggestions and for reporting words that are pronounced, spelt or translated wrong

Your progress is saved in your browser's local storage, so it stays on the device you use.

## Feedback

The site has no server, so the feedback page doesn't store anything itself. It turns what someone writes into a pre-filled GitHub issue on this repository (posting it needs a free GitHub account), and it can copy the text so it can be sent another way. To also show an "Email it" button, set `email` in the `FEEDBACK` object near the feedback tab in `index.html`.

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
