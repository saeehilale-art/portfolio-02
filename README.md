# Northstar Academic Leadership Portfolio

A responsive, editorial-style leadership profile website for a fictional educational institute and fictional leader.

> **Demonstration notice:** Dr. Mira Sen and Northstar Institute of Learning are fictional. The experience, career history, qualifications, institutional achievements, and contact details are illustrative content created for this demonstration. The email address is a placeholder and should be replaced before use.

## Project contents

```text
northstar-leadership-portfolio/
├── index.html
├── style.css
├── script.js
├── README.md
└── assets/
    └── leader-portrait.svg
```

## Run locally

Open `index.html` in a modern web browser. No build step, package manager, or framework is required. The site uses relative asset paths and is suitable for GitHub Pages.

The page loads Playfair Display and DM Sans from Google Fonts when an internet connection is available. System font fallbacks are included.

## Publish with GitHub Pages

1. Download and extract `Northstar_Academic_Leadership_Portfolio.zip`.
2. Open the extracted `northstar-leadership-portfolio` folder.
3. Create a new GitHub repository, or open the repository where the site should live.
4. Upload **the contents of the extracted folder** into the repository root. The `index.html` file must be at the root, with `style.css`, `script.js`, `README.md`, and the `assets` folder alongside it. Do not upload only the outer project folder as a nested directory.
5. Commit the uploaded files to the `main` branch.
6. In the repository, open **Settings → Pages**.
7. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
8. Select **main** as the branch and **/(root)** as the folder, then select **Save**.
9. Wait for the Pages deployment to finish. The published URL will appear in the Pages settings panel.

## Customization notes

- Replace the placeholder email address in `index.html` before using the contact link for real enquiries.
- Update the fictional biography and other demonstration content if adapting the layout for another profile.
- The footer credit reads **Designed by Incubation Center, DYPCOEI** and is intentionally linked to the official Incubation Center website: https://dypcoeiincubationcentre.com/
- The Back to Top control appears after scrolling and returns smoothly to the page top.
- Mobile navigation is keyboard accessible and closes when a section link is selected or Escape is pressed.

## Accessibility and implementation

- Semantic HTML landmarks and heading hierarchy.
- Skip-to-content link, accessible menu state, descriptive image alternative text, and visible keyboard focus.
- Reduced-motion preference support.
- Vanilla HTML, CSS, and JavaScript; no framework or build tooling.
