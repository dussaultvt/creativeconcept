# Creative Concept website

Website for Creative Concept, a screenprinting and embroidery shop in St. Albans, Vermont.
Plain HTML, CSS and JavaScript. No build step and no frameworks.

## Files

- `index.html` is the homepage.
- `try.html` is the "Try your design" mockup tool.
- `assets/` holds the images, logos and shared styles (`site.css`).
- `.nojekyll` tells GitHub Pages to serve the files as they are.

## Put it online (free, GitHub Pages)

1. Sign in at github.com and create a **new repository**, for example `creative-concept-site`.
   It must be **Public**: free accounts can only publish Pages from public repos.
2. Click **uploading an existing file** and drag in everything in this folder, including the `assets` folder.
   Click **Commit changes**.
3. In the repo, go to **Settings → Pages**. Under "Build and deployment", set Source to
   **Deploy from a branch**, Branch to **main** and folder **/ (root)**. Click **Save**.
4. Wait a minute or two. The site goes live at
   `https://YOUR-USERNAME.github.io/creative-concept-site/`.

## Turn on the quote form (free, Web3Forms)

The quote form sends through Web3Forms, which is free for a few hundred submissions a month.

1. Go to web3forms.com, enter the email where quote requests should go, and copy the access key it emails you.
2. In `index.html`, find `YOUR_WEB3FORMS_ACCESS_KEY` and replace it with that key.
3. Commit the change. Requests now land in that inbox.

The free plan does not take file uploads, so the form tells people to email their artwork after they hear back.

## Use the shop's own domain (optional)

1. In **Settings → Pages → Custom domain**, enter the domain (for example `www.creativeconceptvt.com`) and save.
2. At the domain registrar, add a `CNAME` record for `www` that points to `YOUR-USERNAME.github.io`.
3. Once it connects, tick **Enforce HTTPS**.

## Still to fill in

Search the files for `[` to find these:

- Email address (footer)
- Typical turnaround and reply time ("How it works" and under the form)
- More client names for the "Printed for" bar
