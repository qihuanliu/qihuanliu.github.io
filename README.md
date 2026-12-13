# Replica · reference-style portfolio

Static HTML/CSS/JS rebuild of Qihuan Liu's portfolio, following the reference portfolio's layout system and restrained motion (no frameworks, no WebGL, no smooth-scroll libraries).

- Pages: `index.html`, `about.html`, `work/lumos.html`, `work/wanxiang.html`, `work/recruiting.html`
- Styles: `assets/site.css`; scripts: `assets/site.js` (scroll reveals, header state, click-to-enlarge) and `assets/hero-fx.js` (home hero: fits the wordmark to the grid and runs a Canvas 2D strip-displacement effect only while the pointer is on a line; paused off-screen, off under reduced motion)
- Typography: `assets/site.css` defines the shared `--v2-*` editorial roles (Body 15px, Compact 13px). `assets/type-scale.css` loads after page themes and applies those roles to legacy components. Set prose measure on the layout container, not the paragraph. Use `.prose-end` only for short paragraph endings that would otherwise orphan.
- Text colors: primary `#111111` for headings, secondary `#5A5650` at weight 300 for prose and functional text on tinted surfaces, and tertiary `#77726C` for non-critical metadata. Themed accents and reverse text on dark surfaces remain separate.
- Wide case-study intros and summaries may use a `.prose-column` wrapper; asset frames stay square and unbordered, except for the illustrated device and the About collage.
- About: `assets/journey.js` draws the experience route as visitors scroll. The route follows the layout at each size and is fully visible when reduced motion is enabled.
- `../replica-v1/` is the previous version (tag `replica-v1`), kept for comparison on port 5191.
- Images: `assets/img/` holds unblurred crops cut from the original slides (`source/slides`) at native resolution, never upscaled. `assets/video/` holds the Lumos screen recording (3:2, 1950×1300). Recruiting diagrams are native HTML/CSS.
- Lab: Home `#lab` is the entry to `lab.html` (Skills Lab), with detail pages `lab/showcase-video.html` and `lab/ea-design-system.html`. Styles `assets/lab.css`; `assets/lab.js` powers the in-page Skill file viewer, which reads copies under `lab/files/` (the EA skill source lives in `../skills/ea-design-system/`). `assets/video/lab-showcase-sample.mp4` is the first 21 s of the showcase-render sample (text scenes only), transcoded to 960×540.
- Skill covers: `index.html` and `skill.html` share the animated SVG artwork in `assets/skill-covers.js` and `assets/skill-covers.css`. The EA curve morph uses the SVG clock; the component and stepped film timeline use Web Animations. Both pause offscreen or when the tab is hidden. The home cards align their mastheads and signatures on an 8:5 canvas. After changing the artwork, export the reduced-motion SVG from `skill.html` over its solid cover colour (no border or radius) at 1200px and 2400px wide to `assets/img/skill/skill-{ea,video}-cover-{1200,2400}.jpg`. The actual showcase demo stays on `skill/showcase-video.html`.

Preview: `cd replica && python3 -m http.server 5190`
