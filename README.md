# Shine R Mathew | Portfolio

Personal portfolio site: cartoon style with 4 extra dark styles, a photo puzzle, games, an anonymous Gossip corner, and a brief form.
Plain HTML, CSS and JavaScript. No build step needed.

## Put it online with GitHub Pages
1. Sign in to GitHub and create a new repository (for a personal site, name it `scilentwacher.github.io`; any other name also works).
2. Upload **everything in this folder** (keep the `assets` folder exactly as it is, and include the hidden `.nojekyll` file). On the repository page: **Add file > Upload files**, drag the files in, then **Commit changes**.
3. Open **Settings > Pages**. Under "Build and deployment" choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then **Save**.
4. After a minute or two the site is live at `https://scilentwacher.github.io/` (or `https://scilentwacher.github.io/REPO-NAME/` for other repository names).

## Folder map
- `index.html`: the page content
- `assets/css/style.css`: all styles (themes and skins are near the bottom)
- `assets/js/main.js`: all effects and games. The Gossip corner settings (`var G={...}`) are near the end.
- `assets/img/`, `assets/video/`: photos and the locker intro video
- `docs/GOSSIP-SETUP.md`: how to connect the Gossip corner to a Google Form
- `404.html`, `favicon.svg`, `robots.txt`, `.nojekyll`: site basics

## Things to know
- Test with GitHub Pages or a local server (for example `python3 -m http.server`), not by double-clicking `index.html`. Browsers block the photo puzzle from reading local image files.
- To change a photo, replace the file in `assets/img/` and keep the same name.
- The Gossip corner stays in demo mode until you paste your four Google links into `assets/js/main.js`.
