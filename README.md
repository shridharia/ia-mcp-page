# IA MCP Landing Page — Starter

A brand-compliant single-page landing page for Impact Analytics MCP, built from the content brief.

## What's in here

```
ia-mcp-page/
├── index.html        ← the page (HTML + CSS + JS in one file)
├── assets/
│   ├── logo.png            ← IA horizontal logo
│   └── logo-square.png     ← IA square mark (used as favicon)
└── README.md
```

## How to open this in VS Code

1. Unzip the folder anywhere on your machine.
2. In VS Code: **File → Open Folder…** and pick `ia-mcp-page`.
3. To preview the page: install the **Live Server** extension (by Ritwick Dey) from the Extensions sidebar, then right-click `index.html` → **Open with Live Server**. The page opens in your browser and auto-reloads when you save.

## How to iterate with the Claude extension in VS Code

A few patterns that work well:

- **Select a section, then ask Claude to change it.** Highlight the hero block in `index.html`, open Claude, and say: "rewrite this hero with a stronger second-line that emphasizes speed." Claude rewrites just that selection.
- **Ask for whole-section additions.** "Add a logos strip between the hero and The Problem section showing Claude, ChatGPT, Copilot, and Cursor." Claude will write the HTML and CSS in-place.
- **Keep brand rules in the prompt.** When you ask Claude to add or change anything visual, paste this short reminder:
  > Stay on the IA palette: Impact Blue #264CD7, Off-White #F4F4F6, Black #1C1B1B. Headings in Spectral (serif). Body in Inter Tight. No em or en dashes. No new colors.
- **Ask Claude to swap fonts or rebalance type.** "Make the H2s smaller on mobile" or "tighten the line-height on the hero lead."
- **Ask for new sections.** "Add a comparison table between IA MCP and a generic CSV export workflow, styled like the rest of the page." Claude will match the existing card and table style.

## What this starter follows from the IA brand guide

- Color palette restricted to Impact Blue, Off-White, Black, plus the gray scale for borders and muted text.
- Spectral Light from Google Fonts as the ABC Otto fallback for headlines. Inter Tight for body.
- Headline hierarchy uses serif italics for accent words (a recurring IA pattern) without ever using em or en dashes.
- Voice is direct and active. Stats are presented matter-of-factly. No superlatives.
- FAQ section uses the full heading "Frequently Asked Questions" per brand rules.
- Subtle grid pattern in the hero and the blue sections, matching the "Primary grid pattern" element from the guide.
- Logo placed in the header and footer at brand-recommended sizing.

## Things you may want to do next

- Replace the placeholder `href="#"` on the two **Read the Docs** and **Talk to Our Team** buttons with real URLs.
- Add a meta OG image and Twitter card image for social sharing.
- If you want to split the file: ask Claude in VS Code to "extract the CSS into `styles.css` and the JS into `app.js`, and link them from index.html."
- Run the page through Lighthouse before shipping. The current build should already score well on accessibility and best practices.

## Brand checklist before you ship

- [ ] Colors match: Impact Blue #264CD7, Off-White #F4F4F6, Black #1C1B1B only.
- [ ] No em dashes or en dashes anywhere in copy.
- [ ] No sentences ending in prepositions.
- [ ] Stats include a source link (you'll want to add these for the 60-70% and 30 min figures before publishing).
- [ ] Meta title and H1 are different and meta title is under 60 characters.
- [ ] Logo placement keeps clear space around it.
