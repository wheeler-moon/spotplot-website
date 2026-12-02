# CLAUDE.md

The SpotPlot website, live at https://spotplotapp.com. Plain HTML and CSS, no build step, hosted on GitHub Pages (repo `wheeler-moon/spotplot-website`, public).

**Until launch the public sees only a teaser.** GitHub Pages serves the `teaser` branch (logo, tagline, 1.1.2027; any other address goes back to it), checked out in its own folder at `~/Developer/SpotPlot/spotplot-website-teaser`. The real site lives on `main` and is worked on and previewed locally as usual (`.claude/launch.json` in followspot: `website` on port 8766, `teaser` on 8767); pushing `main` does **not** publish it. To go live (planned mid-December), Wheeler switches Settings → Pages → Branch from `teaser` to `main`.

The owner is a lighting designer, not a professional developer. Explain changes in plain terms.

## Home base

This site is one of several SpotPlot projects. The shared docs live in the desktop app's repo (`~/Developer/SpotPlot/followspot`):

- `docs/README.md`: map of every SpotPlot project and how they connect
- `TODO.md`: the one to-do list (see its Website section)
- `CHANGELOG.md`: every user-visible app change; check it so the manual stays accurate
- `DESIGN.md`: the one design language; `styles.css` here uses the same tokens

## Pages

- `index.html`: home (features, pricing, FAQ, download)
- `manual.html`: the user manual
- `support.html`: support FAQ and contact
- `privacy.html`, `terms.html`: Privacy Policy and Terms of Service. **Drafts written with Claude; must be reviewed by a lawyer before launch** (see followspot TODO.md). Keep them true to the apps: when the license server, Stripe setup, iPad sync or what the apps collect changes, update them. They say what's collected, never how often the license is checked or what happens offline
- `fonts/`: Inter, hosted here (no Google Fonts), declared at the top of `styles.css`
- `motion.js`: the home page's Apple-style motion (entrances on load and on scroll, the growing hero screenshot); hover effects live in `styles.css`. Rules are in DESIGN.md → Motion, and everything stays still with Reduce motion on
- `styles.css`: all styling; `img/`: screenshots from the invented demo show "The Lighthouse" (never real shows)

## Rules

- **The manual and support pages must match the app.** When the desktop or iPad app changes how something works or looks, update these pages (and screenshots if they're now wrong) as part of that change.
- The top bar and footer are repeated in all five pages: change all five.
- Wording follows the marketing message in followspot `TODO.md` → Marketing: friendly, inviting, easy to use, every design element considered.
- Pricing: Standard and Student are shown; Production and Education are "Coming soon" without prices. Buy buttons stay "Coming soon" until Stripe is set up (see README).
- The download link points to the newest GitHub release's `SpotPlot.dmg`, so releases must keep that file name.
- Check pages at desktop and phone widths: nothing should scroll sideways.
