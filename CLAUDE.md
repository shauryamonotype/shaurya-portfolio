# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Shaurya's personal portfolio website — a single self-contained `index.html` with no build step, no dependencies, and no framework. All HTML, CSS, and JavaScript live in that one file.

## Deploy

```bash
netlify deploy --dir . --prod
```

The site is linked to Netlify site ID `0aea883c-7ec0-4b10-b905-9bf6d7f30c3f` via `.netlify/state.json`. Run the deploy command from the project root after any changes.

**Live URL:** https://shaurya-pm.netlify.app
**GitHub:** https://github.com/shauryamonotype/shaurya-portfolio

## Architecture

Everything is in `index.html` — no modules, no bundler, no external CDN calls.

**Structure of `index.html`:**
- `<style>` block — all CSS, using CSS custom properties (`--bg-primary`, `--accent`, etc.) defined on `:root`
- `<body>` — 8 sections: `#nav`, `#hero`, `#about`, `#skills`, `#misc`, `#experience`, `#contact`, footer
- `<script>` block at end of body — all JS as immediately-invoked functions, one per feature

**Key JS features (each in its own IIFE):**
1. Hero particle emoji background — spawns `.particle` divs via JS
2. Typewriter — cycles role strings in `#typewriter` with a blinking cursor
3. Age + YoE — computed at runtime from DOB `1990-09-28`
4. Fun facts ticker — rotates strings in `#fact-ticker` every 3.2s
5. Scroll-reveal — `IntersectionObserver` adds `.visible` to `.reveal` elements
6. Nav scroll state — adds `.scrolled` to `#nav` after 40px
7. Hamburger — toggles `.open` on `#hamburger` and `#mobile-nav`
8. Back-to-top — `#back-top` fades in after 300px scroll
9. Music tile waveform — click toggles `.playing` on `#waveform` CSS animation
10. Travel tile globe — click cycles 🌍🌎🌏 emojis
11. Cricket easter egg — click on `#cricket-tile` shows `#howzat-popup`
12. Confetti — pure JS canvas animation, called on form submit
13. Contact form — `preventDefault` → confetti + shows `#form-success`
14. Smooth scroll — applied to all `a[href^="#"]` with 80px offset for fixed nav

## Git workflow

```bash
git add index.html
git commit -m "descriptive message"
git push
netlify deploy --dir . --prod
```
