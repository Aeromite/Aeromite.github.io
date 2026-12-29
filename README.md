# Aeromite

A lightweight, single-page company website for GitHub Pages. It uses semantic HTML, CSS, and a tiny optional JavaScript enhancement; it has no package manager, dependencies, or build step.

## Architecture

```text
Browser
  └── GitHub Pages (static hosting)
        ├── index.html             Page content and metadata
        ├── assets/css/styles.css  Layout, responsive styling, and visual design
        ├── assets/js/main.js      Optional current-year footer enhancement
        └── assets/images/         Favicon and approved site images
```

The browser loads static files directly. There is no server-side code, database, form processing, or build pipeline. The Contact section links to email and social profiles. The Google Fonts import is optional; the page falls back to system sans-serif fonts if the font service is unavailable.

## File structure

```text
.
├── assets/
│   ├── css/
│   │   └── styles.css
│   ├── images/
│   │   └── favicon.svg
│   └── js/
│       └── main.js
├── index.html
├── LICENSE
└── README.md
```

## Branch and review workflow

- `main` is the production branch; a successful GitHub Pages deployment from it updates the live site.
- Make changes on short-lived branches named `feature/<short-description>` (for example, `feature/update-about-copy`).
- Open a pull request into `main`, review the diff and preview the page, then merge after approval.
- Enable branch protection for `main` in repository settings if the team wants required reviews or checks. A separate long-lived staging branch is not needed for this static site.

## Publish with GitHub Pages

To keep publishing under an explicit repository-owner action, configure Pages after reviewing the site:

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select `main` and the `/ (root)` folder, then save.
4. Confirm the published URL in the Pages settings.

This repository is named `Aeromite.github.io`, so its default URL should be `https://aeromite.github.io/`; confirm the account/organization and actual URL in repository Pages settings. If Aeromite has an approved custom domain, the domain owner should provide the hostname and configure its DNS and Pages setting.

## Human-provided content and assets

Replace the marked placeholders in `index.html` and the starter visual identity in `assets/css/styles.css` only with approved information. Before launch, gather:

- Approved logo or wordmark, brand colors, and typography guidelines.
- A concise, factual company description and intended audience.
- Accurate product/service names, descriptions, and claims approved for publication.
- Preferred primary call to action and final navigation/section wording.
- Public contact email and approved social profile URLs.
- Photography or illustrations, including confirmation of rights to publish them.
- Decision on the default `aeromite.github.io` URL or an approved custom domain.
- Any required legal, privacy, accessibility, or other policy content relevant to the business.

The current email address, LinkedIn URL, descriptions, and offering names are placeholders. Replace them before publication. Remove unused offering cards and update the page title and description metadata to match approved copy.

## Local preview

Open `index.html` in a browser to preview the page; no install or build command is required. Check mobile and desktop widths and verify all links and placeholder content before publishing.
