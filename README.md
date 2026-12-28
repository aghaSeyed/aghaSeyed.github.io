# Mehdi Setayande — Personal Website

A single-page personal portfolio and resume for Mehdi Setayande, built with plain HTML, CSS, and lightweight JavaScript. It is designed to deploy directly on GitHub Pages from the `main` branch root.

## Structure

```text
.
├── index.html
├── robots.txt
├── README.md
└── assets
    ├── css/styles.css
    ├── js/main.js
    ├── favicon.svg
    ├── og-image.png
    └── Mehdi_Setayande_Resume.pdf
```

No build step, backend, database, or third-party runtime dependency is required.

## Local preview

Open `index.html` in a browser, or run a local static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Customizing personal information

Edit `index.html`:

- **Name and title:** hero section, `<title>`, meta descriptions, Open Graph tags, and JSON-LD.
- **Introduction and About:** the hero lede and `#about` section.
- **Contact links:** `mailto:` links, GitHub, LinkedIn, Medium, and the contact section.
- **Location:** the hero eyebrow and JSON-LD address.
- **Canonical and Open Graph URLs:** update `https://aghaseyed.github.io/` if you use a custom domain or a project-page URL.
- **CV:** replace `assets/Mehdi_Setayande_Resume.pdf`. The current file is the resume supplied for this site and may not include every recent update.
- **Social preview image:** replace `assets/og-image.png` with a 1200 × 630 PNG if you change the hero text or branding.

The current email, GitHub, LinkedIn, and article details were taken from the supplied CV and verified public profile data. The Medium profile URL is `https://medium.com/@so.many.tried`; adjust it if needed. Phone number was intentionally omitted from the public page.

## Adding experience

In `index.html`, find the `<ol class="timeline">` block in the Experience section. Copy the existing `<li class="timeline-item">` block and update:

- `.period` and `.location`
- the role in `<h3>`
- `.company`
- the `.detail-list` bullets

Keep entries newest first. Education entries use the same pattern in `.education-list`.

## Adding a new open-source contribution

In `index.html`, find `#open-source` and copy one `<article class="contribution">` block. Update:

- repository label `.contribution-repo`
- title and links for the repository and pull request
- `Problem`, `Approach`, `Impact`, and `Status` inside `.contribution-details`

Only add performance impact numbers when they were measured and can be reproduced. Keep links to public pull requests or commits.

## Adding a technical article

In `index.html`, find `#writing` and copy the `<article class="writing-item">` block. Update:

- publication and reading metadata in `.writing-meta`
- the article title and URL
- the article link label

Add new articles at the top of `.writing-list`.

## Deploying to GitHub Pages

1. Create a GitHub repository named `aghaSeyed.github.io` (or use another repository name if you prefer a project site).
2. Push this directory to the `main` branch of the repository:

   ```bash
   git add .
   git commit -m "Add personal website"
   git branch -M main
   git remote add origin git@github.com:aghaSeyed/aghaSeyed.github.io.git
   git push -u origin main
   ```

3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/ (root)**, then save.

For a user site repository named `aghaSeyed.github.io`, the site will be available at:

```text
https://aghaseyed.github.io/
```

If you use a project repository instead, update the canonical URL and Open Graph URLs in `index.html` to include the repository path.

## Configuring a custom domain

1. In **Settings → Pages → Custom domain**, enter your domain and save.
2. Add the DNS records requested by GitHub:
   - `CNAME` record for `www` pointing to `aghaSeyed.github.io`
   - `A`/`AAAA` records for the apex domain if required by your DNS provider
3. GitHub creates a `CNAME` file in the repository root. Keep it committed.
4. Enable **Enforce HTTPS** once the certificate is ready.

Also update the canonical URL, Open Graph URLs, and `robots.txt` if you move to a custom domain.
