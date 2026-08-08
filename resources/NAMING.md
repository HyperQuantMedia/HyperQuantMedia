# Asset naming convention

How every file under `resources/` is named, and why. Applies to `Company/` and `Projects/`.

The point of a filename here is to answer *"is this the one I need?"* without opening the file.
Everything below follows from that.

## Contents

- [The grammar](#the-grammar)
- [Rules](#rules)
- [Project icon ladders](#project-icon-ladders)
- [Folders](#folders)
- [Worked examples](#worked-examples)
- [Reserved for later](#reserved-for-later)
- [Compliance](#compliance)

---

## The grammar

```
{class}-{subject}-{variant}-{state}-{WxH}.{ext}
```

| Slot | Values | Required |
|---|---|---|
| `class` | `logo` · `artwork` · `banner` · `canvas` · `app-icon` | yes |
| `subject` | `mark` · `wordmark` · `lockup`, or the surface it is for (`github`, `linkedin`) | yes |
| `variant` | treatment or transform: `cosmic-v2`, `steel`, `rot90ccw`, `padded` | no |
| `state` | `transparent` | no |
| `WxH` | true pixel dimensions | yes |

---

## Rules

### 1. `-transparent` means no background. Absent means a background is baked in.

One binary axis, and both states are readable from the name. This marks the common case as well
as the rare one, on purpose: a name that only labels the exception forces you to open the file to
learn which case you are in, which is the thing this document exists to prevent.

### 2. Never name a ground.

Not `-on-white`, not `-on-navy`, not `-wbg`. A colour word cannot survive two shades of the same
colour, and a gradient has no name at all — `-on-cosmic-gradient-v3` is a filename pretending to
be a palette. There is no palette document to reference, so filenames must not imply one.

### 3. A baked background is a legitimate logo deliverable.

Word documents, email signatures, print, anything that cannot carry alpha. Such a file is still
`logo`. Reach for `artwork` only when the composition itself is the deliverable and the mark is a
component of it.

### 4. The size is last, is `WxH`, and is true.

Never a lineage number. `logo-mark-1024-cosmic-V2.png` is 1254x1254 — the `1024` there records
where the artwork came from and reads as a size, which is the worst kind of wrong: confidently
specific and false.

### 5. No spaces.

Kebab-case throughout; `_` only before the size in project ladders. Spaces break URLs, shell
paths and every script that touches them without quoting.

### 6. `-Final` records a choice. Vague status words do not.

**`-Final` is meaningful and is kept.** It marks the variant that was *selected* out of the
candidates that were generated alongside it — the same job `-v2` does from the other side. It is a
decision written into the name, not a guess about the future.

Banned instead: `new`, `old`, `latest`, `version`, `final2`, `FINAL-FINAL`. Those record nothing;
they are a timestamp someone was too rushed to look up.

### 7. Iterations are `-v2`, lowercase.

Only where every iteration is deliberately kept. If an older one is not worth keeping, delete it —
a numbered series nobody chose is not history, it is clutter.

### 8. Sources live in `Source/`. Templates are `-template`.

`.psd`, `.ai` and other editables never sit beside their exports. An empty layout is a template,
which is a thing; `-empty` describes a file that failed to save.

### 9. Folders are capitalised; platform folders match the platform's own spelling.

`LinkedIn`, `Source`, `Company`, `Projects`. Case matters: on a case-insensitive filesystem a
drifted folder looks identical and on a case-sensitive checkout it is a *different folder*, so the
files land somewhere the standard does not name.

### 10. A full ladder where an icon is actually rendered; uniformity elsewhere.

The ladder exists to feed a surface — a window, a taskbar, a tab, an installer. A project with no
interface has nothing to feed, and Quartermaster is one: its ladder is worth generating for
uniformity, not because anything reads it. Say which of the two reasons applies before spending
effort on a gap.

The rule is per **icon subject**, not per project: a project may hold several subjects, and a
one-off illustration is not an icon and owes no ladder at all.

---

## Project assets

A project folder holds one or more **subjects**. It is not one asset per project — NibbleBloom
carries both the HQM monogram in its own confectionery dress *and* the game's own paw mark, and
Quartermaster carries the platform plus IconForge plus LightSpeed.

```
{owner}[-{subject}]_{W}x{H}.{ext}
```

- **`owner`** — `HQM` for the company's own mark, or the brand's name when the mark belongs to
  that brand.
- **`subject`** — omitted when the asset *is* the owner's primary mark; present when it is a
  particular one.

**The owner slot says what the file is for:**

| Pattern | Meaning |
|---|---|
| `HQM-{Product}` | the **company** logo / splash-screen version for that product |
| `{Product}` | the **product's own** icon or splash image |

For an HQM tool those collapse — the company mark *is* the product icon, so `HQM-Warpgate` is the
ladder. For a game they are two different assets living side by side:

```
NibbleBloom-Final_1024x1024.png      the game's icon
HQM-NibbleBloom.png                  the company logo in NibbleBloom's dress, for its splash
HQM-IconForge-Final_256x256.png      an HQM tool: company mark and product icon are the same file
```

**A game's own mark carries no HQM prefix, deliberately.** NibbleBloom and Veins of Nexus are
audience-facing brands. The company mark still appears in their folders — as the splash version —
which is exactly why `owner` has to be a slot rather than a per-project rule.

### The icon ladder

Required of every subject that is an **icon**. Not of one-off artwork — a splash or a key
illustration is sized for its surface and has no ladder to be missing.

```
{owner}[-{subject}]_{W}x{H}.{png|bmp|ico}    one per rung, three formats
{owner}[-{subject}].png                       the 1024 master
{owner}[-{subject}].ico                       multi-size
```

**Rungs:** 16, 32, **48**, 64, **96**, 128, 256, 512, 1024 — nine, each as `.png` (RGBA), `.bmp`
(RGB, flattened) and `.ico` (single size). Plus the two unsuffixed files. **29 files.**

**The BMP flatten colour is per subject, not global.** Warpgate and Astra flatten onto black,
DocuTale and Veins of Nexus onto white, NibbleBloom onto an off-white. Match the subject's existing
BMPs when adding a rung; imposing one colour would silently restyle half the tree. If it is ever
standardised, that is a deliberate re-export, not a naming change.

48 and 96 were added to the ladder after most projects were first exported, so a folder without
them is **behind**, not deliberately lean. IconForge and NibbleBloom are the two that are current;
everything else lags by at least the 48 rung.

The multi-size `.ico` has its own ladder and it is deliberately different from the file ladder:
16/32/48/64/128/256, stopping at 256.

**Ladders do not use `-transparent`.** Inside a ladder the extension already carries the state —
`.png` is RGBA, `.bmp` is flattened RGB — so the token would repeat what the extension says on a
hundred files. This is the only exemption from rule 1.

Note that a fully opaque `.png` in a ladder is **not** automatically a defect: an icon designed
full-bleed has no silhouette to cut out. Polaris is 0% clear and Afterglow 2.2% (its rounded
corners) because both are square badges; Warpgate is 61% clear because it is a cut-out. What *is*
a defect is a `.bmp` that still carries an alpha channel, since the BMP rung exists to be the
flattened one.

---

## Folders

```
resources/
  Company/
    Source/                     .psd and other editables
    Github/                     renditions for that surface
    LinkedIn/
    logo-*.png                  the logo library itself
  Projects/{Project}/           one icon ladder per project
    Source/
  NAMING.md                     the standard
  COMPLIANCE.md                 what currently diverges from it
```

A file with a background baked in for a *specific surface* belongs to that surface's folder and is
named for it — `banner-github-1280x640.png`, not for whatever is behind the mark. This is what
keeps gradients and near-identical navies out of filenames entirely: those files were never logo
files to begin with.

---

## Worked examples

```
logo-mark-transparent-512x512.png                 the mark, no background
logo-wordmark-transparent-1089x512.png            the wordmark, no background
logo-wordmark-1089x512.png                        the wordmark, background baked in
logo-mark-cosmic-v2-transparent-1254x1254.png     cosmic treatment, background removed
artwork-mark-cosmic-v2-1254x1254.png              the full cosmic piece
logo-mark-rot90ccw-skewed-steel-512x256.png       rotated, skewed, steel treatment
banner-github-1280x640.png                        rendition for a surface
banner-github-template-1280x640.png               the empty layout
app-icon-64x64.png                                company app icon
HQM-Warpgate_256x256.png                          project icon
HQM-Warpgate.ico                                  project multi-size icon
```

---

## Reserved for later

**`-light` / `-dark`** are reserved for artwork colourway variants, if light and dark UX versions
are ever shipped. They describe *the logo*, never the ground behind it. Not in use — do not
repurpose them for backgrounds.

---

## Compliance

The tree does not conform yet. This document is the target; what currently breaks it is recorded
separately in [COMPLIANCE.md](COMPLIANCE.md), so the standard stays readable as a standard and the
backlog can be worked down without editing it.
