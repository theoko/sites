---
project: sites
type: static-site
url: https://theoko.github.io/sites/
status: live
---

# sites: index of every theoko.github.io site

One hand-written `index.html`, served by GitHub Pages from `main`, with no build step. On load it reads `api.github.com/users/theoko/repos` and lists every public repo that has Pages on (this repo excluded), newest push first. A new site's title and description come from its own `<title>` and meta description.

## NON-NEGOTIABLES
- **The built-in list is the fallback** for when the API is unreachable or rate-limited (60 requests/hour per visitor IP). When a site is added or renamed, update the saved rows too.
- **Public page:** no visa or immigration status, contact details or private material in the saved rows.
- **Commit identity:** 12663867+theoko@users.noreply.github.com.
- **Secrets:** none. The API call is unauthenticated.

## Change and deploy
Edit `index.html`, screenshot it at 1440 and 390 with `~/tech-site-build/sites-shot.js` against a local `python3 -m http.server`, commit, push, then compare the live page's hash with the local file.
