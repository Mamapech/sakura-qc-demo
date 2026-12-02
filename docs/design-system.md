---
name: "Sakura QC Design System"
description: "Crisp white, near-black, and burnt-orange industrial design system for automotive side mirror quality inspection and AI-assisted defect review."
---

## Overview

Sakura QC is an industrial-grade automotive quality control platform built for precision, speed, and unambiguous human-in-the-loop verification. Its visual language pairs stark white workspaces and near-black structural anchors with a high-visibility burnt-orange accent reserved for primary actions, active inspection markers, and critical focus states. The aesthetic is technical, disciplined, and calm—eliminating decorative clutter so QC experts, line users, and executives can scan defect evidence, standards, and forecast trends at a glance.

## Colors

The palette pairs a warm-gray workspace (`#F3F0EC`) and crisp white content cards/tables (`#FFFFFF`) with a near-black (`#171717`) app sidebar and selected header areas for strong structural contrast. Burnt-orange (`#B84710`) highlights primary actions and the active menu item, while pale orange (`#FBE9DC`) marks callouts and selected table rows.

- **Background (`#F3F0EC`) & Surface (`#FFFFFF`):** Warm-gray app canvas with pure white cards and data tables.
- **Near-Black (`#171717`):** High-contrast sidebar navigation and dark split/header anchors.
- **Primary / Accent (`#B84710`) & Pale Orange (`#FBE9DC`):** Burnt-orange for primary buttons and active nav items; pale orange for callouts and selected rows.
- **Semantic Status:** Used strictly for review status, exception states, root cause status, and Pass / Fail outcomes.

```yaml
colors:
  primary: "#B84710"
  on-primary: "#FFFFFF"
  primary-container: "#FBE9DC"
  on-primary-container: "#5B1B00"
  accent: "#B84710"
  on-accent: "#FFFFFF"
  near-black: "#171717"
  on-near-black: "#FFFFFF"
  secondary: "#262626"
  on-secondary: "#FFFFFF"
  secondary-container: "#EAE6E1"
  on-secondary-container: "#171717"
  background: "#F3F0EC"
  on-background: "#171717"
  surface: "#FFFFFF"
  on-surface: "#171717"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#F8F6F3"
  surface-container: "#EDE9E3"
  surface-container-high: "#E2DDD5"
  on-surface-variant: "#52525B"
  outline: "#71717A"
  outline-variant: "#DFDAD2"
  success: "#166534"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  warning: "#9A3412"
  on-warning: "#FFFFFF"
  warning-container: "#FFEDD5"
  on-warning-container: "#7C2D12"
  error: "#B91C1C"
  on-error: "#FFFFFF"
  error-container: "#FEE2E2"
  on-error-container: "#7F1D1D"
  info: "#1E40AF"
  on-info: "#FFFFFF"
  info-container: "#DBEAFE"
  on-info-container: "#1E3A8A"
  inverse-surface: "#171717"
  inverse-on-surface: "#FFFFFF"
```

## Typography

All 10 screens use **Josefin Sans** across every heading, metric, navigation link, button, form field, table, dialog, and chart label:

- **Josefin Sans Bold (700):** Homepage hero headline (`68px`), desktop page titles (`36px`), and key dashboard metrics (`40px`).
- **Josefin Sans SemiBold (600):** Section headings, navigation items, buttons, and table headers.
- **Josefin Sans Regular (400):** Body copy (`15px–16px`), form fields, table rows, and chart labels.
- **Tabular Numerals:** Case IDs, lot numbers, defect counts, percentages, and timestamps use `tabular-nums` (`font-variant-numeric: tabular-nums`) so columns align cleanly.

```yaml
typography:
  display-lg:
    fontFamily: "Josefin Sans"
    fontSize: 68px
    fontWeight: 700
    lineHeight: 74px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Josefin Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  metric-lg:
    fontFamily: "Josefin Sans"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.75px
  metric-lg-mobile:
    fontFamily: "Josefin Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Josefin Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Josefin Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Josefin Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.15px
  headline-sm:
    fontFamily: "Josefin Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Josefin Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Josefin Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Josefin Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Josefin Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Josefin Sans"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

Desktop screens target a `1280px` viewport with a clean `12-column` fluid grid inside a `max-w-7xl` (`1280px`) container and `32px` horizontal page padding. Application screens (`Review Queue`, `Inspection Review`, `Log a Defect`, `Defect History`, `Standards Library`, `Dashboard`, `Trend Forecast`, `Production Feedback`) share a persistent top navigation bar (`64px` height) with consistent brand mark, navigation links, and active role indicator. Spacing follows a strict `4px` / `8px` grid.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 32px
```

## Elevation & Depth

Flat architectural hierarchy using crisp `1px` `outline-variant` (`#E4E4E7`) borders and subtle surface container steps (`#FFFFFF` → `#FAFAFA` → `#F4F4F5`) rather than heavy drop shadows. Only floating overlays, dropdowns, and sticky headers use minimal elevation.

## Shapes

Precision-engineered geometry with restrained corner radii (`8px` default for cards and inputs, `6px` for buttons and badges, `12px` for hero media and large inspection panels, `9999px` for status pills).

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
```

## Motion & Micro-interaction

Fast, mechanical transitions (`100ms` for button/tab state changes, `200ms` for panel/filter updates) using `ease-out`. No decorative looping animations.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone:** Clear, technical, objective, and concise. Avoid marketing fluff or vague status labels.
- **Capitalization:** Title Case for screen names, navigation links, primary buttons, and status badges (`Pending QC Review`, `QC Reviewed`, `Closed`); sentence case for body copy, form helper text, and defect descriptions (`Left side mirror turn signal does not work.`).
- **Domain Consistency:** Always distinguish between the product outcome (`Pass` / `Fail`) and the QC expert's assessment of the AI (`AI Finding Is Correct` / `AI Finding Is Incorrect`). Keep role names `QC Expert`, `User`, and `Chairman` consistent everywhere.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
