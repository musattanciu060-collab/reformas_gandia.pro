---
name: Mediterranean Craft
colors:
  surface: '#fbf9f7'
  surface-dim: '#dbdad8'
  surface-bright: '#fbf9f7'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f1'
  surface-container: '#efedec'
  surface-container-high: '#eae8e6'
  surface-container-highest: '#e4e2e0'
  on-surface: '#1b1c1b'
  on-surface-variant: '#41484b'
  inverse-surface: '#30302f'
  inverse-on-surface: '#f2f0ee'
  outline: '#71787c'
  outline-variant: '#c1c7cc'
  surface-tint: '#3b6476'
  primary: '#002734'
  on-primary: '#ffffff'
  primary-container: '#0f3d4e'
  on-primary-container: '#7fa8bc'
  inverse-primary: '#a3cce1'
  secondary: '#9e421e'
  on-secondary: '#ffffff'
  secondary-container: '#fc895f'
  on-secondary-container: '#722200'
  tertiary: '#242320'
  on-tertiary: '#ffffff'
  tertiary-container: '#393835'
  on-tertiary-container: '#a4a19e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#bfe9fe'
  primary-fixed-dim: '#a3cce1'
  on-primary-fixed: '#001f2a'
  on-primary-fixed-variant: '#214c5d'
  secondary-fixed: '#ffdbcf'
  secondary-fixed-dim: '#ffb59c'
  on-secondary-fixed: '#380c00'
  on-secondary-fixed-variant: '#7f2b07'
  tertiary-fixed: '#e6e2de'
  tertiary-fixed-dim: '#c9c6c2'
  on-tertiary-fixed: '#1c1b19'
  on-tertiary-fixed-variant: '#484744'
  background: '#fbf9f7'
  on-background: '#1b1c1b'
  surface-variant: '#e4e2e0'
typography:
  headline-xl:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  headline-sm:
    fontFamily: Montserrat
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Open Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Open Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-lg:
    fontFamily: Open Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  headline-xl-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 28px
    fontWeight: '700'
    lineHeight: '1.3'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1200px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  section-padding: 80px
---

## Brand & Style
This design system is built for a professional home renovation service that balances technical expertise with the warmth of a Mediterranean home. The aesthetic is **Corporate Modern** with a high-end editorial touch, emphasizing reliability, transparency, and architectural precision.

The target audience consists of homeowners looking for quality transformations. The UI should evoke a sense of calm and confidence through heavy use of white space, structured layouts, and professional photography that showcases material textures and finished spaces.

## Colors
The palette is rooted in a sophisticated contrast between stability and energy. 

- **Petroleum Blue (#0F3D4E):** Used for primary navigation, headers, and key branding elements to establish authority and trust.
- **Terracotta Orange (#D46A43):** Reserved exclusively for high-conversion call-to-actions and interactive highlights, providing a warm, human connection to the local Gandía landscape.
- **Warm Neutrals:** The background uses `#F9F7F5` to avoid the clinical feel of pure white, while `#E5E1DD` provides subtle depth for containers and dividers.
- **Deep Charcoal (#2D2D2D):** Ensures maximum legibility for body copy and technical specifications.

## Typography
The system uses a pairing of **Montserrat** for headings and **Open Sans** for body text. 

Montserrat's geometric, urban strength communicates the "Pro" aspect of the brand, while Open Sans provides a friendly, readable experience for long-form project descriptions or service lists. Use uppercase for labels to create a sense of architectural labeling. Tighten letter-spacing on larger headlines to maintain a modern, premium feel.

## Layout & Spacing
This design system utilizes a **Fixed Grid** approach for desktop to ensure the visual hierarchy remains balanced and professional. 

- **Grid:** A 12-column grid with 24px gutters.
- **Rhythm:** Use an 8px base unit for all internal component spacing (padding, margins between elements).
- **Desktop:** Large 80px vertical padding between sections to allow the professional photography to breathe.
- **Mobile:** Transition to a single-column layout with 20px side margins. Elements should stack vertically, prioritizing the "Before/After" visual comparisons.

## Elevation & Depth
Depth is created through **Ambient Shadows** and **Tonal Layers**. 

The design system avoids heavy, dark shadows in favor of extra-diffused, low-opacity shadows with a slight blue tint (using the Primary color at 5-10% opacity). This makes elements feel like they are floating slightly above the warm grey surfaces. 

Use layered backgrounds where a photo might slightly overlap a white content card to create a sense of architectural "building."

## Shapes
The shape language is **Soft (0.25rem)**. 

While the brand is modern and professional, completely sharp corners can feel aggressive. A subtle 4px radius on buttons and cards softens the technological edge, making the home renovation brand feel more approachable and "liveable." Large imagery containers should use the same 4px radius to maintain consistency.

## Components
Consistent component styling reinforces the "Pro" identity:

- **Buttons:** Primary buttons use the Terracotta Orange with white text. Use a slight scale-up transform (1.02x) on hover to provide tactile feedback.
- **Cards:** Cards should have a white background, the Soft (0.25rem) radius, and a subtle ambient shadow. Use these for project portfolios and service offerings.
- **Input Fields:** Use a solid 1px border in `#E5E1DD`. On focus, the border should change to Petroleum Blue with a subtle glow.
- **Chips:** Small, low-contrast grey chips (`#E5E1DD`) used for categorizing renovation types (e.g., "Kitchen", "Interior Design").
- **Portfolio Comparison:** A custom component for "Before/After" sliders is essential, using a simple vertical line handle in Terracotta Orange.
- **Lists:** Service lists should use a custom checkmark icon in Petroleum Blue to denote "Included" features, reinforcing transparency.