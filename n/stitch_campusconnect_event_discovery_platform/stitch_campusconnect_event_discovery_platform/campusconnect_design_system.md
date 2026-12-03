---
name: "CampusConnect — Design System"
description: "A clean, modern light-mode design system for campus event discovery and registration built on an 8px grid with Violet accents."
---

## Overview

CampusConnect is a modern, approachable campus event discovery and registration platform designed for university students. The interface balances academic clarity with vibrant student energy: crisp light-slate surfaces keep event details scannable, while Violet anchors primary actions and Emerald Green and Coral communicate registration status at a glance.

The design style is **Clean Modernist**: generous whitespace, subtle hairline borders instead of heavy drop shadows, clear typographic hierarchy, and an 8px spatial rhythm.

## Colors

The palette pairs a vibrant **Violet** (`#6D5EF8`) primary brand color with a **Light Slate** (`#F8FAFC`) canvas and **Dark Navy** (`#111827`) typography. **Emerald Green** (`#10B981`) and **Coral** (`#F97360`) are reserved strictly for registration confirmation, seat availability, and capacity alerts.

- **Primary (`#6D5EF8`):** Used for primary CTAs, active navigation indicators, and selected filter chips.
- **Background (`#F8FAFC`) & Surface (`#FFFFFF`):** Creates clean separation between the page canvas and elevated event cards.
- **Primary Text (`#111827`) & Secondary Text (`#475569`):** High-contrast Dark Navy for headings and titles; Slate for metadata, dates, and body copy.
- **Success (`#10B981`) & Danger/Warning (`#F97360`):** Semantic status indicators for confirmed registrations, available seats, and full-capacity alerts.

```yaml
colors:
  primary: "#6D5EF8"
  on-primary: "#FFFFFF"
  primary-hover: "#5543DF"
  primary-container: "#F3EEFF"
  on-primary-container: "#2600A1"
  background: "#F8FAFC"
  on-background: "#111827"
  surface: "#FFFFFF"
  on-surface: "#111827"
  surface-subtle: "#F1F5F9"
  on-surface-subtle: "#475569"
  on-surface-variant: "#475569"
  outline: "#E2E8F0"
  outline-strong: "#CBD5E1"
  success: "#10B981"
  on-success: "#054232"
  success-container: "#ECFDF5"
  on-success-container: "#065F46"
  danger: "#F97360"
  on-danger: "#450A0A"
  danger-container: "#FFF1F0"
  on-danger-container: "#9A3412"
  disabled: "#E2E8F0"
  on-disabled: "#5B697E"
```

## Typography

**Mulish** provides friendly, geometric clarity for headings, navigation brand marks, and card titles. **Radio Canada Big** handles body copy, metadata, and form controls with crisp legibility. **Source Code Pro** is reserved for tabular timestamps and email pills where monospace alignment helps scanning.

```yaml
typography:
  display-md:
    fontFamily: "Mulish"
    fontSize: 36px
    fontWeight: 800
    lineHeight: 44px
    letterSpacing: -0.5px
  display-md-mobile:
    fontFamily: "Mulish"
    fontSize: 28px
    fontWeight: 800
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Mulish"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Mulish"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.15px
  title-lg:
    fontFamily: "Mulish"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Mulish"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Radio Canada Big"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Radio Canada Big"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

CampusConnect uses a **Fixed-Max-Width Fluid Grid** (`max-w-7xl`, 1280px) on desktop with a 3-column event grid (`grid-cols-1 md:grid-cols-2 lg:grid-cols-3`) and collapses cleanly to 1 column on mobile. Every spacing value adheres strictly to the **8px grid** (8px, 16px, 24px, 32px), with 4px reserved only for micro-gaps between icons and text.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **tonal surface contrast and crisp 1px hairline borders** (`outline: #E2E8F0`) rather than heavy drop shadows. Cards sit on pure white (`#FFFFFF`) over the Light Slate (`#F8FAFC`) canvas, using subtle hover border transitions (`outline-strong` or `primary`) to signal interactivity.

## Shapes

Corners follow a disciplined two-tier radius system: **12px (`md`)** for event cards, confirmation panels, and banners, and **8px (`DEFAULT`)** for buttons, inputs, and search bars. Pills and category filter chips use **9999px (`full`)**.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp and immediate. Button hovers, chip selections, and card border highlights animate over `150ms` with `ease-out`, affecting only color, border-color, and opacity—never layout geometry.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Clear, encouraging, and student-friendly—direct without academic stiffness or marketing hype.
- **Capitalisation:** Sentence case for headings and descriptions ("Find your next campus experience."); Title Case for proper event names and navigation links ("Explore Events", "My Registrations", "AI Build Night").
- **Button labels:** Action-oriented verb phrases ("View Details →", "Register Now", "Go to My Registrations").
- **Dates & capacity:** Consistent short month formats ("Apr 12, 2025", "12 Nov") and clear seat counts ("8 seats left").

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Searchbar** → `@components/searchbar.html` — `searchbar-standard`, `searchbar-with-suggestions`
