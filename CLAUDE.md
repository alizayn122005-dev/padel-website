# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Vanilla HTML/CSS/JS website for an accessible, startup **Padel Court in Pakistan**.
No build tools, no framework, no dependencies — pure HTML/CSS/JS in `index.html`.
Focus is on high energy, ease of booking, and simple e-commerce for gear.

## Running Locally

```bash
python -m http.server 3000
# Open http://localhost:3000
```

## Architecture

Everything lives in `index.html` in three sequential blocks:

1. **`<style>`** — All CSS. Tokens at the top in `:root`. DO NOT ADD INLINE STYLES.
2. **HTML body** — Sections: Nav → Hero (Action image) → Marquee → Courts → Booking (PKR) → Shop → CTA → Footer.
3. **`<script>`** (bottom of body) — Vanilla JS only. Scroll reveals, booking interactions, bouncing animations.

## Design System

Defined in `:root`. **Strict Light Theme Rules:**
- `--bg` / `--surface`: White (`#ffffff`) or light extremely pale greys (`#f8f9fa`) only. No dark themes.
- `--accent`: Bold Electric Blue (`#1a6fff`) for major structural accents.
- `--accent-score`: Optic Neon Yellow (`#ccff00`) for high-energy buttons, badges, "Add to Cart", and highlights.
- `--text-1/2/3`: Dark greys and blacks for maximum readability against white backgrounds.
- `--font-display`: Cabinet Grotesk (Fontshare). Use italics and heavy weights (800/900) for kinetic sporty movement.
- `--font-body`: Outfit (Google Fonts).

**Core Vibe Priorities:**
- Vibe is startup, fast-paced, accessible. NOT an elitist European luxury lounge. 
- Use *bouncy* and *springy* hover states and entrance animations (`--ease-spring`).
- Use action-heavy imagery (people hitting paddle balls) or equipment.
- No noise/grain. The white background must look clean and blindingly bright like an outdoor court.

## Key Content Specs
- **Target Audience:** Casual & upcoming players in Pakistan starting Padel.
- **Pricing:** Pakistani Rupees (PKR) only for Court Bookings and the Pro Shop.
- **Tone:** Accessible but high-energy. "Grab a racket, hit the court."
- **Shop Elements:** Must feature products (Rackets, Balls) with "Add to Cart" or "Buy Now" clearly visible.
- **Booking Flow:** Simplified interface to pick a time slot.
