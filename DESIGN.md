# Ridgecall design system

Direction: **"Trade signage, calm software."** Ridgecall is for roofers, so headlines borrow the confidence of work-truck lettering and job-site signs (a semi-condensed grotesk), while the product UI stays quiet and dense. Dark mode is **storm night**: a blue-black sky, never neutral grey with glows.

Based on: the existing dashboard tokens and the references studied with the user (hoplite.sh, getfernand.com, a Dribbble "Smart List Rules" shot). Not based on a UXKIN library search; that connector isn't set up.

## Color

| Token | Light | Dark | Role |
|---|---|---|---|
| `--bg` | `#f7f6f3` | `#0b0e13` | Page ground (warm paper / storm night) |
| `--surface` | `#ffffff` | `#12161d` | Cards, product UI |
| `--raised` | `#efede8` | `#181d26` | Bands, sunk areas, chips |
| `--ink` | `#14130f` | `#eef1f5` | Headings and body text |
| `--ink-2` | `#3d3a33` | `#c3cad5` | Secondary text |
| `--mute` | `#6b675e` | `#8a93a3` | Captions (≥ 4.5:1 on bg in both modes) |
| `--line` | `#e3e0d8` | `#232a35` | Borders, dividers |
| `--primary` | `#14130f` | `#eef1f5` | Primary buttons (ink-filled) |
| `--accent` | `#e0552f` | `#ff6a3d` | Tile orange: one highlight per view (booked, key number, ridge line) |
| `--accent-soft` | `#fbe6dd` | `#2a1710` | Accent chips |
| `--storm` | `#3b5bdb` | `#8ea4ff` | Editable rule values, info chips |
| `--ok` | `#15803d` | `#4ade80` | Success, confirmations |
| `--warn` | `#b45309` | `#fbbf24` | Warnings |

Rules: no radial glow blobs, no gradient text, no purple. The accent is a solid color used sparingly; the only gradient is the sky in scenes.

## Typography

- Display: **Archivo** (variable, width 75–100, weight 600–700), sentence case, tracking −0.02em. Headlines only.
- Text: **Geist** 400/500. Mono: **Geist Mono** for times, prices, labels.
- Scale (px / line height): 72/1.0 · 52/1.04 · 36/1.1 · 24/1.25 · 18/1.5 · 16/1.6 (body) · 14/1.5 · 12/1.4 (mono labels).
- Body measure 60–70ch.

## Spacing

8-based: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128. Section padding 96–128 desktop, 64 phone. Content width 1240px with 4vw gutters.

## Shape and depth

Radius: 6 (chips, inputs), 10 (cards, buttons), 16 (bands, product window). One shadow for floating UI (`0 1px 2px` + 1px ring); product window gets a long soft drop. Cards on the page are hairline-bordered, not shadowed. Never put a card inside a card on the page.

## Signature

The **ridge line**: a 30° roof pitch taken from the logo. Used as the hero horizon (rooftops under a sky that turns from day to storm night with the theme), as a pitched underline on the active nav item, and as section dividers. Section labels are mono index numbers (`01 How it works`).

## Components

- Buttons: primary (ink fill), secondary (surface + 1px line), quiet (text + arrow). Height 44, radius 10. Hover: primary lightens 10%, arrow shifts 3px. Focus: 2px accent outline, 2px offset. Disabled: 40% opacity.
- Links: ink, underline on hover, 1px offset 3px.
- Inputs: height 44, radius 10, 1px line, 16px text.
- Cards: surface, 1px line, radius 10, padding 24–28.
- Bento: one grid with mixed tile sizes instead of rows of identical cards.
- Nav: sticky, blurred bg, 64px. Footer: link columns plus a solid large wordmark.

## Imagery and icons

Product UI is the imagery: real Ridgecall screens and HTML mockups, never stock photos. Scenes are CSS skies over an SVG rooftop silhouette (day in light mode, storm night in dark). Icons: 1.7px stroke line icons drawn inline, 16–20px. No emoji.
