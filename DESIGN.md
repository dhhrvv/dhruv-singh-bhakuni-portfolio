---
version: alpha
name: Dhruv Singh Bhakuni — Warm Paper × Nocturne Cinema
description: Hybrid editorial portfolio pairing a warm paper magazine canvas (Direction B) with a stark monochrome Nocturne Cinema theater for vertical video Reels (Direction C).
colors:
  bg-paper: "#f6f1e7"
  bg-paper-card: "#efe8da"
  border-paper: "#d8cebc"
  ink-primary: "#141210"
  ink-muted: "#5f584f"
  bg-nocturne: "#09090b"
  bg-nocturne-card: "#121216"
  border-nocturne: "#27272d"
  paper-on-dark: "#fafafa"
  muted-on-dark: "#a1a1aa"
  accent-vermilion: "#e64a19"
  accent-amber: "#d97706"
typography:
  display-hero:
    fontFamily: '"Bricolage Grotesque", "Arial Narrow", system-ui, sans-serif'
    fontSize: "clamp(44px, 7.8vw, 108px)"
    fontWeight: 800
    lineHeight: 0.94
    letterSpacing: "-0.025em"
  display-section:
    fontFamily: '"Bricolage Grotesque", "Arial Narrow", system-ui, sans-serif'
    fontSize: "clamp(34px, 5.4vw, 74px)"
    fontWeight: 800
    lineHeight: 0.96
    letterSpacing: "-0.025em"
  body-default:
    fontFamily: '"Instrument Sans", system-ui, sans-serif'
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.55
  mono-label:
    fontFamily: '"JetBrains Mono", ui-monospace, monospace'
    fontSize: "12px"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "0.08em"
rounded:
  card: "16px"
  panel: "20px"
  pill: "99px"
spacing:
  section-y: "96px"
  container-max: "1180px"
  grid-gap: "18px"
components:
  button-primary:
    backgroundColor: "{colors.ink-primary}"
    textColor: "{colors.bg-paper}"
    rounded: "{rounded.pill}"
    padding: "12px 22px"
  button-primary-hover:
    backgroundColor: "{colors.accent-vermilion}"
    textColor: "{colors.paper-on-dark}"
---

## Overview

- **Subject:** Personal portfolio for **Dhruv Singh Bhakuni**, Social Media & Content Manager in Jaipur.
- **Point of View:** *Warm Paper × Nocturne Cinema* (combining **Direction B** and **Direction C**). Editorial sections (Hero, Numbers, Selected Work, Craft, Journey, Contact) sit on a crisp warm paper canvas (`#f6f1e7`) with `#141210` ink and `#e64a19` vermilion accents. Media showcase sections (`#reels` and `#vistora`) drop into a stark `#09090b` Nocturne Cinema band with zero decorative glow so vertical `9:16` videos and dark Insights dashboards command full attention.

## Colors

- **Paper Surface (Editorial):** `#f6f1e7` canvas, `#efe8da` cards, `#d8cebc` 1px hairlines, `#141210` primary ink, `#5f584f` muted ink, `#e64a19` vermilion accent.
- **Nocturne Surface (Cinema & Dashboards):** `#09090b` canvas, `#121216` cards, `#27272d` 1px hairlines, `#fafafa` primary text, `#a1a1aa` muted text.
- **Contrast:** Every text/surface pair meets WCAG AA (`>= 4.5:1`).

## Typography

- **Display:** `Bricolage Grotesque` (700–800, condensed `80%`) for tight, magazine-grade headlines.
- **Body:** `Instrument Sans` (`17px`, `1.55` line-height) for effortless reading.
- **Data:** `JetBrains Mono` with `font-variant-numeric: tabular-nums` for all metrics, deltas, and timeline ticks.

## Layout & Elevation

- **Zero Decorative Glow:** No blurred ambient blobs or floating rotated sticker chips. Depth comes from crisp 1px hairlines and deliberate Paper ↔ Nocturne surface transitions.
- **Architectural Radii:** `16px` cards, `20px` panels, `99px` pill controls, and `9:16` vertical video frames.

## Motion

- Restrained `150ms–250ms` border/color transitions, subtle `-3px` card hover lift, SVG line draw on scroll, and full `prefers-reduced-motion` support.
