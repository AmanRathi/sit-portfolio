# Sitanshu Tyagi — Portfolio Website

Single-page static portfolio site for Sitanshu Tyagi, SAP Transformation Engineer. Plain HTML/CSS/JS — no build step, no framework.

## Structure

```
/
├── index.html            # Main single-page site (all sections)
├── css/style.css         # All styles — theme tokens at the top of the file
├── js/main.js            # Smooth scroll, mobile nav, form handling, animations
├── assets/
│   ├── images/           # Profile photo, project screenshots
│   └── docs/             # Resume PDF, whitepapers
└── README.md
```

## Before going live — fill in placeholders

Search `index.html` for `PLACEHOLDER` / `[Placeholder]` and replace:

1. **About** — professional summary; add a real photo (`assets/images/profile.jpg`) and swap out the `.about__photo-placeholder` div for an `<img>`.
2. **Experience** — real roles, dates, and achievements at HCL.
3. **Projects** — 3–5 real case studies (industry, challenge, solution, impact, role).
4. **Certifications** — real SAP certifications with years.
5. **Testimonials** — real quotes with names, titles, companies.
6. **Articles** — real article titles/summaries; point "Read More" links at LinkedIn posts or pages in a `/blog/` folder.
7. **Education** — degree, institution, year.
8. **Contact** — real email, LinkedIn URL, and location (appears in the Contact section AND footer links).
9. **Resume** — drop the PDF at `assets/docs/sitanshu-tyagi-resume.pdf` (or remove the download button).

## Contact form setup (Formspree)

1. Sign up free at [formspree.io](https://formspree.io) and create a form pointed at Sitanshu's email.
2. Copy the form ID and replace `YOUR_FORM_ID` in the `<form action="...">` in `index.html`.
3. Until this is done, the form shows a "not configured" message instead of submitting.

## Local preview

Just open `index.html` in a browser, or serve it:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a GitHub repo (e.g., `sitanshu-portfolio`).
2. Push these files to the `main` branch:
   ```sh
   git init
   git add .
   git commit -m "Initial portfolio site"
   git remote add origin git@github.com:<username>/sitanshu-portfolio.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Source: Deploy from a branch → `main` / root**.
4. Site goes live at `https://<username>.github.io/sitanshu-portfolio/`.
5. (Optional) Add a custom domain via a `CNAME` file and DNS settings.

## Customizing the theme

All colors, fonts, radii, and shadows are CSS custom properties at the top of `css/style.css` (`:root` block). Change them there to reskin the whole site.
