# ener001.github.io

My personal site, served by GitHub Pages: **[ener001.github.io](https://ener001.github.io)**

| Path | What's there |
|---|---|
| [`/`](https://ener001.github.io) | Portfolio: about me, selected projects, toolbox, education and contact. English and Turkish, dark and light theme. Project cards load their star counts and last-update dates live from the GitHub API. |
| [`/halisaha/`](https://ener001.github.io/halisaha/) | **Halı Saha**: a web app for our amateur football group. Upcoming and past matches, squads and formations, player ratings, match photos and videos, news, and player market values. Data syncs through Firebase. |
| [`/halisaha/admin/`](https://ener001.github.io/halisaha/admin/) | Short link to the Halı Saha admin panel (`/halisaha/#admin`). |

## How it's built

Plain HTML, CSS and JavaScript, one self-contained file per page. No framework and no build step, so
whatever is on `main` is what's live.

```
index.html                 portfolio
halisaha/index.html        Halı Saha app
halisaha/admin/index.html  redirect to the admin panel
```

## Running it locally

```bash
git clone https://github.com/Ener001/Ener001.github.io
cd Ener001.github.io
python -m http.server 8000      # then open http://localhost:8000
```

Pushing to `main` deploys. The site updates about a minute later.
