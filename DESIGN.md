---
name: SAKOU PRESTIGE Design System
description: Ultra-luxury automotive private showroom design system with Apple Keynote aesthetics and obsidian glassmorphism.
colors:
  primary: "#f5f5f7"
  primary-hover: "#ffffff"
  accent: "#d4af37"
  accent-glow: "rgba(212, 175, 55, 0.25)"
  accent-cyan: "#38bdf8"
  accent-ruby: "#e11d48"
  accent-emerald: "#10b981"
  accent-purple: "#a855f7"
  status-danger: "#ff453a"
  status-danger-bg: "rgba(255, 59, 48, 0.15)"
  status-danger-border: "rgba(255, 59, 48, 0.3)"
  neutral-bg: "#000000"
  neutral-surface: "#0a0a0c"
  neutral-card: "rgba(18, 18, 22, 0.75)"
  text-primary: "#f5f5f7"
  text-muted: "#86868b"
  text-subtle: "#424245"
  border-subtle: "rgba(255, 255, 255, 0.12)"
  border-card: "rgba(255, 255, 255, 0.08)"
typography:
  display:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'SF Pro Display', sans-serif"
    fontSize: "clamp(2.4rem, 5.2vw, 4.2rem)"
    fontWeight: 800
    lineHeight: 1.05
    letterSpacing: "-2px"
  sub-display:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'SF Pro Display', sans-serif"
    fontSize: "2.2rem"
    fontWeight: 800
    lineHeight: 1.1
    letterSpacing: "-1px"
  headline:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'SF Pro Display', sans-serif"
    fontSize: "clamp(1.8rem, 3.5vw, 2.8rem)"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-1px"
  title:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'SF Pro Display', sans-serif"
    fontSize: "1.25rem"
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: "-0.4px"
  metric-number:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'SF Pro Display', sans-serif"
    fontSize: "1.05rem"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.5px"
  body:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'SF Pro Display', sans-serif"
    fontSize: "0.95rem"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "-0.1px"
  caption:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'SF Pro Display', sans-serif"
    fontSize: "0.85rem"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "-0.1px"
  label:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'SF Pro Display', sans-serif"
    fontSize: "0.75rem"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "2px"
  micro-tag:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'SF Pro Display', sans-serif"
    fontSize: "0.65rem"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "1px"
  arabic:
    fontFamily: "Cairo, Inter, sans-serif"
    fontSize: "1rem"
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: "0px"
rounded:
  micro: "3px"
  xs: "4px"
  sm: "6px"
  base: "8px"
  md: "10px"
  lg: "12px"
  card: "14px"
  xl: "16px"
  2xl: "24px"
  pill: "980px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "36px"
  2xl: "64px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral-bg}"
    rounded: "{rounded.pill}"
    padding: "10px 26px"
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
  button-accent:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.neutral-bg}"
    rounded: "{rounded.pill}"
    padding: "12px 24px"
  button-ghost:
    backgroundColor: "rgba(255, 255, 255, 0.08)"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.pill}"
    padding: "6px 14px"
  card-glass:
    backgroundColor: "{colors.neutral-card}"
    rounded: "{rounded.pill}"
    padding: "9px 32px"
  input-vault:
    backgroundColor: "rgba(255, 255, 255, 0.05)"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.md}"
    padding: "12px 16px"
---

# Design System: SAKOU PRESTIGE

## Overview

**Creative North Star: "The Obsidian Vault"**

The SAKOU PRESTIGE visual system embodies architectural luxury, drawing direct inspiration from Apple product keynotes and bespoke automotive ateliers. Deep, pure OLED blacks (`#000000`) provide an infinite canvas where high-resolution automotive imagery commands undivided attention. Layered frosted glass elements (`rgba(18, 18, 22, 0.75)` with 20px blur) hover weightlessly over the background, punctuated by crisp white typography and disciplined, high-value Imperial Gold (`#d4af37`) accents.

The interface is deliberate, tactile, and restrained. Rather than competing with the vehicle assets, the design recedes into an atmosphere of exclusive calm, allowing the engineering precision of the cars, leather textures, and sculpted aerodynamic lines to lead the emotional experience.

**Key Characteristics:**
- Deep OLED black void with infinite depth and zero visual noise.
- Frosted obsidian glass surfaces (`backdrop-filter: saturate(180%) blur(20px)`).
- Strict, high-contrast white & gold hierarchy with Apple-inspired pill geometry (`border-radius: 980px`).
- Fluid cubic-bezier motion (`cubic-bezier(0.16, 1, 0.3, 1)`) emulating precision mechanical hardware.
- Native trilingual typographic harmony across Latin (`Inter`) and Arabic (`Cairo`) scripts.

## Colors

The palette is rooted in ultra-deep tonal contrast, pairing pure blacks with pristine whites and rare Imperial Gold highlights.

### Primary
- **Pure Keynote White** (`#f5f5f7`): Primary text headings, primary action pill backgrounds, and active state indicators.
- **Hover Luminescence** (`#ffffff`): Instant interactive hover state with soft diffuse glow (`0 0 25px rgba(255, 255, 255, 0.25)`).

### Secondary
- **Imperial Gold** (`#d4af37`): High-value currency indicators, VIP tags, dynamic chapter badges, eyebrow accents, and primary reservation buttons.
- **Gold Ambient Glow** (`rgba(212, 175, 55, 0.25)`): Diffuse atmospheric shadow under focused gold elements.

### Neutral
- **OLED Void Black** (`#000000`): Canvas background and full-viewport stage floors.
- **Obsidian Surface** (`#0a0a0c`): Secondary section backgrounds and dark container bases.
- **Frosted Obsidian Glass** (`rgba(18, 18, 22, 0.75)`): Translucent floating spec pods, pricing vault, and modal surfaces.
- **Subtle Muted Gray** (`#86868b`): Secondary labels, body copy, and inactive state text.
- **Deep Muted Charcoal** (`#424245`): Subtle borders, divider rules, and background structural lines.
- **Hairline Luminescence** (`rgba(255, 255, 255, 0.12)`): 1px micro-borders around frosted glass components.

### Named Rules
**The Rarity of Gold Rule.** Imperial Gold (`#d4af37`) is reserved exclusively for high-tier signals, price numbers, eyebrow tags, and final checkout triggers. It never covers more than 5% of any viewport.
**The Pure Black Ground Rule.** Background surfaces never use generic muddy grays; every container derives from `#000000` or frosted glass overlaid directly on `#000000`.

## Typography

**Display Font:** `Inter`, `-apple-system`, `BlinkMacSystemFont`, `'SF Pro Display'`, sans-serif (Arabic: `Cairo`, `Inter`, sans-serif)  
**Body Font:** `Inter`, sans-serif (Arabic: `Cairo`, sans-serif)  
**Label/Mono Font:** `Inter`, 700 weight with uppercase tracking (2px)

**Character:** Clinical modern precision, high legibility at micro scales, and authoritative editorial weight at large display scales.

### Hierarchy
- **Display** (800 weight, `clamp(2.4rem, 5.2vw, 4.2rem)`, line-height 1.05, letter-spacing `-2px`): Section titles, hero vehicle statements.
- **Headline** (700 weight, `clamp(1.8rem, 3.5vw, 2.8rem)`, line-height 1.15, letter-spacing `-1px`): Vehicle model names and major feature blocks.
- **Title** (700 weight, `1.25rem`, line-height 1.3, letter-spacing `-0.4px`): Card headings, cockpit features, and modal group headers.
- **Body** (400 weight, `0.95rem`, line-height 1.5, letter-spacing `-0.1px`): Explanatory copy, vehicle subtitles, and concierge descriptions (max width 60ch).
- **Label** (700 weight, `0.75rem`, line-height 1.2, letter-spacing `2px`, uppercase): Category badges, spec indicators, and eyebrow trackers.

### Named Rules
**The Tight Tracking Rule.** All Latin display typography above 24px must use negative letter-spacing (`-0.5px` to `-2px`) for Apple-style optical density; Arabic typography (`Cairo`) maintains `0px` letter-spacing for organic cursive flow.

## Layout

- **Viewport Stages**: Full-bleed `100vh` sticky stages for sequential vehicle exploration.
- **Max Container Width**: `1280px` for structured grids, with `1.8rem` to `2.4rem` lateral padding.
- **Spatial Rhythm**: Base 8px spatial grid with stepped scales (8px, 16px, 24px, 36px, 64px).
- **Responsive Adaptability**:
  - Desktop (>1024px): Multi-column spec strips, expansive glass navigation, full sticky scrubbing.
  - Tablet (768px - 1023px): Adaptive two-column grids with horizontal category chips.
  - Mobile (<768px): Single-column full-width cards, compact bottom pill actions, and touch-optimized horizontal carousels.

## Elevation & Depth

Depth is established strictly through **optical refraction and tonal layering** rather than heavy drop shadows. Surfaces feel like polished crystal sheets hovering in zero gravity over an OLED plane.

### Shadow Vocabulary
- **Card Ambient** (`box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5)`): Structural lift for floating specification strips and pricing cards.
- **White Hover Glow** (`box-shadow: 0 0 25px rgba(255, 255, 255, 0.25)`): Active interactive hover state on primary white pill buttons.
- **Gold VIP Glow** (`box-shadow: 0 15px 35px rgba(212, 175, 55, 0.25)`): Floating dashboard and WhatsApp instant booking actions.
- **Floating Button Lift** (`box-shadow: 0 10px 30px rgba(0, 0, 0, 0.8)`): Persistent floating action trigger.

### Named Rules
**The Refraction Over Shadow Rule.** Depth is created first by 20px frosted backdrop blur (`backdrop-filter: blur(20px) saturate(180%)`) and 1px luminous edge borders (`rgba(255, 255, 255, 0.12)`). Shadows remain soft, diffuse, and atmospheric.

## Shapes

- **The Apple Pill Geometry**: Interactive buttons, status chips, and spec strips consistently use `border-radius: 980px` for seamless pill geometry.
- **Card Containers**: Sub-panels, dashboard sections, and modal bodies use balanced modern radii (`16px` to `24px`).
- **Form Fields & Selectors**: Input fields, dropdowns, and category selectors use refined `10px` rounded corners.
- **Hairline Framing**: All interactive and glass boundaries feature `1px solid rgba(255, 255, 255, 0.12)` or `1px solid rgba(255, 255, 255, 0.08)`.

## Components

### Buttons
- **Primary Pill (`btn-apple-pill`)**:
  - Shape: Full pill (`border-radius: 980px`, padding `10px 26px`).
  - Base: Solid Keynote White (`#f5f5f7`), black text (`#000000`), font weight 600.
  - Hover: Scales to `1.03` with white glow (`box-shadow: 0 0 25px rgba(255, 255, 255, 0.25)`), background `#ffffff`.
- **Accent Booking Pill (`btn-reserve-instant`)**:
  - Base: Imperial Gold (`#d4af37`), black text (`#000000`), font weight 700.
  - Hover: Slight lift with gold glow (`box-shadow: 0 15px 35px rgba(212, 175, 55, 0.3)`).
- **Ghost Pill (`btn-nav-dashboard`)**:
  - Base: `rgba(255, 255, 255, 0.08)`, border `1px solid rgba(255, 255, 255, 0.12)`, text `#f5f5f7`.
  - Hover: Inverts to white background `#ffffff` with black text.
- **Text Action Link (`btn-apple-link`)**:
  - Base: Clean white text with trailing arrow (`→`), font weight 500.
  - Hover: Shifts smoothly to Imperial Gold (`#d4af37`).

### Spec Strips (`specs-strip`)
- **Style**: Centered floating pill with frosted dark glass (`rgba(18, 18, 22, 0.75)`), 20px blur, padding `9px 32px`.
- **Items**: Metric number (bold, `1.05rem`, `#f5f5f7`) stacked over uppercase label (`0.62rem`, `#86868b`, tracking `1.2px`), separated by `1px` subtle vertical hairlines.

### Cards / Vault Container (`apple-card-vault`)
- **Style**: Frosted obsidian glass (`rgba(18, 18, 22, 0.75)`), `24px` radius, `32px` internal padding, `1px solid rgba(255, 255, 255, 0.12)`.
- **Inputs**: Translucent recessed fields (`rgba(255, 255, 255, 0.05)`), radius `10px`, crisp focus state with white/gold border accent.

### Navigation (`apple-nav`)
- **Style**: Ultra-minimal fixed bar (`54px` height), `rgba(0, 0, 0, 0.85)` with `saturate(180%) blur(20px)`, bottom hairline `1px solid rgba(255, 255, 255, 0.12)`.
- **Sub-Nav**: Sticky horizontal vehicle selector with indicator lines and instant stage jumps.

## Do's and Don'ts

### Do:
- **Do** maintain a strict OLED black base (`#000000`) for all stage canvases and hero tracks.
- **Do** use `border-radius: 980px` on all primary buttons, badges, and floating spec strips.
- **Do** apply `backdrop-filter: saturate(180%) blur(20px)` to all floating glass cards and navigation elements.
- **Do** use the Apple spring easing `cubic-bezier(0.16, 1, 0.3, 1)` on all transitions and hover states.
- **Do** preserve full bidirectional alignment (LTR for French/English, RTL for Arabic with `Cairo`).

### Don't:
- **Don't** use generic saturated colors (reds, blues, greens) for interface chrome; color belongs exclusively in vehicle photography and Imperial Gold accents.
- **Don't** use opaque flat gray cards without backdrop blur or hairline borders.
- **Don't** use sharp rectangular buttons without border radius for primary actions.
- **Don't** exceed 5% total viewport coverage with Imperial Gold.
