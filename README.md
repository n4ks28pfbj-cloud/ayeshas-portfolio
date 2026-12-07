# Ayesha Motiwala · Portfolio (The Fig Department)

Hand-coded static site. **Built so far:** Hero → About → Contents → **Project 1 (Eyes Don't Lie)**, **Project 2 (Matcha & Co)**, **Project 3 (Inside My Feelings Lab)**, **Project 4 (Greatest Show on Type, typography)** and **Contact**.
The PS5 / Play Without Limits project is not on the site.

## Run it in VS Code
1. Unzip, then `File → Open Folder…` and pick the `portfolio` folder.
2. Install the **Live Server** extension (Ritwick Dey). Right-click `index.html` → **Open with Live Server**.
   (Double-clicking `index.html` also works.)
3. Add your fonts (see below), refresh.

## Fonts
Put these in `/fonts` (names must match, or edit `css/fonts.css`):
`AmericanScribe.woff2`, `Seasons-Regular.woff2`, `Seasons-Bold.woff2` (.otf/.ttf also work).
Without them you'll see fallback fonts (Times/Georgia-looking), which is normal.
Inter, Bebas Neue, Courier Prime, Modak, Baloo 2 and Pacifico load from Google Fonts (needs internet). The last five only appear in project type specimens. Casey Bold (Project 2) isn't on Google Fonts: put `CaseyBold.woff2/.otf` in `/fonts`, otherwise Pacifico stands in.
Check licences allow web use before publishing.

## Folder map
```
index.html          all sections, in order: #hero #about #contents #project-1
css/fonts.css       @font-face for American Scribe + Seasons
css/styles.css      all styling, numbered sections 1–9 (tokens at the top)
js/main.js          scroll fade-in + active nav tab (tiny)
assets/             images (optimised, ~3 MB total)
fonts/              YOUR font files go here
```
## Where things are
- Colours / fonts / spacing: top of `css/styles.css` (`:root`).
- Animations: section 8 of `styles.css`. Add class `sway` (loose sway), `wobble` (hover wiggle) or `reveal` (fade in on scroll) to any element. Honours "reduce motion".
- Template for every project page (copy Project 1 for the next ones): cover → facts → brief → process → colour & type → showcase → next.
- Text levels: eyebrow = American Scribe, title = Seasons Bold, category = Inter caps, brief/body = Inter.

## Upload to GitHub (Pages)
```
cd portfolio
git init
git add .
git commit -m "Portfolio: hero to project 1"
git branch -M main
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main
```
Then on GitHub: repo → Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)`. Live in ~1 min at `https://<you>.github.io/<repo>/`.
All paths are relative, so it works from a repo subfolder.

## How the files link (index.html is the hub)
```html
<link rel="stylesheet" href="css/fonts.css">   <!-- in <head> -->
<link rel="stylesheet" href="css/styles.css">  <!-- in <head> -->
<script src="js/main.js"></script>            <!-- just before </body> -->
```
Paths are relative to index.html. `../` inside a CSS file means "go up out of /css".

## Known things to fix (in the design, not the code)
- Project 4's brief text in the SVG was copied from Project 3 (children's book). I wrote a DRAFT in index.html (comment marks it); replace with your own.
- Contact: the LinkedIn card used the Pinterest link in the design. It points to linkedin.com for now; paste your profile URL (see TODO comment in index.html).
- Project 4 palette hexes in the design look mistyped (#D9A32, #1F6E7, #D2402). I used the colours sampled from the artwork: #D9A32E #1F6E78 #D33716 #1B1A1F #F1E3C3.
- Contents board: the 4th polaroid is now Greatest Show on Type (replaces PS5).
- Poster 3 reads "EYES DON TLIE" (apostrophe missing); poster 1 "DON'TLIE" spacing. Fix in Illustrator, re-export `assets/p1-posters.webp` and `p1-cylinder.png`.
- Page 2 heading says "Soft skills" but shows software icons: I kept your wording; "Tools" is probably what you mean (`index.html`, `.about__skills`).
- Contents board order follows project numbers (Eyes, Matcha, Feelings Lab, PS5); your design had Feelings Lab and Matcha the other way round.
- Project 3 brief ended mid-sentence ("brain chemicals,"): I closed it with a full stop. Edit in index.html if you want more.
- Process image order is my best guess; reorder the `<li>` items in `#project-1`.
- Nav tabs (About / Work / Project 1) and the Writer/Poet pills are placeholders; Writer and Poet link to Contents until those pages exist.
- Hero "Portfolio" title is a traced raster (recoloured to your maroon). For crisp sharpness export it from Illustrator as SVG and swap `assets/hero-title.png`.

## HANDOFF PROMPT for Codex / a friend's Claude
> This is a static portfolio site (HTML + css/styles.css + js/main.js, no build step). Hero, About, Contents and Project 1 are done. Continue with any further project by copying a `#project-N` section structure and its CSS block (section 7 of styles.css), swapping `--p1-bg`-style colours per project. Keep fonts: American Scribe (script eyebrows only), Seasons Regular/Bold (titles), Inter (body). Keep animations minimal (sway/wobble/reveal classes, respect prefers-reduced-motion). Do not add frameworks. Images go in /assets as webp/png under ~300 KB each; use loading="lazy" below the fold.
> Projects 1–3 are done (sections #project-1/2/3; each has its own colour theme via --pj-bg / --pj-text in styles.css section 7). Projects 1–4 and Contact are done. Optional next: bookshelf/quotes section, fig-tree quote cards, PS5 campaign page.
