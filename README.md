# Elena Poleacenko – personal site

Static site (HTML + CSS) built from the Figma design, ready for GitHub Pages.

Pages: `index.html` (Home), `about.html`, `skills.html`, `portfolio.html`, `contact.html`.

## Before publishing
- Replace `https://www.linkedin.com/in/your-profile` and `https://github.com/your-username` (search all `.html` files).
- Export your images from Figma (select image → Export → JPG/WebP, 2x) into `images/` using these names:
  `portrait.jpg`, `about.jpg`, `project-1.jpg` … `project-9.jpg` (Home), `skill-1.jpg` … `skill-6.jpg` (Skills).
- In each image slot (`<div class="ph …">`), replace the label text with the `<img …>` shown in the comment inside it.
- Colors are variables at the top of `style.css`.

## Publish on GitHub Pages
1. Create a repo and upload everything in this folder to the root (keep `images/`).
2. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
3. Live in 1–2 min at `https://<username>.github.io/<repo>/`.
