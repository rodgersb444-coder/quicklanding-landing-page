Landing Page Prototype — README

Location: this folder contains a simple, demo-ready landing page prototype.

Files
- `index.html` — the page to preview
- `styles.css` — minimal stylesheet
- `case-summary.md` — 1-page outreach case summary

Preview
Open `index.html` in a browser, or use VS Code Live Server extension for quick local hosting.

Customize
- Edit headings and copy directly in `index.html`.
- Replace `logo-placeholder.png` with your logo file (same name) or update the `src` in `index.html`.
- Update the contact email in the `#contact` section (currently `you@example.com`).

Placeholders
-- This prototype uses a simple SVG text logo (`logo.svg` with the word "QuickLanding") and a Formspree contact form with a placeholder form ID.

Formspree setup
- To receive form submissions, create a free Formspree form and replace `your-form-id` in `index.html` form `action` with the ID Formspree gives you (format: `https://formspree.io/f/your-form-id`).

Palette
- This build uses the blue palette (accent `#1F6FEB`). To change colors, edit `--accent` in `styles.css`.

Logo variants
- `logo.svg` — blue palette (accent #1F6FEB)
- `logo-warm.svg` — warm palette (orange #F97316 + charcoal #111827)
- `logo-green.svg` — green palette (teal #10B981 + dark green #065F46)

Export to PNG
- Use an online SVG-to-PNG converter (e.g., CloudConvert, Convertio) or a desktop tool (Figma, Inkscape).
- Set resolution to 240px width and 48px height for the web version.
- For a larger logo, export at 2x (480x96) for sharp display on high-DPI screens.

Notes
- This is an MVP scaffold. I can replace copy, swap colors, add images, or connect a form on request.

Related
- See [[Freelancing — start next build]] for background and objectives.
