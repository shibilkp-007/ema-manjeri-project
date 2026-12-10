---
name: "EMA Manjeri Global Prism"
description: "A luminous, glassmorphic 3D community design system inspired by the multicolor prismatic eye emblem of EMA Manjeri Global."
---

## Overview

EMA Manjeri Global connects expatriates from Manjeri, Kerala around the world while running vital health, medical aid, free medicine, and social welfare programs. The design system balances trustworthy civic warmth with a modern, dimensional 3D glassmorphic aesthetic.

- **Brand Personality:** Welcoming, transparent, community-driven, and forward-looking.
- **Target Audience:** Global Manjerian expatriates (pravasis), families in Kerala, charitable donors, and community volunteers.
- **Design Style:** **Luminous Glassmorphism & Dimensional 3D** — crisp light surfaces layered with translucent frosted-glass cards (`backdrop-blur`), subtle 3D perspective transforms, and vibrant prismatic color accents drawn directly from the EMA Manjeri Global logo.

## Colors

The palette is anchored in the six prismatic hues of the EMA Manjeri Global emblem—cerulean blue, vibrant magenta, warm amber, leaf green, deep violet, and coral—paired with crisp, high-contrast neutral ink and airy light surfaces.

- **Primary (Cerulean Blue):** Represents global connection and trust. Used for primary actions, active navigation, and key links.
- **Secondary (Prismatic Magenta):** Represents community energy and cultural warmth. Used for highlights, event badges, and secondary calls to action.
- **Tertiary (Warm Amber):** Represents charity, hope, and welfare impact. Used for donation highlights and impact metrics.
- **Prism Accents:** Decorative brand tokens (`prism-blue`, `prism-magenta`, `prism-amber`, `prism-green`, `prism-violet`, `prism-coral`) used for 3D visual accents, category tags, and subtle ambient gradients.

```yaml
colors:
  prism-blue: "#2998D8"
  prism-magenta: "#D9388A"
  prism-amber: "#F2A922"
  prism-green: "#7CB342"
  prism-violet: "#5B4B9E"
  prism-coral: "#D95D39"
  success: "#2E7D32"
  on-success: "#FFFFFF"
  warning: "#B26A00"
  on-warning: "#0F0F0F"
  light:
    primary: "#006290"
    on-primary: "#FFFFFF"
    primary-container: "#CAE6FF"
    on-primary-container: "#001E30"
    secondary: "#B4136D"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFD9E4"
    on-secondary-container: "#3E0022"
    tertiary: "#7D5400"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FFDDB0"
    on-tertiary-container: "#281800"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F6F9FF"
    on-background: "#181C20"
    surface: "#F6F9FF"
    surface-dim: "#D7DAE0"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F0F4F9"
    surface-container: "#EBEEF4"
    surface-container-high: "#E5E8EE"
    surface-container-highest: "#DFE3E8"
    on-surface: "#181C20"
    surface-variant: "#DBE3EE"
    on-surface-variant: "#3F4850"
    outline: "#6F7881"
    outline-variant: "#BFC7D1"
    inverse-surface: "#2D3135"
    inverse-on-surface: "#EEF1F6"
    inverse-primary: "#8ECDFF"
  dark:
    primary: "#8ECDFF"
    on-primary: "#00344F"
    primary-container: "#004B70"
    on-primary-container: "#CAE6FF"
    secondary: "#FFB0CD"
    on-secondary: "#640039"
    secondary-container: "#8C0053"
    on-secondary-container: "#FFD9E4"
    tertiary: "#FFBA47"
    on-tertiary: "#442C00"
    tertiary-container: "#614000"
    on-tertiary-container: "#FFDDB0"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#0F1418"
    on-background: "#DFE3E8"
    surface: "#0F1418"
    surface-dim: "#0A0F12"
    surface-bright: "#353A3E"
    surface-container-lowest: "#0A0F12"
    surface-container-low: "#181C20"
    surface-container: "#1C2024"
    surface-container-high: "#262A2F"
    surface-container-highest: "#31353A"
    on-surface: "#DFE3E8"
    surface-variant: "#3F4850"
    on-surface-variant: "#BFC7D1"
    outline: "#89929B"
    outline-variant: "#3F4850"
    inverse-surface: "#DFE3E8"
    inverse-on-surface: "#2D3135"
    inverse-primary: "#006494"
```

## Typography

A crisp geometric display and neo-grotesque pairing ensures modern clarity across desktop and mobile viewports. **Wix Madefor Display** brings geometric authority to headings and impact numbers, while **Instrument Sans** delivers effortless legibility for body copy, directory listings, and navigation. **Spline Sans Mono** is used for member IDs, dates, and tabular metrics.

```yaml
typography:
  display-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 56px
    fontWeight: 800
    lineHeight: 62px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 38px
    letterSpacing: -0.5px
  display-md:
    fontFamily: "Wix Madefor Display"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.75px
  display-md-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.4px
  headline-md:
    fontFamily: "Wix Madefor Display"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.25px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

The layout uses a responsive **12-Column Max-Width Container** (`max-w-7xl`, 1280px) on desktop and a fluid single-column stack on mobile (`<768px`), built on an 8px spacing scale with 4px micro-steps. Generous vertical section spacing (`64px`–`96px`) keeps glassmorphic cards and 3D hero visuals breathing cleanly without clutter.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-md: 48px
  section-lg: 64px
  page-margin: 24px
```

## Elevation & Depth

Depth is achieved through **translucent glassmorphism** and **subtle 3D perspective**:
- **Glass Surfaces:** Floating navigation bars and feature cards use `bg-light-surface-container-lowest/80` with `backdrop-blur-md` and crisp `1px` `border-light-outline-variant/50` borders.
- **Ambient 3D Shadows:** Cards lift on hover using soft, tinted ambient shadows combined with subtle 3D `transform` perspective (`perspective(1000px) rotateX(...) rotateY(...)`) and smooth Z-axis translation.
- **No heavy black borders:** Keep borders hairline and translucent so the prismatic 3D visuals and photography remain the focal point.

## Shapes

Generous, approachable corner radii reinforce the friendly community identity while keeping 3D glass cards modern and crisp.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 16px
  lg: 24px
  xl: 32px
  full: 9999px
```

## Motion & Micro-interaction

Motion is fluid, spring-inspired, and strictly hardware-accelerated (`transform` and `opacity` only). Interactive 3D cards respond smoothly to hover with subtle tilt and lift, while page sections enter with a clean upward fade. All animations respect `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  card-lift:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  surface-enter:
    duration: 380ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
```

## Voice & Content Strategy

- **Tone of Voice:** Warm, inclusive, transparent, and action-oriented. Speak directly to Manjerians worldwide ("Connect with fellow Manjerians", "Support medical aid in Manjeri") without corporate jargon or buzzwords.
- **Capitalisation:** Title Case for navigation items, page titles, and section headings; Sentence case for body copy, descriptions, and form labels.
- **Button Labels:** Clear verb-first actions ("Join EMA Global", "Explore Welfare Programs", "Request Medical Aid", "View Full Directory").
- **Numbers & Dates:** Use `tabular-nums` for member counts, funds raised, and event dates (e.g., `Est. 2003`, `2,400+ Members`, `14 Dec 2026`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
