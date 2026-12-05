---
name: Orbit Swap
description: A precise, inspectable swap tool for Solana Devnet.
colors:
  primary: "var(--accent)"
  primary-soft: "var(--accent-soft)"
  on-primary: "var(--on-accent)"
  page: "var(--page)"
  panel: "var(--panel)"
  surface: "var(--surface)"
  surface-raised: "var(--surface-raised)"
  ink: "var(--ink)"
  muted: "var(--muted)"
  quiet: "var(--quiet)"
  border: "var(--border)"
  positive: "var(--positive)"
  negative: "var(--negative)"
typography:
  body:
    fontFamily: '-apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Malgun Gothic", "Noto Sans KR", system-ui, sans-serif'
    fontWeight: 400
    lineHeight: 1.5
  headline:
    fontSize: "23px"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "0"
  title:
    fontFamily: '-apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Malgun Gothic", "Noto Sans KR", system-ui, sans-serif'
    fontSize: "16px"
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: "0"
  label:
    fontFamily: '-apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Malgun Gothic", "Noto Sans KR", system-ui, sans-serif'
    fontSize: "13px"
    fontWeight: 500
    lineHeight: 1.4
  button:
    fontFamily: '-apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Malgun Gothic", "Noto Sans KR", system-ui, sans-serif'
    fontSize: "14px"
    fontWeight: 600
  amount:
    fontFamily: '"SFMono-Regular", Menlo, Consolas, monospace'
    fontSize: "26px"
    fontWeight: 500
    lineHeight: 1.2
    fontFeature: "tnum"
rounded:
  field: "4px"
  control: "8px"
  panel: "12px"
  token-mark: "5px"
spacing:
  tiny: "4px"
  tight: "6px"
  compact: "8px"
  small: "12px"
  medium: "16px"
  large: "24px"
  wide: "32px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.control}"
    padding: "9px 14px"
    height: "42px"
    typography: "{typography.button}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    padding: "9px 14px"
    height: "42px"
    typography: "{typography.button}"
  amount-field:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    padding: "12px 14px"
  token-unit:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    padding: "5px 8px"
    height: "36px"
  panel:
    backgroundColor: "{colors.panel}"
    rounded: "{rounded.panel}"
    padding: "24px"
---

# Design System: Orbit Swap

## Overview

**Creative North Star: "The Settlement Ledger"**

Orbit Swap treats each swap as an inspectable execution record. Neutral ink surfaces and fine dividers keep the trading workspace calm, while a selected theme accent marks primary actions, selected controls, expected output, and contextual links. Amounts and fees use tabular number forms and clear token names.

Pool balances, quote details, recent activity, and the transaction receipt share this ledger language. Layered neutral surfaces group the input and settlement details; compact controls and plain Korean explanations keep the tool readable to first-time visitors.

**Key Characteristics:**
- Neutral surfaces with crisp dividing rules.
- Tabular quantities with clear token units.
- A user-selected accent for actions and key emphasis.

## Colors

The palette uses soft neutral grays and dark ink, with a theme-selected green, blue, violet, or amber accent that shifts for light and dark appearances. Positive and negative transaction states use separate semantic colors.

### Primary
- **Selected Theme Accent** (`var(--accent)`): Marks the primary action, focused controls, expected output, explanatory links, and the selected appearance option. The theme selector offers green, blue, violet, and amber in both modes.

### Neutral
- **Page and Panel** (`var(--page)`, `var(--panel)`): Establish the outer workspace and the main white or dark container surface.
- **Inset Surface** (`var(--surface)`, `var(--surface-raised)`): Groups amount entry, network status, and secondary controls against the panel.
- **Ink and Muted Text** (`var(--ink)`, `var(--muted)`, `var(--quiet)`): Carry primary values, explanatory labels, and supporting notes in descending emphasis.
- **Fine Divider** (`var(--border)`): Separates the header, amount fields, quote rows, and balance records.
- **Settlement States** (`var(--positive)`, `var(--negative)`): Distinguish confirmed, failed, and expired transaction states from the selected theme accent.

### Named Rules
**The Accent Follows Attention Rule.** Use the selected theme accent for primary actions, selected appearance choices, expected output, focus, and contextual links; keep success and failure colors semantic.

**The Ledger Divider Rule.** Use one-pixel dividers and neighboring neutral surfaces to separate quote and balance records without decorating each row as a separate card.

## Typography

**Display Font:** None is defined; the page title inherits the body stack.
**Body Font:** The same system-first Korean sans-serif stack.
**Label/Mono Font:** `SFMono-Regular`, `Menlo`, `Consolas`, `monospace` for quantities, balances, fees, and transaction signatures.

**Character:** Headings and interface copy remain direct and quiet in the same sans-serif family. Monospaced, tabular values give the quote and settlement details a compact ledger readout.

### Hierarchy
- **Headline** (600, 23px, line-height 1.3; 21px on narrow screens): The plain Korean page title.
- **Title** (600, 16–17px, line-height 1.4): Swap, pool, and activity panel headings.
- **Body** (400, 14px, line-height 1.5): Explanations and receipt copy; secondary notes use 13px.
- **Label** (500, 12–13px): Field labels, table terms, balances, and status.
- **Amount** (500, 26–28px, line-height 1.2): Entry and expected output; expected output and supporting values use tabular figures. Small settlement values and signatures use the monospace stack at 11–13px.

### Named Rules
**The One Number Voice Rule.** Keep quantities tabular; use the monospace stack for quote values, balances, fees, and signatures, with the token name kept explicit wherever direction can change.

## Layout

Use a centered workspace capped at 86rem with 1.5rem desktop side gutters. The swap panel and narrower right rail form a 1.7:0.9 grid with a 24px gap; the rail has a 300px minimum. Keep the introduction compact above the workspace, then stack pool and recent activity in the rail.

At 760px and below, collapse the workspace to one column, reduce the gap to 16px, and set panel padding to 20px. At 420px and below, use 12px side gutters, 16px panel padding, tighter navigation controls, and smaller amount typography. The layout has no decorative hero region; the swap form remains the main working surface.

## Elevation & Depth

Cards and fields are flat at rest. Borders and tonal surface changes provide most separation; soft shadows appear on the appearance menu and dialogs, with a dark backdrop when a dialog is open.

### Shadow Vocabulary
- **Appearance Menu** (`0 12px 30px rgba(9, 16, 11, 0.18)`): Separates the open theme and mode menu from the header.
- **Dialog** (`0 12px 36px rgba(0, 0, 0, 0.18)`): Gives the review and completion dialogs enough lift above the workspace.

### Named Rules
**The Outline-First Depth Rule.** Use tonal grouping and thin borders for resting surfaces; reserve soft shadows for the open appearance menu and dialogs.

## Shapes

The form language is compact and gently rounded: controls use 8px corners, main panels and dialogs use 12px, and amount inputs remain near-square at 4px. Small token marks use a 5px radius; the completion mark and theme swatches are circular. Thin borders define edges without heavy outlines.

## Components

### Buttons
- **Shape:** Compact rounded controls (8px radius).
- **Primary:** Theme accent with on-accent text; 42px minimum height and 9px 14px padding.
- **Hover / Focus:** Primary action brightens slightly on hover. Keyboard focus uses a 2px theme-colored outline with a 3px offset.
- **Secondary:** Ink text on a neutral surface with a thin border; hover shifts to the raised surface.
- **Text Action:** A transparent 32px control in the theme accent; hover uses the soft accent surface.
- **Disabled:** Primary and secondary buttons use quiet text and neutral raised surfaces.

### Chips
- **Style:** Network status is a compact neutral bordered badge with a 7px state dot. Appearance choices use a neutral surface, thin border, and 7px corners.
- **State:** The chosen mode or accent receives theme-colored text and border, a soft accent fill, and an inset 1px accent ring.

### Cards / Containers
- **Corner Style:** 12px for the main swap, pool, and activity panels.
- **Background:** Theme-aware panel surface; inset amount entry uses the secondary surface.
- **Shadow Strategy:** Flat at rest; see Elevation & Depth for the two overlay shadows.
- **Border:** One-pixel theme-aware border.
- **Internal Padding:** 24px desktop, 20px below 760px, and 16px below 420px.

### Inputs / Fields
- **Style:** Amount entry sits on an inset neutral surface with a one-pixel border, 8px corners, and large tabular text.
- **Focus:** Theme-colored 2px focus outline with a 1px offset on the input itself.
- **Error:** Invalid amount text changes to the semantic negative color.

### Navigation
- **Style:** A compact top bar with product mark, appearance control, network status, and wallet action; the brand is 17px and semibold on desktop.
- **Responsive:** Navigation controls tighten at 420px; the brand reduces to 15px and the appearance control to 34px.

### Swap Ledger
The signature surface pairs a send amount with expected output, separated by the A↔B direction control. Fee, slippage limit, and minimum output sit in compact label/value rows; pool reserves and transaction status reuse the same ledger alignment.

## Do's and Don'ts

### Do:
- **Do** use the selected accent for primary actions, focus, selected appearance choices, expected output, and contextual links.
- **Do** align quote and reserve values in tabular numerals and keep token units explicit.
- **Do** distinguish estimates from confirmed receipts through labels and transaction status.

### Don't:
- **Don't** style title words as glossary links; the page title stays plain.
- **Don't** present an estimate as confirmed output or test-network tokens as real asset value.
- **Don't** replace the visible fee, slippage, and minimum-output rows with a single decorative price.
