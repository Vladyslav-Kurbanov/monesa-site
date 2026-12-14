# Monesa — mobile landing

Static mobile landing built from the Figma file "Monesa – Redesign" (page "Landings page", frame "Monesa site — Mobile 390").
Plain HTML/CSS/JS, no build step.

## Publish on GitHub Pages
1. Create a repository and upload the contents of this folder (index.html and assets/) to the root.
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site will be live at `https://<user>.github.io/<repo>/`.

## Hero video
`assets/video/hero.mp4` — 792×1116, H.264, no audio, 8 s (stops when everyone looks at camera), framed exactly like the Figma video layer (528×736, −44 px). Loads fully first, plays once and stops on the last frame.

## Structure
- `index.html` — tokens (from Figma variables) → atoms → molecules → organisms (sections), scripts at the end.
- `assets/screens/` — app screens used in the Core features phone carousel.
- `assets/cards/` — How it works step art.
- `assets/img/` — logo, hero poster, operators, contact image.

## Animations
- Core features: the block pins while you scroll; scrolling switches 5 scenes (Accounts, Deposit, Casino, Promotions, Sports). Each scene plays inside a CSS 3D phone: account switch via the Accounts sheet, deposit with typed amount and success toast, scrolling games feed, opening a bonus, scrolling to live odds. When a scene ends and the visitor is idle, the page glides to the next one. Tabs, progress bars and horizontal swipe also switch scenes.
- Background behind the phone: blue/violet glow + gradient in Lighten blend (as in Figma) with animated canvas sparks; paused off-screen.
- How it works: card auto-cycles 4 steps every 4.2 s; dots, swipe and arrow keys.
- What's Inside: tap the card at the back to bring it forward.
- All motion is disabled under `prefers-reduced-motion`.
