# Aeromite

A responsive, blue-and-white Aeromite company website for GitHub Pages. It uses semantic HTML, CSS, and a tiny optional JavaScript enhancement; it has no package manager, dependencies, or build step.

## Architecture

```text
Browser
  └── GitHub Pages (static hosting)
        ├── index.html             Page content and metadata
        ├── assets/css/styles.css  Layout, responsive styling, and visual design
        ├── assets/js/main.js      Optional current-year footer enhancement
        └── assets/images/         Blue-and-white favicon and approved site images
```

The browser loads static files directly. There is no server-side code, database, form processing, or build pipeline. The Contact section provides an email link and a lazy-loaded Google Maps embed. The map is a third-party service and may set its own cookies or collect request data when loaded.

## Company capabilities on the page

The company objectives are grouped into readable sections rather than reproduced as one long list:

- Research and external materials testing, materials characterisation, experiments, analysis, and prototypes.
- Aerospace, mechanical, materials, systems, and computational engineering consultancy.
- Physical and digital learning centres, academic guidance, technical training, and project assistance.
- Specialist engineering disciplines and tools, including FEA, CFD, CAD, CAE, Abaqus, ANSYS, SOLIDWORKS, CATIA, and MATLAB.
- AI, machine learning, analytics, IT, software, web development, automation, and digital technologies.
- Research collaboration, knowledge resources, publications, courses, events, internships, and industry-oriented programmes.

The site avoids claiming specific test methods, accreditation, or certifications that were not supplied.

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

Before launch, confirm:

- Approved logo or wordmark, brand colors, and typography guidelines.
- The exact materials-testing methods, scope, equipment, and any accreditation or certification that may be accurately stated.
- Whether a full street address should be published; the supplied contact location is Noida, India, and the map pin should be checked.
- Any additional public social profile URLs or a preferred primary call to action.
- Photography or illustrations, including confirmation of rights to publish them.
- Decision on the default `aeromite.github.io` URL or an approved custom domain.
- Any required legal, privacy, accessibility, or other policy content relevant to the business.

The contact email is `info@aeromite.com`; the displayed location is Noida, India. The company description and objectives are based on the information supplied for this site. Review wording for legal and operational accuracy before publication.

## Local preview

Open `index.html` in a browser to preview the page; no install or build command is required. Check mobile and desktop widths and verify all links and placeholder content before publishing.
