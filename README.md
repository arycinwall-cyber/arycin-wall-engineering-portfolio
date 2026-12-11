# Arycin Wall — Mechanical Engineering E-Portfolio

Plain HTML/CSS/JS. No build step, no dependencies. Works on GitHub Pages as-is.

## Pages
index.html · about.html · resume.html · projects.html · contact.html

## Folders
- `images/profile/` — headshot
- `images/waste-oil-generator/` — Project 1 (+ solar array photos)
- `images/3d-printing/` — Project 2
- `images/boat-attachment/` — Project 3
- `documents/resume.pdf` — resume (embedded on resume.html and downloadable)

## Replacing a placeholder
Every gray dashed box shows the exact file path it expects, e.g. `images/3d-printing/cad-model.jpg`.
1. Save your photo at that path (same name, `.jpg`).
2. In the HTML, find the `<figure class="ph">…</figure>` block containing that path and replace it with:
   ```html
   <figure class="fig"><img src="images/3d-printing/cad-model.jpg" alt="Describe the image" loading="lazy">
   <figcaption>Your caption.</figcaption></figure>
   ```
Keep photos around 1600 px wide and under ~500 KB so pages load fast.

## Updating the resume
Replace `documents/resume.pdf` with the new file (keep the name).

## Run locally
Double-click `index.html`, or from this folder run `python3 -m http.server 8000` and open http://localhost:8000
(the local server is better for the embedded PDF).
