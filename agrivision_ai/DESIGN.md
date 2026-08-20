---
name: AgriVision AI
colors:
  surface: '#f8f9ff'
  surface-dim: '#cddbf2'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e6eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d6e3fb'
  on-surface: '#0f1c2d'
  on-surface-variant: '#414944'
  inverse-surface: '#243143'
  inverse-on-surface: '#eaf1ff'
  outline: '#717973'
  outline-variant: '#c1c8c2'
  surface-tint: '#3e6654'
  primary: '#002d1d'
  on-primary: '#ffffff'
  primary-container: '#1a4332'
  on-primary-container: '#85af99'
  inverse-primary: '#a4d0b9'
  secondary: '#0058bc'
  on-secondary: '#ffffff'
  secondary-container: '#0070eb'
  on-secondary-container: '#fefcff'
  tertiary: '#232629'
  on-tertiary: '#ffffff'
  tertiary-container: '#393c3f'
  on-tertiary-container: '#a4a6a9'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#c0edd4'
  primary-fixed-dim: '#a4d0b9'
  on-primary-fixed: '#002114'
  on-primary-fixed-variant: '#264e3d'
  secondary-fixed: '#d8e2ff'
  secondary-fixed-dim: '#adc6ff'
  on-secondary-fixed: '#001a41'
  on-secondary-fixed-variant: '#004493'
  tertiary-fixed: '#e0e3e6'
  tertiary-fixed-dim: '#c4c7ca'
  on-tertiary-fixed: '#191c1e'
  on-tertiary-fixed-variant: '#44474a'
  background: '#f8f9ff'
  on-background: '#0f1c2d'
  surface-variant: '#d6e3fb'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 60px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1440px
  gutter: 24px
  margin-desktop: 40px
  margin-mobile: 16px
---

## Brand & Style

The design system is engineered for a high-tech agricultural platform that bridges the gap between field-level farming and autonomous aerial intelligence. The brand personality is **Innovative, Reliable, and Professional**, prioritizing data clarity and operational trust.

The design style is **Corporate / Modern** with a **Tactile** edge. It utilizes high-density information displays, clean systematic interfaces, and subtle depth to make complex drone telemetry and crop diagnostics feel tangible. The aesthetic balances the organic nature of agriculture with the precision of aerospace engineering through structured grids and crisp, functional visuals.

## Colors

The palette is rooted in the "Deep Forest" primary green, signaling agricultural expertise and growth. "Tech-Blue" serves as the primary action and status color, representing the autonomous drone and AI layer.

- **Primary (Deep Forest):** Used for branding, primary navigation, and headers. It establishes authority.
- **Secondary (Tech-Blue):** Used for interactive elements, drone paths, and active AI detection highlights.
- **Surface/Neutral:** A range of cool grays and off-whites are used to maintain a clean, clinical environment for data visualization.
- **Status Tones:** Success (Emerald), Warning (Amber), and Alert (Crimson) are used strictly for crop health indicators.

## Typography

The design system utilizes **Inter** as the primary typeface for its exceptional readability in data-heavy environments. To emphasize the "Tech" aspect of the system, **JetBrains Mono** is introduced for labels, coordinates, drone telemetry, and status tags.

- **Headlines:** Use tight letter spacing and semi-bold weights to convey a professional, news-like authority.
- **Body:** Standardized on a 16px base for optimal legibility during field use.
- **Technical Labels:** All numerical data, timestamps, and GPS coordinates must use the monospaced font to prevent "jitter" during real-time data streaming.

## Layout & Spacing

The layout follows a **Fluid Grid** model with a maximum container width to ensure data visualizations don't become overly stretched on ultra-wide monitors. 

- **Desktop (1280px+):** 12-column grid, 24px gutters. Sidebars are fixed at 280px for persistent drone controls.
- **Tablet (768px - 1279px):** 8-column grid. Main content cards reflow into a single column while the map remains the dominant background element.
- **Mobile (<767px):** 4-column grid. Navigation moves to a bottom bar for thumb-accessibility during field operation.

A consistent 8px spacing scale (4, 8, 16, 24, 32, 48, 64) is used to maintain vertical rhythm across all components.

## Elevation & Depth

This design system uses **Tonal Layers** combined with **Low-contrast outlines** to define hierarchy without cluttering the screen. 

- **Level 0 (Base):** The map or primary data field, usually a light-gray or satellite imagery.
- **Level 1 (Cards):** White background with a 1px border (#E4E7EC). No shadow.
- **Level 2 (Overlays/Popovers):** White background with a soft, diffused ambient shadow (10% opacity, 12px blur) to indicate they are "floating" over the map or field data.
- **Interaction:** Active drone paths and selected crop segments use a 2px outer "glow" using the Tech-Blue color to represent active AI processing.

## Shapes

The shape language is **Soft (0.25rem)**. This "Precision Radius" balances the friendliness of modern SaaS with the industrial, geometric nature of drone hardware. 

- **Small Components:** Checkboxes and small buttons use the 4px (0.25rem) radius.
- **Large Components:** Data cards and dashboard containers use 8px (0.5rem).
- **Status Badges:** Use a full pill-shape to distinguish them from interactive buttons.

## Components

### Buttons
- **Primary:** Deep Forest background, white text. Solid, no gradient.
- **Secondary:** White background, 1px Gray-300 border, Tech-Blue text.
- **Ghost:** No background or border, used for utility actions in the map view.

### Input Fields
- Structured with a persistent 1px border.
- Active state uses a 2px Tech-Blue focus ring.
- Labels use JetBrains Mono to signify "Input Data."

### Data Cards
- Must include a header row with a "monospaced" timestamp.
- Internal padding is 24px to ensure high-density information remains scannable.

### Status Chips
- Used for crop health (e.g., "Healthy," "Infected," "Warning").
- Backgrounds are 10% opacity of the status color with a 100% opacity text color for high contrast.

### Drone Telemetry Overlays
- Semi-transparent dark backgrounds (80% opacity) with white monospaced text.
- Used for altitude, battery life, and signal strength indicators in the corner of the map view.