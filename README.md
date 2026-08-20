# Compile Something Alive

A single-page, dependency-free site about why software engineering is worth it.

**Live:** https://dylanmorison.github.io/compile-something-alive/

## What's in it

- Terminal cold-start boot sequence (click to skip)
- Hero headline that decrypts out of glyph noise, beside a self-typing shell session
- An interactive five-state build loop: write -> run -> break -> get it -> ship
- A real stack trace that resolves line-by-line into what the error taught you
- A commit-style heatmap of **your own visits**, with live current/longest streak
  counters, kept in `localStorage` (nothing leaves your browser)
- A deploy button that runs a build log, fills a progress bar, and bursts code glyphs

## Stack

None. One `index.html` -- inline CSS and vanilla JS, no build step, no dependencies.
Type is Archivo + IBM Plex Sans/Mono via Google Fonts; the ambient circuit-trace
background is a `<canvas>` drawn by hand.

Motion is gated behind `prefers-reduced-motion`, the loop nodes are keyboard-operable,
and the file is pure ASCII so it renders correctly under any charset.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000
