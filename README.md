# Zainab Osman Portfolio

A responsive, accessible, single-page portfolio for Zainab Osman, an Information Technology student and aspiring backend engineer. The site is built with semantic HTML, CSS, and vanilla JavaScript; there is no package manager, framework, or build step.

## Technologies

- HTML5 and semantic landmarks
- CSS, responsive layouts, and print styles
- Vanilla JavaScript for theme, mobile navigation, project filters, scroll reveals, and contact form validation
- Google Fonts (DM Sans, Manrope, DM Mono), with local system fallbacks

## Files

```text
.
├── index.html             Portfolio page, styles, content, and interactions
├── style.css              External styles for the page and GitHub repository panel
├── public/
│   └── assets/
│       ├── Zainab_Osman_CV.pdf   Downloadable CV
│       └── zainab-osman-photo.jpeg  Profile photograph
├── favicon.svg            ZO browser icon
└── README.md              Project notes and update guide
```

## Run locally

No installation is required. Open `index.html` in a browser. For a local web server, run one of these from this folder:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000`. VS Code's Live Server extension is another option.

## Personalize the portfolio

Open `index.html` and search for the relevant section IDs (`about`, `skills`, `projects`, `education`, `exploring`, and `contact`). Zainab's supplied email, GitHub, LinkedIn, and institution are already configured. Qualification and study dates remain unspecified and are not invented.

The contact section links to `mailto:osmanzainab467@gmail.com`, `https://github.com/Jummai-467`, and Zainab's LinkedIn profile. Review the details before publishing if any should remain private.

### Add a project

Copy one `<article class="project-card" ...>` inside `#project-list`. Set `data-category` to one or more of `python`, `oop`, or `security` (space-separated), update its title, description, status, and technology labels, and add a real repository/demo URL when available. The filter buttons already handle these categories. Until a URL exists, keep the repository label as plain text rather than linking to a fake destination.

### Configure contact form delivery

The included form validates required fields and input formats in the browser. It intentionally does **not** send or store messages. To enable delivery, connect it to a real HTTPS form provider or your own server endpoint. Update the form submit handler near the bottom of `index.html` to send the validated values to that endpoint, handle its success and failure responses, and show feedback only after a real response. Configure server-side validation, abuse protection, and privacy handling as well; never put service secrets in frontend JavaScript. Until this setup is done, the page explicitly tells visitors that their message has not been sent.

### Update your CV

The supplied CV is available at `public/assets/Zainab_Osman_CV.pdf`. Both **Download CV** buttons point to that file. Replace it with your updated PDF at the same path to change the downloadable CV.

### Add your profile photograph

The profile photograph is stored at `public/assets/zainab-osman-photo.jpeg` and displayed in the hero section. To use a different image, replace that file and keep the `src` in `index.html` in sync. JPG, PNG, and WebP work. Keep the descriptive `alt` text accurate.

### GitHub repositories

The projects you listed remain clearly labeled as practice or academic exploration and are not linked to invented repositories. A small client-side request fetches owned, non-fork public repositories from the GitHub users API and renders only what that API returns. At the time this was updated, the API returned an empty list for `Jummai-467`; the page shows an empty state and links to the profile. The API request requires an internet connection and may be limited by GitHub rate limits.

## Deploy

This is a static site: publish the folder with GitHub Pages, Netlify, Cloudflare Pages, or another static host. Upload `index.html`, `style.css`, `favicon.svg`, and the `public/assets/` directory so relative links work. Add the real CV PDF before publishing if you want its download to work. Connect a configured form endpoint before advertising the contact form as a way to send messages. Google Fonts and the GitHub API require an internet connection; system font fallbacks are provided.
