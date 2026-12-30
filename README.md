# Anirudh Delhi Care

Static HTML/CSS website for **Anirudh Gahlot**, an independent medical-travel coordinator in Delhi, India (`https://anirudhdelhicare.com`).

No frameworks, build tools, or external dependencies.

## Pages

- `index.html` (`/`) — Main overview, process, fee promise, reference hospitals, scam-awareness guide, about, FAQ, and contact.
- `medical-visa-india.html` (`/medical-visa-india`) — Step-by-step India medical visa guide.
- `privacy.html` (`/privacy`) — Plain-language privacy information.
- `terms.html` (`/terms`) — Short plain-language terms.
- `_redirects` — Netlify 301 redirects from `.html` paths to clean URLs.
- `sitemap.xml` & `robots.txt` — Search engine indexing files.
- `images/anirudh-gahlot.jpg` — Profile photo used in "About me" and temporarily for `og:image`.

## Deployment

Connected to **Netlify** from the `main` branch.

1. Edit files locally and verify links and mobile layout.
2. Commit changes (`git add` / `git commit`).
3. Push to `main` (`git push`) — Netlify automatically deploys the site with no build command and publish directory at the repo root.

## Privacy reminder

Never commit patient data, medical reports, scans, passwords, or `.env` files to this repository.
