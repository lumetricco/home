---
name: Modern Organic Design System
colors:
  surface: '#fbf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fbf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae8e7'
  surface-container-highest: '#e4e2e1'
  on-surface: '#1b1c1c'
  on-surface-variant: '#444841'
  inverse-surface: '#303030'
  inverse-on-surface: '#f3f0f0'
  outline: '#747871'
  outline-variant: '#c4c8bf'
  surface-tint: '#53634f'
  primary: '#53634f'
  on-primary: '#ffffff'
  primary-container: '#8fa089'
  on-primary-container: '#283725'
  inverse-primary: '#baccb3'
  secondary: '#85513b'
  on-secondary: '#ffffff'
  secondary-container: '#feba9d'
  on-secondary-container: '#794732'
  tertiary: '#675d4d'
  on-tertiary: '#ffffff'
  tertiary-container: '#a69987'
  on-tertiary-container: '#3a3124'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d6e8ce'
  primary-fixed-dim: '#baccb3'
  on-primary-fixed: '#111f0f'
  on-primary-fixed-variant: '#3c4b38'
  secondary-fixed: '#ffdbcd'
  secondary-fixed-dim: '#fbb79b'
  on-secondary-fixed: '#341102'
  on-secondary-fixed-variant: '#6a3a25'
  tertiary-fixed: '#f0e0cc'
  tertiary-fixed-dim: '#d3c4b1'
  on-tertiary-fixed: '#221a0e'
  on-tertiary-fixed-variant: '#4f4537'
  background: '#fbf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e1'
typography:
  display-lg:
    fontFamily: Newsreader
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Newsreader
    fontSize: 36px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Newsreader
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Newsreader
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Montserrat
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  caption:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  stack-sm: 16px
  stack-md: 32px
  stack-lg: 64px
---

## Brand & Style
The brand personality balances the warmth of maternal care with the precision of pediatric science. It is "Modern Organic"—a philosophy that values purity, transparency, and intentionality. The UI should evoke a sense of calm, safety, and unwavering quality.

The design style is **Clinical Minimalism**. It utilizes expansive whitespace to create a "breathable" interface, reducing cognitive load for parents. Visual elements are sparse but high-impact, favoring structured layouts and thin-line iconography to maintain an editorial and authoritative aesthetic. The emotional response is one of quiet confidence; the system feels premium yet accessible, nurturing yet rigorous.

## Colors
The palette is rooted in a dominant, crisp white background to establish a clean, laboratory-grade foundation. 

- **Primary (Sage Green):** Used for growth, health, and primary actions. It suggests safety and organic vitality.
- **Secondary (Muted Terracotta):** An earthy accent for highlighting key information, providing a warm, human touch against the clinical white.
- **Tertiary (Warm Sand):** Used for subtle backgrounds, containers, and secondary surfaces to add depth without introducing high contrast.
- **Charcoal Grey:** All text and iconography utilize this soft charcoal to ensure high readability while avoiding the clinical harshness of pure black.

## Typography
The typography strategy employs a "High-Low" pairing. **Newsreader** (Serif) is used for headlines to provide an editorial, authoritative, and premium feel. It should be typeset with generous leading and occasional italics for emphasis on scientific terms.

**Montserrat** (Sans-Serif) handles all functional text, navigation, and body copy. Its geometric clarity ensures that detailed product information and instructions are easy to digest. Use uppercase sparingly for labels and buttons to maintain a sophisticated, rhythmic hierarchy.

## Layout & Spacing
The system uses a **Fixed Grid** on desktop (12 columns) and a **Fluid Grid** on mobile (4 columns). The spacing rhythm is strictly based on an 8px base unit.

Airy whitespace is a functional component of the design, not just an aesthetic choice. Generous vertical "stacks" (64px+) are used between major content sections to prevent the feeling of clutter. Content containers should favor centered alignments to enhance the editorial, "boutique" feel of the brand.

## Elevation & Depth
To maintain the clinical minimalism, this design system avoids traditional heavy shadows. Instead, it utilizes **Tonal Layers** and **Low-Contrast Outlines**.

- **Surfaces:** Use the Tertiary "Warm Sand" color or a 5% opacity Sage Green to define areas of containment (e.g., cards or sidebars).
- **Depth:** Depth is achieved through layering rather than elevation. If a shadow is required for a floating element (like a modal), use a very large blur (24px+) with a low-opacity charcoal tint (#333333 at 4%) to mimic natural, diffused ambient light.
- **Borders:** Thin, 1px lines in light charcoal or muted sand are used to separate sections where whitespace alone is insufficient.

## Shapes
The shape language is defined by "Soft Precision." A consistent 8px (rounded-md) corner radius is applied to buttons, cards, and input fields. This provides enough softness to feel nurturing and approachable for parents, without the "bubbly" or "childish" appearance of fully rounded pill shapes. 

Images and large hero containers should also follow this 8px radius or, in specific editorial layouts, remain sharp to emphasize the "scientific rigor" of the brand.

## Components
- **Buttons:** Primary buttons use a solid Sage Green fill with white Montserrat text. Secondary buttons use a Sage Green outline with a 1px weight. Button height is 48px for high touch-targets.
- **Input Fields:** Use a 1px border in Muted Sand. On focus, the border shifts to Sage Green. Labels are always positioned above the input in Montserrat SemiBold.
- **Cards:** Cards should have no border; they are defined by a background fill of either Warm Sand or a very light Grey. Padding should be generous (min 24px).
- **Icons:** Use thin-line (1px or 1.5px stroke) monochromatic icons in Charcoal Grey. Avoid filled icons unless used for active navigation states.
- **Chips/Badges:** Small, 8px rounded tags in Terracotta or Sage with 10% opacity backgrounds, used for product certifications or ingredients.
- **Product Information Sheets:** A bespoke component featuring a split layout: Serif headers for the "Why" and Sans-Serif bullet points for the "Facts."