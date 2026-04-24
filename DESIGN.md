---
name: Urban Elite Grooming
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#38393a'
  surface-container-lowest: '#0c0f0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#282a2b'
  surface-container-highest: '#333535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#c4c7c7'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c8c6c5'
  primary: '#c8c6c5'
  on-primary: '#313030'
  primary-container: '#121212'
  on-primary-container: '#7e7d7d'
  inverse-primary: '#5f5e5e'
  secondary: '#e9c349'
  on-secondary: '#3c2f00'
  secondary-container: '#af8d11'
  on-secondary-container: '#342800'
  tertiary: '#ffb77d'
  on-tertiary: '#4d2600'
  tertiary-container: '#210d00'
  on-tertiary-container: '#be6700'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474646'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#ffdcc3'
  tertiary-fixed-dim: '#ffb77d'
  on-tertiary-fixed: '#2f1500'
  on-tertiary-fixed-variant: '#6e3900'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
typography:
  h1:
    fontFamily: Epilogue
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  h2:
    fontFamily: Epilogue
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  h3:
    fontFamily: Epilogue
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.2'
  body-lg:
    fontFamily: Work Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Work Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Epilogue
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
  button:
    fontFamily: Epilogue
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1200px
  gutter: 24px
---

## Brand & Style
The design system embodies a high-end, urban grooming experience tailored for the modern Gambian professional. The brand personality is precise, confident, and premium, evoking the atmosphere of a luxury sanctuary within a bustling city. 

The aesthetic style is **High-Contrast / Bold** tempered with **Minimalism**. It prioritizes heavy-weighted typography and a restricted, powerful color palette to establish authority. The UI relies on generous negative space and structural integrity to communicate cleanliness and attention to detail—qualities essential to the barbering and salon craft.

## Colors
The color palette is dominated by a deep, matte **Primary Black (#121212)** to create a sophisticated, moody backdrop that feels like a premium interior. **Secondary Gold (#D4AF37)** is used sparingly for high-value actions, icons, and accents to signify luxury and "gold standard" service. 

**Accent White (#F5F5F5)** provides sharp contrast for maximum legibility. A tertiary Deep Orange is reserved specifically for urgent status indicators (e.g., "Only 1 Slot Left") to maintain the urban energy without diluting the premium feel. The default mode is **Dark**, reinforcing the grooming lounge aesthetic.

## Typography
The typography system uses a dual-font strategy to balance character with clarity. **Epilogue** is used for all headings and labels; its geometric, editorial weight provides a distinctive "designer" feel. Headlines should use tight tracking and heavy weights to dominate the visual hierarchy.

**Work Sans** is utilized for body copy and descriptions. Its neutral, versatile nature ensures that service menus and price lists remain highly readable on mobile devices under various lighting conditions. Use Uppercase styling for labels and small buttons to enhance the "urban" industrial look.

## Layout & Spacing
The layout follows a **Fixed Grid** model for desktop to maintain a curated, boutique feel, transitioning to a flexible fluid system for mobile. A 12-column grid is standard, but content should frequently be centered or asymmetrical to avoid a "generic" corporate appearance.

The spacing rhythm is based on an 8px scale. Use large `xl` (80px+) vertical padding between sections to allow the brand elements to breathe, mimicking the spaciousness of a luxury salon. Gutters are kept wide (24px) to ensure clear separation between service categories and gallery images.

## Elevation & Depth
In this design system, depth is achieved through **Tonal Layers** and **Low-contrast Outlines** rather than traditional shadows. This maintains a clean, modern profile.

- **Level 0:** Background (#121212).
- **Level 1:** Surface cards (#1E1E1E) with a subtle 1px border (#2C2C2C).
- **Level 2:** Modals and Popovers, which use a slightly lighter surface or a thin Gold (#D4AF37) top-border to indicate "active" status.

Avoid drop shadows unless used for high-priority floating action buttons, in which case use a sharp, zero-blur shadow to match the bold aesthetic.

## Shapes
The shape language is defined by **Soft (0.25rem)** corners. This subtle rounding provides a "precision-cut" look—sharp enough to feel masculine and modern, but soft enough to appear approachable and high-end. 

Images (barber portfolios, interior shots) should maintain this 0.25rem radius. Interactive elements like "Book Now" buttons may occasionally use a hard 0px edge to emphasize a "Brutalist-lite" urban edge when paired with high-contrast gold backgrounds.

## Components
- **Buttons:** Primary buttons are solid Gold (#D4AF37) with Black text, using bold all-caps typography. Secondary buttons are outlined in Light Gray (#F5F5F5) with no fill.
- **Input Fields:** Dark surfaces (#1E1E1E) with a bottom-only border for a minimalist look. Focus states trigger a transition to a Gold bottom border.
- **Service Cards:** Use a vertical layout with a large image at the top, followed by a bold H3 for the service name and a Gold-colored label for the price.
- **Chips/Tags:** Used for "Available Today" or "Master Barber" badges. These should be small, pill-shaped, with high-contrast backgrounds (Gold or White).
- **Booking Calendar:** A custom component using a dark grid. Selected dates are highlighted with a Gold circle and white text.
- **Specialty Component - "The Portfolio Grid":** An interlocking masonry grid for showcasing grooming work, using varying aspect ratios to maintain an "editorial" magazine feel.