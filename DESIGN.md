---
name: Mint Ledger Workstation
description: A dense open-source index rendered as a mint graph-paper operations ledger.
colors:
  ink: "#111411"
  warm-paper: "#fffefa"
  mint-canvas: "#cfe7d7"
  mint-deep: "#acd3bc"
  status-green: "#278d4b"
  status-green-dark: "#176536"
  signal-amber: "#f2a72b"
  alert-red: "#c9363d"
  muted-ink: "#4b594f"
  rule: "#172019"
typography:
  display:
    fontFamily: "Georgia, 'Noto Serif TC', serif"
    fontSize: "clamp(26px, 2.8vw, 41px)"
    fontWeight: 900
    lineHeight: 0.98
    letterSpacing: "-0.03em"
  headline:
    fontFamily: "Georgia, 'Noto Serif TC', serif"
    fontSize: "clamp(24px, 2.2vw, 33px)"
    fontWeight: 900
    lineHeight: 1.05
    letterSpacing: "-0.025em"
  title:
    fontFamily: "Georgia, 'Noto Serif TC', serif"
    fontSize: "clamp(19px, 1.8vw, 23px)"
    fontWeight: 900
    lineHeight: 1.05
    letterSpacing: "-0.02em"
  body:
    fontFamily: "'Trebuchet MS', 'Noto Sans TC', sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.7
  label:
    fontFamily: "'Courier New', monospace"
    fontSize: "14px"
    fontWeight: 800
    lineHeight: 1.4
    letterSpacing: "0.06em"
rounded:
  square: "0"
components:
  workspace-rail-item:
    backgroundColor: "{colors.warm-paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.square}"
    padding: "10px 9px"
  workspace-rail-item-active:
    backgroundColor: "{colors.signal-amber}"
    textColor: "{colors.ink}"
    rounded: "{rounded.square}"
    padding: "10px 9px"
  search-input:
    backgroundColor: "{colors.warm-paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.square}"
    padding: "9px 40px 9px 36px"
  filter-chip:
    backgroundColor: "{colors.warm-paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.square}"
    padding: "7px 10px"
  filter-chip-active:
    backgroundColor: "{colors.ink}"
    textColor: "#ffffff"
    rounded: "{rounded.square}"
    padding: "7px 10px"
  repository-card:
    backgroundColor: "{colors.warm-paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.square}"
    padding: "0"
  action-primary:
    backgroundColor: "{colors.status-green}"
    textColor: "#ffffff"
    rounded: "{rounded.square}"
    padding: "12px 9px"
  action-secondary:
    backgroundColor: "{colors.signal-amber}"
    textColor: "{colors.ink}"
    rounded: "{rounded.square}"
    padding: "12px 9px"
---

# Design System: Mint Ledger Workstation

## Overview

**Creative North Star: "Mint Ledger Workstation"**

This is an operate-mode interface shaped like a compact physical index: a mint graph-paper work surface holds stark warm-paper records, hard black rules, clipped labels, and status-colored controls. The mood is retro-enterprise and workmanlike rather than nostalgic decoration; every expressive choice reinforces scanning, selection, and inspection.

Desktop composition is deliberately dense and architectural: a workspace rail, central index, and detail sheet remain simultaneously legible. On narrower screens, the same world compresses into a horizontal workspace rail and a focused detail drawer, preserving the feeling of moving through a working ledger rather than browsing a generic card grid.

**Key Characteristics:**

- Mint graph-paper canvas with opaque or lightly translucent mint work regions.
- Warm-paper records bounded by heavy, near-black rules.
- Hard offset shadows that make controls and records feel physically indexed.
- Georgia display faces, Trebuchet UI copy, and Courier metadata.
- Green for verified actions, amber for active selection, and red reserved as an alert accent.
- Dense desktop triage with a deliberate mobile detail-drawer transition.

## Colors

The palette combines institutional mint and warm paper with ink-heavy structure and small, functional status accents.

### Primary

- **Status Green** (`status-green`): marks the brand stamp and the primary outbound action.
- **Deep Status Green** (`status-green-dark`): strengthens selected-record shadows and the primary-action hover state.

### Secondary

- **Signal Amber** (`signal-amber`): identifies active navigation and filters, index tabs, focus rings, and text selection.

### Tertiary

- **Alert Red** (`alert-red`): the system's reserved warning accent; keep it scarce so it retains urgency.

### Neutral

- **Ink** (`ink`): primary text, dark controls, and the ledger field.
- **Rule** (`rule`): structural borders and graph-paper lines.
- **Warm Paper** (`warm-paper`): cards, sheets, fields, and most control faces.
- **Mint Canvas** (`mint-canvas`): the application ground and translucent work regions.
- **Deep Mint** (`mint-deep`): scrollbar tracks and copied-action feedback.
- **Muted Ink** (`muted-ink`): metadata and explanatory secondary text.

### Named Rules

**The Status Has Meaning Rule.** Green confirms or advances, amber selects or focuses, and red stays reserved for genuine alerts.

**The Paper-on-Mint Rule.** Primary reading surfaces are warm paper placed on the mint work canvas; do not flatten the interface into one continuous white field.

## Typography

**Display Font:** Georgia (with Noto Serif TC and serif fallbacks)  
**Body Font:** Trebuchet MS (with Noto Sans TC and sans-serif fallbacks)  
**Label/Mono Font:** Courier New (with monospace fallback)

**Character:** Heavy serif titles give every repository the authority of a catalogued record. Compact sans-serif copy stays practical, while monospaced labels, URLs, counts, and statuses supply the ledger's machine-readable rhythm.

### Hierarchy

- **Display** (`display`): repository names in the detail sheet; the tightest leading and largest responsive scale.
- **Headline** (`headline`): the page title in the sticky top bar.
- **Title** (`title`): repository names in index records.
- **Body** (`body`): the long-form project brief in the detail sheet.
- **Label** (`label`): metadata, record numbers, counts, statuses, URLs, and uppercase operational captions.

### Named Rules

**The Three-Voice Rule.** Serif names the record, sans-serif explains it, and monospace indexes it; do not substitute one voice for another.

**The Dense Label Rule.** Operational labels remain small, heavy, and usually uppercase, with spacing used to clarify their function rather than to make them decorative.

## Layout

The desktop shell is a two-row, three-column workstation: a 194px workspace rail, a flexible index with a 440px minimum, and a 330–430px detail pane beneath a 74px top bar. The rail and top bar stay pinned; the filter strip sticks below the top bar; the detail content remains sticky at a 94px offset. The 22px square graph grid unifies the full canvas.

At 1040px, the rail contracts to 176px and the detail pane to 330px. At 860px, the shell becomes a 142px rail plus the central index; detail moves into a full-screen drawer that slides from the right and traps focus while open. At 620px, the page becomes a single vertical flow: navigation changes into a horizontally scrollable rail, the top bar stacks, the random action hides, cards collapse to one column, and detail becomes a left-anchored drawer capped at 390px.

Spacing is compact and task-driven. Records use 13px inter-item gaps; filter chips use 7px gaps; the detail stack uses 17px gaps. Reading surfaces carry 16–20px internal padding while labels and actions stay tighter.

**The Three-Zone Rule.** On desktop, preserve rail, index, and detail as visibly distinct working zones separated by structural rules.

**The Drawer Continuity Rule.** Below the desktop breakpoint, detail becomes a modal drawer without changing its content hierarchy or action order.

## Elevation & Depth

Depth is structural, not atmospheric. Most interactive surfaces use opaque, hard offset shadows that resemble stacked paper or raised mechanical keys. The detail sheet alone combines a soft ambient layer with the same hard offset edge, separating the primary reading surface without leaving the physical ledger metaphor.

### Shadow Vocabulary

- **Record Lift** (`4px 5px 0 rgba(17,20,17,.82)`): default repository-card elevation.
- **Control Lift** (`3px 4px 0 #172019`): rail items and action controls.
- **Selected Lift** (`5px 6px 0 #176536`): the chosen repository record.
- **Hover Lift** (`7px 8px 0 #172019`): repository records after a two-pixel up-left translation.
- **Sheet Ambient** (`5px 7px 16px rgba(17,20,17,.14)`): the detail sheet's only soft shadow, paired with a hard rule-colored offset.

### Named Rules

**The Offset-Is-Structure Rule.** Use hard shadows to explain stacking and pressability; soft shadow is reserved for the detail sheet.

**The Up-and-Left Rule.** Hovered physical controls move one or two pixels up-left while their offset shadow grows in the opposite direction.

## Shapes

The form language is square and ruled. Controls, fields, chips, records, sheets, and tags use zero corner radius with 1.5–2px borders. Small rectangular tabs may overlap a parent edge, and the selected record gains a thick green bar along its left side. Circles appear only inside line icons, never as container silhouettes.

**The No-Rounding Rule.** Keep interactive and reading surfaces square; rounded cards, pills, and soft capsule navigation do not belong in this system.

## Components

### Buttons

- **Shape:** square with a 2px structural border and compact, heavy label.
- **Primary:** green face, white text, two-column detail-action placement, and a hard rule-colored offset shadow.
- **Secondary:** amber face, ink text, and the same geometry as primary so hierarchy comes from color rather than size.
- **Hover / Focus:** action buttons rise by one pixel on hover; global keyboard focus uses a three-pixel amber outline with a three-pixel offset.
- **Utility:** the random-action button uses an ink face, white uppercase text, and a green hard shadow; its hover darkens to deep green.

### Chips

- **Style:** square warm-paper controls with a 1.5px rule, compact uppercase text, and 7px by 10px padding.
- **State:** hover shifts to a faint gray-green; active chips invert to ink and white with a small amber offset shadow.

### Cards / Containers

- **Corner Style:** square, never rounded.
- **Background:** warm paper for repository records and the detail sheet; the selected record shifts to a very pale green-white.
- **Shadow Strategy:** repository records use structural offset lift; the detail sheet adds the sole ambient layer.
- **Border:** 2px rule with a 1.5px internal footer divider.
- **Internal Padding:** record body uses 14px 13px 10px; the footer uses 8px 13px; the detail sheet uses 20px, reducing to 16px at narrower widths.

### Inputs / Fields

- **Style:** the search field is warm paper with a 2px rule, zero radius, a left search glyph, and a right keyboard-shortcut keycap.
- **Focus:** the global amber focus outline remains outside the hard shadow so keyboard position is unmistakable.
- **Behavior:** `/` moves focus to search; filtering updates the index live.

### Navigation

The workspace rail uses stacked paper buttons with icons, labels, and ink count blocks. Active navigation turns amber without changing geometry. On mobile the same buttons become a horizontal, overflow-scrolling strip; their language and state treatment remain unchanged.

### Repository Record

The signature record combines an overlapping amber index tab, heavy serif project name, monospaced source metadata, a ruled footer, category tags, and an inspect cue. Selection adds a green left rule and green offset shadow; hover lifts the entire record up-left.

### Detail Sheet and Index Ledger

The detail sheet is the focused reading plane: oversized serif record name, two-column metadata, bilingual description, then paired actions. Beneath it, the inverse ink ledger presents system status in monospaced rows with bright green state values.

## Do's and Don'ts

### Do:

- **Do** preserve the mint graph-paper canvas behind discrete warm-paper working surfaces.
- **Do** use 1.5–2px dark rules and hard offset shadows to communicate hierarchy and interactivity.
- **Do** keep serif, sans-serif, and monospace roles distinct according to the Three-Voice Rule.
- **Do** maintain the desktop rail–index–detail relationship and the mobile horizontal-rail–detail-drawer relationship.
- **Do** retain visible keyboard focus, meaningful pressed states, and reduced-motion behavior.

### Don't:

- **Don't** round cards, fields, chips, or buttons into friendly consumer-app capsules.
- **Don't** replace the physical offset shadows with diffuse glassmorphism, gradients, or generic floating cards.
- **Don't** use green, amber, or red as arbitrary decoration; each accent carries status meaning.
- **Don't** loosen the interface into oversized empty space that breaks the compact ledger rhythm.
- **Don't** hide the selected record or detail context behind color alone; preserve the left rule, pressed state, and explicit drawer behavior.
