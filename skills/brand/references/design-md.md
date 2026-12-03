# Writing DESIGN.md

How `brand/DESIGN.md` changes, its tokens, its prose and its template, and the CSS variables Studio
makes from it. Read it before you change DESIGN.md.

## Contents
- Changing it
- Tokens
- Prose
- DESIGN.md template
- CSS variables

## Changing it

The guide changes only through `metamorfiles_change_guide`, so every value lands where it belongs
and the file never holds an error: each change sets or removes one token, or writes one section's
words, and Studio applies a call's changes in order, all or none, checking the whole guide before
it writes anything. A colour is set as a reference to one the guide already has
(`{colors.paper}`), which Studio writes as its value, so no value is typed twice; a colour new to
the guide is set as its hex.

`metamorfiles_change_guide { changes: [{ do: "set", key: "colors.primary", value: "{colors.clay}" }, { do: "set", key: "typography.display", value: { fontFamily: "Fraunces", fontSize: "64px", fontWeight: 400, lineHeight: 1.02, letterSpacing: "-0.015em" } }, { do: "set", key: "rounded", value: { lg: "18px", full: "9999px" } }, { do: "section", name: "Overview", text: "Lumen makes calm, specific skincare for a two-minute morning." }] }`

A section is sent whole, without its heading, and takes its place in the file's order; empty text
removes it. The result is the guide as written, its check and, in a new brand, what it still needs.

**In a new brand, Studio writes what the steps decided** and keeps it so: `name`, the chosen
direction's palette under its colours' names, `fonts` (the direction's faces and the chosen logo's,
`logo: true`), `logos` (each final file in `brand/logos/` under its version's name, on the ground
its logo tool was given, the mark marked) and `assets` (the library from the seeds kept, the
mascot's folder from its sheet), each role's text colour (`on-primary`, measured) and `description`
(Messaging's one line). Its first colour stands as `primary` until you set the roles. A change to any
of these is refused with what changes it. The team sets everything else: the roles and any colour
the palette lacks, `typography`, `rounded`, `spacing`, a mark's `profile` and `icon`
(`logos.mark.profile`), a folder's `title` and `note` (`assets.refs.title`), and every section.

## Tokens

- **`colors`**, hex, in two layers:
  - the source's own names for its palette (`paper`, `ink`, `clay`);
  - the role keys every design.md tool expects: `primary`/`on-primary` (the main brand and action color, as in Material 3, shadcn and Stitch), `secondary`/`on-secondary`, `tertiary`, `background`/`on-background`, `surface`/`on-surface`, `outline` and `error`. A role is set as a reference to its brand color (`{colors.ink}`), and Studio writes that color's value.
  - Text colors are `on-<surface>` (Material's naming), never `<surface>-foreground`. From shadcn, map by the source's own meaning: `--background` → `background`, `--foreground` → `on-background`, `--card` → `surface`, `--card-foreground` → `on-surface`, `--primary-foreground` → `on-primary`, `--muted-foreground` → `on-muted`, `--border` → `outline`, `--destructive` → `error`.
  - A dark theme the brand defines (a `.dark` block) becomes a group with the same names: `colors.dark.paper`, `colors.dark.primary`.
  - Numeric scales stay scales (`blue-50` … `blue-900`).
- **`typography`**: the roles the source actually uses (such as `display`, `headline-lg`, `body`, `label`, `code`), in px as the source defines them (1rem is 16px). `lineHeight` unitless or in px, `letterSpacing` in em. Only the spec's properties: fontFamily, fontSize, fontWeight, lineHeight, letterSpacing, fontFeature and fontVariation. Letter case goes in `casing`.
- **`rounded`** and **`spacing`**: as the source defines them, whole scales. When the source shows only one or two steps, derive the rest around them; when the brand truly has none (square corners everywhere), list the key in `omitted` with a reason. Only colors, typography, spacing, rounded and components can be omitted.
- **`components`**: only usage pairs you observed, such as `button-primary`, `card`, `band` or `badge-winner`, with `backgroundColor`, `textColor`, `typography`, `rounded` and `padding`. Reference tokens (`"{colors.primary}"`); use a literal value only when the source hardcodes one.
- **`fonts`** (Studio): every family the roles use, with its local file (relative to `brand/`) and weight range; the face the logo is set in with `logo: true`.
- **`logos`** (Studio): each file with the `background` it's made for (a token reference); the brand's mark alone (its symbol or monogram) with `mark: true`, since the kit's profile picture and site files are composed from it; with none, Studio uses the main logo. A translated brand keeps Studio's placement of it, unless its guidelines define one: then each use's composition (`profile` and `icon`) is set as they give it.
- **`casing`** (Studio): the letter case a role is set in, when the brand's own sources set one: `upper`, `lower` or `title`, such as `display: upper` for headlines in capitals (a site's `text-transform`, or copy typed in capitals). A brand made from a brief sets none: each piece sets its own case.
- **`assets`** (Studio): list an imagery folder only for imagery the brand has, or that the user had the team make. The brand's asset folders under `brand/`, each drawn as a frame of the brand board: `{ folder, kind, title, note?, anchors? }`, the kind one of `imagery` (photos or drawings, whole and framed, with the `anchors` that set its look marked), `character` (a mascot's turnaround and poses), `icons`, `pattern` and `in-use` (mockups of the brand on its objects, never imagery). Without it, `brand/refs/` is the brand's imagery, so anything else (a share image, screenshots) stays in `brand/sources/`. Each folder is shown whole on pages of its own, and the about page shows the first imagery folder's first anchor.

Never write vmin, vw or any image-frame size in DESIGN.md. Studio adapts the brand to each image: the body size becomes the frame's body size (`--brand-type-base`, 3vmin), and every other size, radius and space keeps its ratio to it.

## Prose

- The prose is the copywriter's: write every section with the `copywriting` skill (Overview, Colors, Typography, Logo, Imagery, Voice and Messaging), as the brand's guideline. A later change to a section, whatever prompts it (a check's warning, a review's fix, the user's word), is written the same way: as the guideline, in the section that owns it.
- The spec's sections, in order, only those the brand has: Overview, Colors, Typography, Layout, Elevation & Depth, Shapes, Components, Do's and Don'ts.
- Then Studio's sections: Logo, Imagery, Voice, Messaging, Audience. Imagery describes the brand's own pictures, or those the imagery step made; a brand with neither has no Imagery section.
- Describe what the brand is. Do's and Don'ts and Layout hold only rules from guidelines a brand was brought in with, quoted as theirs and kept short, never brand facts such as claims, prices or awards; a brand made from a brief has neither.

## DESIGN.md template

```md
---
version: alpha
name: Lumen Skincare
description: Calm, specific skincare for a short morning routine.
colors:
  paper: "#f6f1ea"
  ink: "#1f1a17"
  clay: "#c9785b"
  primary: "#c9785b"
  on-primary: "#1f1a17"
  background: "#f6f1ea"
  on-background: "#1f1a17"
typography:
  display: { fontFamily: Fraunces, fontSize: 64px, fontWeight: 400, lineHeight: 1.02, letterSpacing: -0.015em }
  body: { fontFamily: Inter, fontSize: 17px, fontWeight: 400, lineHeight: 1.5 }
  label: { fontFamily: Inter, fontSize: 12px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 0.12em }
rounded:
  lg: 18px
  full: 9999px
omitted:
  - section: spacing
    reason: The brand defines no spacing scale.
components:
  button-primary: { backgroundColor: "{colors.primary}", textColor: "{colors.on-primary}", typography: "{typography.label}", rounded: "{rounded.full}" }
fonts:
  - { family: Fraunces, file: fonts/Fraunces.woff2, weight: 100 900 }
  - { family: Inter, file: fonts/Inter.woff2, weight: 100 900 }
assets:
  - { folder: refs, kind: imagery, title: Photographs, anchors: [serum-morning.jpg] }
logos:
  primary: { file: logos/logo.svg, background: "{colors.background}" }
  mark: { file: logos/mark.svg, background: "{colors.background}", mark: true }
---

## Overview
## Colors
## Typography
## Layout
## Components
## Do's and Don'ts
## Logo
## Imagery
## Voice
## Messaging
## Audience
```

## CSS variables

The tokens become CSS variables in `brand/brand.css`:
- `--brand-<color>`, such as `--brand-on-primary`; grouped colors join with a dash, like `--brand-dark-paper`;
- `--brand-<role>-font`, `-size`, `-weight`, `-line-height`, `-tracking` and `-case` (from `casing`); `--brand-font` and `--brand-font-display` for the body and display families;
- `--brand-radius-<name>` and `--brand-space-<name>`;
- `--brand-<component>-background`, `-text`, `-radius` and `-padding`;
- Studio's frame values: `--brand-type-base`, `--brand-unit` (one source px), `--brand-safe-margin` and `--brand-gap`.
