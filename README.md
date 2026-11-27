# miracetimusic.com

## Preview locally
    uv run --no-project python -m http.server 8000
then open http://localhost:8000

## Publish
    git push

## Where to edit
- Pages: `index.html`, `music.html`, `concerts.html`, `about.html`, `contact.html`
- Colors & fonts: top of `css/style.css` (`:root`)
- Images: put them in `images_processed/`
- The menu and footer are repeated in each page: update all 5 when you change them.

## After changing `css/style.css` or `js/main.js`
Every page loads them with a version (`style.css?v=2026-11-27`) so browsers fetch the new file
instead of an old copy from their cache. Change the version in all pages
(see the current one with `grep -o '?v=[^"]*' index.html`):

    sed -i 's/?v=CURRENT"/?v=NEW"/' *.html fr/*.html
