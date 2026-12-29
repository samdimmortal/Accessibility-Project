# Accessibility-Project

**Inclusive by Design**: a static, eight-page showcase of accessible design (WCAG 2.2 AA), UX craft, HMI, medical UX and design systems.

Live site, once GitHub Pages is enabled: https://samdimmortal.github.io/Accessibility-Project/

## Pages

| File | Page |
| --- | --- |
| `index.html` | Accessibility Showcase (home) |
| `ux-ui-senior-craft.html` | UI / UX Senior Craft |
| `hmi-human-factors.html` | HMI & Human Factors |
| `ibm-design-thinking.html` | IBM Design Thinking |
| `design-system-showcase.html` | Design System |
| `medical-ux.html` | Medical UX |
| `ux-interviews-research.html` | Interviews & Flowcharts |
| `skills-toolchain.html` | Skills & Toolchain |

`stitch_accessible_design_showcase/` holds the original design exports and screenshots. The site does not use it.

## Publishing

In the repository, open **Settings → Pages**, set **Source** to *Deploy from a branch*, then choose `main` and `/ (root)`. GitHub needs no build step, because the compiled stylesheet is committed.

## Editing

Text edits need no tooling. If you change Tailwind classes in the HTML, or edit `tailwind.config.js`, rebuild the stylesheet and commit it:

```bash
npm install
npm run build
```
