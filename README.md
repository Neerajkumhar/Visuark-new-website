# Visuark — Digital Agency Website

Official website of **Visuark Digital Agency** (Jodhpur, Rajasthan) — web development,
graphic design, video editing and UI/UX design.

The site is `index.html` (markup, CSS and JavaScript) plus `assets-1.js` …
`assets-4.js`, which hold the site's images as data URIs in chunks (split so each
file stays small enough to push to GitHub). `index.html` loads those chunk files
with relative `<script src="assets-N.js">` tags, so **keep all of them in the same
folder as `index.html`** — moving `index.html` on its own will break the images.
Hash-based routing serves its pages (Services, Industries, Pricing, Case Studies,
Blog, About, Team, Contact, and more). No build step and no dependencies to install.

## Open locally / in VS Code

1. Clone this repository:
   ```bash
   git clone https://github.com/Neerajkumhar/Visuark-new-website.git
   ```
2. Open the cloned folder in VS Code (**File → Open Folder…**).
3. Preview it either way:
   - Simply open `index.html` in your browser (the `assets-*.js` files next to it
     load automatically), or
   - Use the **Live Server** extension in VS Code: right-click `index.html` →
     **Open with Live Server**.

## Deploy on Vercel

This is a static site — no framework, no build command.

1. In Vercel, **Add New → Project** and import this GitHub repository.
2. Framework Preset: **Other**.
3. Build Command: *(leave empty)* · Output Directory: *(leave empty / root)*.
4. Deploy. Every push to the main branch redeploys automatically.

`vercel.json` in this repo only enables clean URLs; nothing else is required.
