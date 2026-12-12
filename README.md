# Retro Console Personal Website

A responsive personal website built with plain HTML, CSS and JavaScript.

## What's included
- A continuously animated, original Pac-Man-style maze backdrop in landscape orientation.
- An automatically running Tetris-style backdrop in portrait orientation.
- Translucent glass-style content panels layered over the game backgrounds.
- Inline SVG social icons for GitHub, Instagram and LinkedIn.
- A five-sided rotating artwork display in the hero section.
- The locally hosted W95FA font files supplied in `fonts/w95fa/`.

The background games are original canvas animations made for this site; they do not load or reproduce official game ROMs, footage, or copyrighted game assets.

## Add your five artwork files
Create/use the `images` folder in the site root and add five images or GIFs with these exact names:

- `images/globe-1.gif`
- `images/globe-2.gif`
- `images/globe-3.gif`
- `images/globe-4.gif`
- `images/globe-5.gif`

The carousel rotates slowly through all five faces. If you prefer still images, you can use `.jpg` or `.png`, but update the matching `src` filename in `index.html`.

## Font
The body font is loaded locally from:
`fonts/w95fa/w95f.woff2`

The `.woff` file is included as a fallback. Keep the `fonts/w95fa/` folder structure intact when publishing.

## Files
- `index.html` — content, links and artwork slots
- `style.css` — layout, translucent panels, font and responsive styling
- `script.js` — canvas arcade backgrounds and small interactions
- `fonts/w95fa/` — locally hosted font files

## Preview
Open `index.html` in a browser, or use VS Code Live Server while editing.

## Publish with GitHub Pages
1. Upload the contents of this folder to the repository root.
2. Open **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site will publish at your GitHub Pages address.

## Customise
- Update your profile details and project descriptions in `index.html`.
- Update social URLs in the `#links` section.
- Add your five images/GIFs using the filenames above.
- Keep the `fonts/w95fa/` folder intact so the local font loads correctly.
