# TEW FayezX website

A small static website with the three pages TikTok Developer asks for:

- `index.html` - home page and public Website URL
- `privacy.html` - Privacy Policy URL
- `terms.html` - Terms of Service URL

Everything needed by the site is inside this folder: styles, the app icon, the
favicon and a tiny script that prints the current year. There is no build step,
no external font, no analytics and no tracking.

## Preview locally

Open `index.html` directly in a browser, or serve the folder:

```powershell
python -m http.server 8080
```

Then open <http://localhost:8080>. The local preview is only for checking the
pages; TikTok Developer needs a public HTTPS URL.

## Publish

### Option 1 - GitHub Pages

1. Create a public repository, for example `tew-fayezx`.
2. Upload the **contents** of this `website` folder (not the folder itself).
3. Open the repository settings -> **Pages**.
4. Deploy from branch `main`, folder `/ (root)`.
5. Wait for the deployment, then open the URLs in an incognito window.

No Git installed? Use the GitHub website:

1. Sign in at <https://github.com> and click **New repository**.
2. Name it `tew-fayezx`, choose **Public**, click **Create repository**.
3. Click **uploading an existing file**.
4. Open the `website` folder in File Explorer, select `index.html`,
   `privacy.html`, `terms.html`, `css`, `js`, `assets`, `_headers` and
   `.nojekyll`, then drag them into the upload area.
5. Click **Commit changes**.
6. Open **Settings -> Pages**, set **Source** to *Deploy from a branch*,
   branch `main`, folder `/ (root)`, then **Save**.
7. Wait a minute, then open the URLs in an incognito window.

The site is published at:

```text
https://fayez253.github.io/tew-fayezx/
https://fayez253.github.io/tew-fayezx/privacy.html
https://fayez253.github.io/tew-fayezx/terms.html
```

The repository is <https://github.com/fayez253/tew-fayezx>. If you publish from
another account, replace `fayez253` with your GitHub username.

### Option 2 - Netlify Drop

1. Open <https://app.netlify.com/drop>.
2. Drag this `website` folder onto the page.
3. Rename the site if you want a cleaner URL.
4. Use the generated `https://...netlify.app/...` URLs.

### Option 3 - Cloudflare Pages

1. Create a Pages project with direct upload.
2. Upload the contents of this folder.
3. Use the generated `https://...pages.dev/...` URLs.

## Fill in TikTok Developer

Use the public URLs in the TikTok Developer app:

| Field | URL |
|---|---|
| Website URL | `https://fayez253.github.io/tew-fayezx/` |
| Terms of Service URL | `https://fayez253.github.io/tew-fayezx/terms.html` |
| Privacy Policy URL | `https://fayez253.github.io/tew-fayezx/privacy.html` |

The redirect URI for Login Kit remains:

```text
http://127.0.0.1:*/callback/
```

## Before publishing

- **Contact email is set.** `azefayez13@gmail.com` appears in `index.html`,
  `privacy.html` and `terms.html`. If it changes, update all three files.
- Update the **Last updated** date in `privacy.html` and `terms.html` whenever
  the text changes.
- Open all three pages in an incognito window and check that the CSS, icon and
  navigation links work.
- Do not use `file://`, `localhost`, `127.0.0.1` or a temporary tunnel URL in
  TikTok Developer. Those are not public pages.
- If you use a custom domain, enable HTTPS and update the URLs in the developer
  portal.

## Files

```text
website/
  index.html
  privacy.html
  terms.html
  css/styles.css
  js/site.js
  assets/favicon.ico
  assets/tew-fayezx-icon.png
  _headers
  .nojekyll
  README.md
```

`_headers` adds basic security headers on Netlify and Cloudflare Pages. GitHub
Pages ignores it, which is fine for a static site. `.nojekyll` tells GitHub
Pages to serve the folder as-is.
