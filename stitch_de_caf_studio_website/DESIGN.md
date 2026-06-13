---
name: Studio Reserve
colors:
  surface: '#fdf8f8'
  surface-dim: '#ddd9d8'
  surface-bright: '#fdf8f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3f2'
  surface-container: '#f1edec'
  surface-container-high: '#ebe7e6'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#444748'
  inverse-surface: '#313030'
  inverse-on-surface: '#f4f0ef'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1c1b1b'
  on-primary-container: '#858383'
  inverse-primary: '#c8c6c5'
  secondary: '#5f5e5b'
  on-secondary: '#ffffff'
  secondary-container: '#e5e2dd'
  on-secondary-container: '#656461'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#261900'
  on-tertiary-container: '#a17f3b'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#e5e2dd'
  secondary-fixed-dim: '#c9c6c2'
  on-secondary-fixed: '#1c1c19'
  on-secondary-fixed-variant: '#474743'
  tertiary-fixed: '#ffdea5'
  tertiary-fixed-dim: '#e9c176'
  on-tertiary-fixed: '#261900'
  on-tertiary-fixed-variant: '#5d4201'
  background: '#fdf8f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  section-gap: 120px
---

## Brand & Style
The design system focuses on an editorial, premium aesthetic that blends the precision of a design studio with the warmth of a high-end artisanal café. The brand personality is sophisticated, curated, and quiet, targeting a discerning audience that values both quality coffee and a professional atmosphere.

The design style is **Modern Minimalism** with **Tonal Layering**. It prioritizes generous whitespace, intentional typographic hierarchy, and a restrained color application to evoke a sense of calm and exclusivity. Every element is structured to feel "designed" rather than merely placed, utilizing a grid-heavy approach that feels structured yet inviting.

## Colors
The palette is rooted in high-contrast sophistication. 

- **Primary (Deep Espresso):** Used for primary text, iconography, and high-impact structural elements. It provides the "studio" weight to the design.
- **Secondary (Warm Cream):** Applied to large surface areas and containers to soften the interface and prevent a sterile appearance.
- **Tertiary (Muted Gold):** Reserved for interactive highlights, subtle borders, or ornamental accents that signify premium quality.
- **Forest Green:** A secondary accent used specifically for success states or nature-related coffee origins/sustainability callouts.
- **Backgrounds:** Utilize a mix of pure white for clarity and very light grays to define section transitions without harsh lines.

## Typography
The typography strategy relies on the tension between the classic, high-contrast serifs and the systematic clarity of a modern grotesque. 

**Playfair Display** is used for all major headings to establish the "Studio" authority. It should be typeset with tighter letter-spacing for large displays. **Inter** handles all utility, body, and navigation tasks to ensure maximum readability and a professional, tech-forward edge. Use the `label-caps` style for category tags or small overlines to add an editorial touch.

## Layout & Spacing
The layout follows a **Fixed Grid** model on desktop, transitioning to a fluid layout on mobile devices. 

- **Desktop:** 12-column grid with a 1280px max-width. Sections are separated by large vertical gaps (120px) to allow the "premium" aesthetic to breathe.
- **Tablet:** 8-column grid with 32px margins.
- **Mobile:** 4-column grid with 20px margins. 

Spacing follows a strict 8px linear scale. Padding within cards and containers should lean towards the larger end of the scale (e.g., 32px or 48px) to reinforce the luxury feel. Alignment should be primarily left-aligned for body text, with centered layouts reserved for hero headers or minimal splash sections.

## Elevation & Depth
This design system uses a **Tonal Layering** approach combined with **Ambient Shadows**. 

Instead of traditional heavy drop shadows, depth is communicated through subtle color shifts between the background and surfaces. When shadows are necessary for interactivity (like floating action buttons or elevated cards), use a "Long Soft Shadow":
- Offset: 0px 4px; Blur: 20px; Color: Primary Color at 4% opacity.

The goal is to make elements appear as if they are resting lightly on a surface rather than hovering high above it. Use subtle 1px borders in Muted Gold or light Neutral to define boundaries on white backgrounds.

## Shapes
The shape language is controlled and modern. A consistent `rounded-md` (0.5rem / 8px) is the standard for most components like input fields and small cards. For larger "atmospheric" containers or imagery, `rounded-lg` (1rem / 16px) is preferred to soften the overall visual impact.

Avoid full-pill shapes except for small status indicators or tags. Icons should utilize a medium stroke weight (1.5pt to 2pt) with slightly rounded terminals to match the typography.

## Components

- **Buttons:** Primary buttons use a solid Deep Espresso background with White or Cream text. For the "high-contrast" CTA feel, use a Muted Gold border with a 1px width for secondary actions. Padding should be generous: 16px vertical / 32px horizontal.
- **Input Fields:** Minimalist design with only a bottom border or a very light 1px surround. On focus, the border transitions to Muted Gold.
- **Cards:** Use the Secondary (Warm Cream) color as the background. No heavy shadows; use a 1px border that is 5% darker than the card background to define the edge.
- **Chips/Tags:** Use the `label-caps` typography style. Backgrounds should be a very faint tint of the Forest Green or Gold accents.
- **Lists:** Menu items should feature generous vertical padding (24px) with thin, light dividers. Use Playfair Display for item names and Inter for descriptions.
- **Studio-Specific Components:** 
    - *The Mood Gallery:* A masonry-style layout for showcasing the café interior or latte art.
    - *The Curator List:* A refined list style for highlighting "Featured Roasts" with serif typography and gold numbering.