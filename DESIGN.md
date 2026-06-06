---
name: TrustDay Design System
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#20201f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e5e2e1'
  on-surface-variant: '#c2caae'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#8c947a'
  outline-variant: '#424934'
  surface-tint: '#99da00'
  primary: '#ffffff'
  on-primary: '#233600'
  primary-container: '#b1f722'
  on-primary-container: '#4c6f00'
  inverse-primary: '#476800'
  secondary: '#c6c7c5'
  on-secondary: '#2f3130'
  secondary-container: '#454746'
  on-secondary-container: '#b5b5b4'
  tertiary: '#ffffff'
  on-tertiary: '#303030'
  tertiary-container: '#e5e2e1'
  on-tertiary-container: '#656464'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#b1f722'
  primary-fixed-dim: '#99da00'
  on-primary-fixed: '#131f00'
  on-primary-fixed-variant: '#354e00'
  secondary-fixed: '#e2e3e1'
  secondary-fixed-dim: '#c6c7c5'
  on-secondary-fixed: '#1a1c1b'
  on-secondary-fixed-variant: '#454746'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1b1c1c'
  on-tertiary-fixed-variant: '#474746'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353535'
typography:
  display-xl:
    fontFamily: Syne
    fontSize: 80px
    fontWeight: '800'
    lineHeight: 80px
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Syne
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 52px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Syne
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Syne
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
    letterSpacing: '0'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: '0'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.1em
  mono-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
    letterSpacing: -0.01em
spacing:
  unit: 4px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  section-gap: 120px
---

## Brand & Style

This design system establishes a high-fashion, streetwear-adjacent aesthetic that moves shoe care away from utility and into lifestyle curation. The visual language is **Minimalist-Expressive**, blending the raw energy of a creative studio with the clinical precision of luxury skincare.

The brand personality is confident, intentional, and culturally savvy. It avoids the clichés of cleaning products (no bubbles, no water splashes, no domestic imagery) in favor of editorial layouts, high-contrast visuals, and heavy use of negative space. The goal is to evoke the feeling of a premium sneaker drop or a modern art gallery—sophisticated yet accessible to the global streetwear community.

## Colors

The palette is anchored in a high-performance **dark mode** architecture. **Graphite (#232323)** serves as the primary canvas, providing a deep, textured foundation that feels more premium than pure black.

- **Lime Green (#B8FF2C)**: Used as a "high-visibility" signal. It is reserved for primary actions, critical brand moments, and highlighting active states. It should be used sparingly to maintain its disruptive impact.
- **Off White (#F5F5F3)**: The primary typographic and skeletal color. It provides a softer, more editorial contrast against the Graphite background than a sterile white.
- **System Accents**: Use muted variations of Graphite for container borders and secondary surfaces to create subtle depth without breaking the monolithic dark aesthetic.

## Typography

The typographic strategy relies on a dramatic tension between the expressive, wide proportions of **Syne** and the systematic clarity of **Inter**.

- **Headlines**: All headlines use Syne in bold weights and must be rendered in **lowercase**. This removes formal "corporate" barriers and leans into a contemporary, studio-led aesthetic.
- **Body**: Inter provides a neutral, utilitarian counterpoint. Use "Regular" for long-form reading and "Medium" for emphasis.
- **Labels**: Small navigational elements and metadata should use Inter in all-caps with generous letter-spacing to mimic technical garment labeling or industrial packaging.

## Layout & Spacing

The layout philosophy is a **fixed-column grid** with oversized margins to create an editorial "frame" effect. 

- **Grid**: A 12-column grid on desktop, 4-column on mobile. Gutters are kept tight (24px) to allow content blocks to feel connected, while external margins are expansive (64px+) to enforce the minimalist aesthetic.
- **Whitespace**: Spacing between major sections should be aggressive (120px or more). Content should never feel "crowded."
- **Alignment**: Use asymmetrical layouts where images or large display text may bleed off one side of the grid, while functional UI elements remain strictly aligned to the grid lines.

## Elevation & Depth

This design system rejects traditional shadows and blurs in favor of **Tonal Layering** and **Bold Outlines**. 

- **Surfaces**: Depth is created by stepping up the lightness of the Graphite base. 
  - Base: #1A1A1A
  - Surface: #232323
  - Overlay: #2E2E2E
- **Borders**: Instead of shadows, use 1px solid borders in a slightly lighter grey (#3D3D3D) to define cards and sections. 
- **Active State**: Primary interactive elements use a high-contrast "pop." When an element is active, it may take on the Lime Green background, physically jumping to the foreground through color intensity rather than Z-index manipulation.

## Shapes

The shape language is **Sharp**. To maintain a disciplined, architectural feel, all corners are set to 0px. This "square-off" approach applies to buttons, input fields, image containers, and cards. 

The only exception is for circular elements (like profile avatars), which should remain perfect circles to provide a singular point of organic contrast against the rigid, rectangular grid.

## Components

- **Buttons**: Rectangular (0px radius). Primary buttons are Lime Green with black text. Secondary buttons are transparent with an Off White border. Hover states should involve a "fill" animation or a slight horizontal shift of the label.
- **Input Fields**: Simple bottom-border only or full-box with 1px Graphite-light border. Labels should use the `label-caps` style positioned above the field.
- **Cards**: Minimalist containers with no padding on the image. Text information sits below the image in a structured, list-like format.
- **Chips/Status**: Use `mono-sm` typography. Status indicators for "Community Drops" or "In Stock" should use the Lime Green as a small, solid square icon next to the text.
- **Product Display**: Shoes should be photographed on neutral, flat-lit backgrounds. UI overlays on images should use the `display-xl` typography to create an "editorial spread" look.
- **The "Pulse"**: A unique component—a small Lime Green dot that subtly pulses next to "Live" community events or new arrivals, providing the only motion in an otherwise static, stable UI.