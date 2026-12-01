---
name: Warm Academic Portal
colors:
  surface: '#1e1001'
  surface-dim: '#1e1001'
  surface-bright: '#48361e'
  surface-container-lowest: '#180b00'
  surface-container-low: '#271905'
  surface-container: '#2c1d07'
  surface-container-high: '#382711'
  surface-container-highest: '#43311a'
  on-surface: '#fcdebc'
  on-surface-variant: '#d4c4b3'
  inverse-surface: '#fcdebc'
  inverse-on-surface: '#3f2d16'
  outline: '#9c8e7f'
  outline-variant: '#504538'
  surface-tint: '#f5bc70'
  primary: '#ffd49e'
  on-primary: '#462b00'
  primary-container: '#edb56a'
  on-primary-container: '#6d4500'
  inverse-primary: '#805613'
  secondary: '#e6c18b'
  on-secondary: '#422c03'
  secondary-container: '#5e451a'
  on-secondary-container: '#d7b37e'
  tertiary: '#ffd3a1'
  on-tertiary: '#472a00'
  tertiary-container: '#f4b260'
  on-tertiary-container: '#6e4400'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffddb5'
  primary-fixed-dim: '#f5bc70'
  on-primary-fixed: '#2a1800'
  on-primary-fixed-variant: '#633f00'
  secondary-fixed: '#ffddaf'
  secondary-fixed-dim: '#e6c18b'
  on-secondary-fixed: '#281800'
  on-secondary-fixed-variant: '#5b4218'
  tertiary-fixed: '#ffddb8'
  tertiary-fixed-dim: '#fcba66'
  on-tertiary-fixed: '#2a1700'
  on-tertiary-fixed-variant: '#653e00'
  background: '#1e1001'
  on-background: '#fcdebc'
  surface-variant: '#43311a'
typography:
  display-lg:
    fontFamily: Roboto Flex
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Roboto Flex
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Roboto Flex
    fontSize: 26px
    fontWeight: '700'
    lineHeight: 34px
  headline-md:
    fontFamily: Roboto Flex
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-sm:
    fontFamily: Roboto Flex
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  title-md:
    fontFamily: Roboto Flex
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Roboto Flex
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Roboto Flex
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Roboto Flex
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
  label-lg:
    fontFamily: Roboto Flex
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-md:
    fontFamily: Roboto Flex
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Roboto Flex
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
    letterSpacing: 0.03em
  tabular-grade:
    fontFamily: Roboto Flex
    fontSize: 15px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1rem
  gutter-lg: 1.5rem
  margin: 1rem
  margin-md: 1.5rem
  margin-lg: 2.5rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 0.75rem
  space-lg: 1.25rem
  space-xl: 2rem
---

## Brand & Style

This design system is tailored for higher education faculty managing academic evaluation, grading curves, and course records. It shifts away from sterile, cold institutional portals toward an intimate, prestigious, and welcoming academic environment reminiscent of vintage university libraries, rich wood lecture halls, and warm reading rooms.

### Aesthetics & Tone
- **Warm & Scholarly:** Grounded in deep tobacco and warm walnut tones, avoiding the clinical blue-gray fatigue common in enterprise university tools.
- **Academic Rigor meets Modern Usability:** Balances institutional authority with the speed, low cognitive load, and dense information layout required for rapid grade entry during peak exam periods.
- **Visual Movement:** Contemporary editorial dark mode infused with warm skeuomorphic undertones, soft glowing amber borders, and luminous categorical feedback tokens.

## Colors

The palette establishes an ergonomic, warm dark workspace that reduces eye strain across long sessions of grading and administrative management.

### Hierarchy & Functional Assignment
- **Primary Canvas (`#4F3C24`):** The primary warm background base covering the workspace canvas.
- **Surface Elevation Layers:**
  - `#3E2F1C`: Recessed views, sidebar backgrounds, and base table header fills.
  - `#5C462C`: Base card surfaces, elevated row states, and utility drawers.
  - `#6B5234`: Popovers, hover states, context menus, and active modal overlays.
- **Warm Gold Accents:**
  - `#EDB56A` (Primary Accent): Critical call-to-actions, focus rings, active grade column markers, and verified indicators.
  - `#F4CE97` (Secondary Accent): Subtle highlights, soft hover tints, badge text, and keyboard focus halos.
  - `#D99B4B` (Tertiary Accent): Active selected row highlights and primary button pressed states.
- **Academic Evaluation States:**
  - **Promoted / Passed (`#68C488`):** Warm emerald tint signaling passing grades (>= 7/10 or letter grade A/B) and final accreditations.
  - **Regular / Conditional (`#EDB56A`):** Amber tone indicating standard passing requirements requiring final examination.
  - **Failed / At-Risk (`#E57373`):** Warm terracotta red indicating non-passing evaluations, absent marks, or unaccredited standing without aggressive visual shock.
- **Typography Colors:**
  - `#FFFFFF`: Primary high-contrast text for critical figures, names, and column headers.
  - `#E8DFD5`: Secondary descriptive labels, course codes, and unit titles.
  - `#D6C7B2`: Tertiary metadata, helper hints, and deactivated table boundaries.

## Typography

The design system relies on **Roboto Flex** across all applications to ensure razor-sharp numerical clarity, legibility in dense grid systems, and systematic consistency across desktop, tablet, and mobile displays.

### Typographic Implementation Rules
- **Tabular Figures for Grade Entry:** All numeric evaluation fields, grade inputs, student identification numbers (LU/DNI), and statistical summaries must utilize OpenType tabular lining figures (`font-variant-numeric: tabular-nums lining-nums;`). This guarantees that decimal markers, double digits, and grade values align vertically across rows without optical drift.
- **Label Capitalization:** Table headers and status tags use sentence case or upper case with explicit tracked spacing (`label-sm` with `0.03em` spacing) to keep dense data scans organized.
- **Hierarchy Distinction:** Headings establish course metadata (e.g., "Cátedra: Algoritmos y Estructuras de Datos"), while intermediate weights (`600`) anchor critical student summary data.

## Layout & Spacing

A fluid responsive layout structure tailored to handle wide spreadsheet-like grade books alongside summary widget columns.

### Grid & Layout Structure
- **Desktop (>= 1280px):** 12-column layout with 24px gutters and 40px outer canvas margin. Grade sheets expand fluidly to fill the workspace, leaving a collapsible 320px contextual drawer for course distribution curves, student logs, and quick calculations.
- **Tablet (768px - 1279px):** 8-column layout with 16px gutters and 24px margins. Tables support horizontal panning with sticky left columns for student identifiers (ID & Surname).
- **Mobile (< 768px):** 4-column layout with 16px margins. Transforms the tabular matrix into card-based student evaluation stacks.

### Density Tiers
- **Comfortable Tier:** Applied to course overview, enrollment stats, and setting dialogs using `space-lg` and `space-xl` padding.
- **High-Density Spreadsheet Tier:** Used exclusively in the grade matrix: cell padding drops to `0.375rem` vertical and `0.5rem` horizontal to allow up to 25 student records in the initial viewport without requiring excessive vertical scrolling.

## Elevation & Depth

Visual depth is achieved through warm tonal layering and soft ambient glowing edges rather than harsh neutral drop shadows.

### Surface Elevation Levels
- **Level 0 (Floor):** Base canvas `#4F3C24`. Flat, non-interactive foundation.
- **Level 1 (Cards & Data Grids):** Base container `#5C462C` combined with a crisp structural hairline border: `border: 1px solid rgba(237, 181, 106, 0.20)`. Shadows are subtle: `0 4px 16px rgba(30, 20, 10, 0.35)`.
- **Level 2 (Popovers, Sticky Headers & Drawers):** Tonal surface `#6B5234` framed with `border: 1px solid rgba(244, 206, 151, 0.28)` and diffused warm glow: `0 8px 24px rgba(20, 13, 6, 0.50)`.
- **Level 3 (Modals & Fast-Action Overlays):** Surface `#5C462C` centered above a dimmed backdrop (`rgba(30, 20, 10, 0.75)` backdrop blur 6px), cast with `0 16px 40px rgba(15, 9, 4, 0.65)` and an accent border `#EDB56A` at 40% opacity.

### Active Grade Focus Ring
Active grade cells reject standard browser focus outlines and instead apply a distinct ambient gold inset/outset ring:
`box-shadow: 0 0 0 2px #EDB56A, 0 0 12px rgba(237, 181, 106, 0.35);`

## Shapes

The interface leverages refined, modern rounded contours that soften the analytical severity of raw grade sheets while preserving strict alignment.

### Rounding Scale
- **Small Controls (`rounded` / 0.5rem - 8px):** Applied to individual grade input fields, keyboard shortcuts tags, inline status chips, and pagination pills.
- **Panels and Groupings (`rounded-lg` / 1rem - 16px):** Standard containers, secondary cards, grade summary metrics, and floating action pods.
- **Primary Cards & Modals (`rounded-xl` / 1.5rem - 24px):** Course section headers, large module cards, student detail dialogs, and bulk grade confirmation panels.
- **Form Inputs:** Maintained at 8px to guarantee that tabular cells fit neatly within regular 36px/40px table row footprints.

## Components

### Grade Matrix Table (Cátedra Sheet)
- **Cell Structure:** Fixed column widths for evaluations: Parcial 1, Recup. 1, Parcial 2, Recup. 2, Extraordinario, Promedio, and Condición Final.
- **Input Fields (Grade Inputs):**
  - Dimensions: 44px wide by 34px high centered in each column.
  - Background: `#3E2F1C` with border `1px solid rgba(237, 181, 106, 0.25)`.
  - Font: `tabular-grade` (`15px`, bold, `#FFFFFF`).
  - Validation styling: Real-time feedback color changes border and subtle background tint (e.g., `< 4` applies `#E57373/20`, `>= 7` applies `#68C488/20`).
  - Keyboard Navigation: Arrow key navigation jumps cell-to-cell (`Up`, `Down`, `Enter`, `Tab`) for non-stop manual grade entry.

### Status Chips (Condición del Alumno)
- **Promocional / Aprobado:** Background `rgba(104, 196, 136, 0.15)`, text `#68C488`, border `1px solid rgba(104, 196, 136, 0.35)`.
- **Regular:** Background `rgba(237, 181, 106, 0.15)`, text `#EDB56A`, border `1px solid rgba(237, 181, 106, 0.35)`.
- **Reprobado / Libre:** Background `rgba(229, 115, 115, 0.15)`, text `#E57373`, border `1px solid rgba(229, 115, 115, 0.35)`.
- Geometry: Height 24px, padding 2px 10px, radius 8px, font `label-sm`.

### Buttons
- **Primary (Guardar Actas / Cerrar Notas):** Solid `#EDB56A` background, text `#3E2F1C` (high contrast bold weight), radius 8px. Hover: `#F4CE97` with `box-shadow: 0 0 16px rgba(237, 181, 106, 0.30)`.
- **Secondary (Descargar Excel / Importar CSV):** Surface `#5C462C`, border `1px solid rgba(237, 181, 106, 0.30)`, text `#FFFFFF`. Hover: `#6B5234` with border `#EDB56A`.
- **Tertiary / Ghost (Auditoría / Historial):** Transparent, text `#D6C7B2`. Hover: `#5C462C` with text `#FFFFFF`.

### Cards & Metrics
- Metric summary tiles (e.g., Total Inscriptos, % Promoción, Promedio General) display on `#5C462C` with `border: 1px solid rgba(237, 181, 106, 0.20)` and rounded-xl (24px) corners.
- Accent figures use `#EDB56A` in `headline-md` weight.

### Form Inputs & Selectors (Filtros de Comisión y Turno)
- Height 40px, filled with `#3E2F1C`, text `#FFFFFF`, placeholder `#D6C7B2`.
- Dropdown arrow and iconography tinted in warm `#EDB56A`.