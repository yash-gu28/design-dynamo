---
name: "Aravalli Digital"
description: "Editorial-meets-engineering design system for Design Dynamo, pairing Royal Indigo and Fraunces serif warmth with crisp Inter UI and JetBrains Mono metrics."
---

## Overview

**Aravalli Digital** is the design system for **Design Dynamo**, a web design, full-stack engineering, and AI agents agency based in C-Scheme, Jaipur. It balances warm Rajasthani editorial craft with high-converting digital precision. Light surfaces (`#FAF8FF`) give breathing room for portfolio photography and serif headlines, while deep Royal Indigo (`#00236F`) anchors trust, primary actions, and conversion moments. A dedicated dark mode (`#121318`) with luminous indigo (`#B6C4FF`) provides low-glare reading parity.

## Colors

The palette pairs **Royal Indigo** (`#00236F`, hover `#1E3A8A`) as the primary brand accent with **WhatsApp Emerald** (`#15803D`) reserved strictly for direct WhatsApp messaging and instant-connect actions. Neutral surfaces step cleanly from `#FAF8FF` in light mode and `#121318` in dark mode without pure black or stark gray.

- **Primary (Royal Indigo):** Commands primary CTAs, active filter states, and focal brand moments (`#00236F` light / `#B6C4FF` dark).
- **WhatsApp Emerald:** Reserved exclusively for WhatsApp CTAs and floating quick-connect actions (`#15803D`).
- **Tonal Surfaces:** Stacked `surface-container-lowest` through `surface-container-high` tiers separate sections and cards without heavy borders.

```yaml
colors:
  royal-indigo: "#00236F"
  royal-indigo-hover: "#1E3A8A"
  whatsapp-emerald: "#15803D"
  on-whatsapp-emerald: "#FFFFFF"
  light:
    primary: "#00236F"
    on-primary: "#FFFFFF"
    primary-container: "#DCE1FF"
    on-primary-container: "#00164E"
    secondary: "#15803D"
    on-secondary: "#FFFFFF"
    secondary-container: "#C5FFCA"
    on-secondary-container: "#00210A"
    tertiary: "#7B2E18"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FFDBD1"
    on-tertiary-container: "#3B0900"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#410002"
    background: "#FAF8FF"
    on-background: "#1A1B20"
    surface: "#FAF8FF"
    surface-dim: "#DAD9E0"
    surface-bright: "#FAF8FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F4F3FA"
    surface-container: "#EEEDF4"
    surface-container-high: "#E9E7EE"
    surface-container-highest: "#E3E1E9"
    on-surface: "#1A1B20"
    surface-variant: "#E1E1EF"
    on-surface-variant: "#444651"
    outline: "#757682"
    outline-variant: "#C5C5D3"
    inverse-surface: "#2F3036"
    inverse-on-surface: "#F1F0F7"
    inverse-primary: "#B6C4FF"
  dark:
    primary: "#B6C4FF"
    on-primary: "#0A2A75"
    primary-container: "#00236F"
    on-primary-container: "#DCE1FF"
    secondary: "#79DB8D"
    on-secondary: "#003916"
    secondary-container: "#005323"
    on-secondary-container: "#C5FFCA"
    tertiary: "#FFB5A1"
    on-tertiary: "#5D1804"
    tertiary-container: "#551201"
    on-tertiary-container: "#FFDBD1"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#121318"
    on-background: "#E3E1E9"
    surface: "#121318"
    surface-dim: "#121318"
    surface-bright: "#38393E"
    surface-container-lowest: "#0D0E13"
    surface-container-low: "#1A1B20"
    surface-container: "#1E1F25"
    surface-container-high: "#292A2F"
    surface-container-highest: "#34343A"
    on-surface: "#E3E1E9"
    surface-variant: "#444651"
    on-surface-variant: "#C5C5D3"
    outline: "#8F909C"
    outline-variant: "#444651"
    inverse-surface: "#E3E1E9"
    inverse-on-surface: "#2F3036"
    inverse-primary: "#00236F"
```

## Typography

**Fraunces** leads display and section headings with warm editorial authority, **Inter** powers all UI controls, navigation, and body copy for crisp legibility on mobile and desktop screens, and **JetBrains Mono** anchors proof stats, metrics, and INR pricing figures with `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Fraunces"
    fontSize: 56px
    fontWeight: 600
    lineHeight: 62px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Fraunces"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Fraunces"
    fontSize: 38px
    fontWeight: 600
    lineHeight: 46px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Fraunces"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Fraunces"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-sm:
    fontFamily: "Fraunces"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.3px
  mono-lg:
    fontFamily: "JetBrains Mono"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  mono-md:
    fontFamily: "JetBrains Mono"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop layouts use a centered **12-column Fixed-Max-Width Grid** (`max-w-7xl`, 1280px) with 24px–32px horizontal gutters and generous vertical section rhythm (`64px`–`96px`). Mobile layouts (~390px) collapse to a **single-column fluid grid** with 16px page margins and generous bottom clearance (`pb-24`) so fixed action bars never obscure content.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 20px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering** (`surface` → `surface-container-low` → `surface-container-lowest`) paired with subtle `1px` `outline-variant` hairlines. Heavy drop shadows are avoided; only floating action bars and sticky headers use a soft ambient shadow for separation.

## Shapes

Cards and framed previews use clean `16px` (`rounded-lg`) corners, while inner badges, form inputs, and secondary buttons use `8px` (`rounded`) to `12px` (`rounded-md`). Filter chips and primary pill CTAs use `9999px` (`rounded-full`).

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are crisp and responsive: hover transitions and theme toggles complete within `150ms`, while mobile drawers and FAQ accordions expand smoothly over `250ms` using `transform` and `opacity` only.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct, grounded, outcome-focused. No agency buzzwords or inflated claims—speak plainly about speed, SEO, bookings, and WhatsApp leads.
- **Capitalisation:** Title Case for headings, navigation, and primary CTAs; Sentence case for body copy, FAQs, and form labels.
- **Numbers & Pricing:** Always display INR pricing (`₹2,499`, `₹9,999`, `₹24,999`) and proof metrics (`45+`, `38+`, `5+`, `100%`) in `JetBrains Mono` with `tabular-nums`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
