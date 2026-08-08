# Naming compliance — what currently breaks the convention

Audit of every file under `Company/` and `Projects/` against [NAMING.md](NAMING.md).
Measured 2026-08-09 by reading each file's real dimensions, colour mode and alpha channel — not by
reading its name.

Keep this file up to date instead of editing the standard. The standard is the target; this is the
distance from it.

## Contents

- [Summary](#summary)
- [Company](#company)
- [Projects](#projects)
- [Blocked on a human answer](#blocked-on-a-human-answer)
- [Not violations](#not-violations)
- [Cross-repo links a rename would break](#cross-repo-links-a-rename-would-break)

---

## Summary

| Area | Files | Conforming |
|---|---|---|
| `Company/` | 40 | **0** |
| `Projects/` | 241 | 58 (IconForge and NibbleBloom ladders) |

**Fixed 2026-08-09:** Astra's BMPs were RGBA and are now flattened RGB; the missing 48 rung was
added to Afterglow, Warpgate, Polaris, DocuTale and Veins of Nexus. Eight of ten icon subjects now
carry a complete nine-rung ladder.

Everything remaining is a naming issue, not a pixel one.

---

## Company

**Renamed 2026-08-09: 37 of 40 files now conform.** All moves via `git mv`, so history follows.
Every image reopened cleanly afterwards and byte sizes were checked against `HEAD` to confirm
each file landed at its intended name.

Three files were deliberately left, each for a stated reason:

| File | Why it was left |
|---|---|
| `Github/banner-github-1280x640-Final.jpg` | embedded by exact path in **two** READMEs, one in another repo |
| `logo-mark-1024 - 90 -anticlock-skewed-steel.png` | hardcoded absolute path in `HQM-Warpgate/design/archive/_composite.js` |
| `logo-mark-transparent.png` | unidentified — see below |

Also deferred: the folder case fixes `Github/` -> `GitHub/` and `linkedIn/` -> `LinkedIn/`. Harmless
on Windows, a 404 on GitHub's case-sensitive servers, and both READMEs embed the current casing.
All four deferrals are one batch: do them together with the cross-repo README edit.

### `logo-mark-transparent.png` — still unnamed

Measured against its neighbours, it is a genuinely distinct asset, not a duplicate:

| File | Content box | Clear | Distinct colours |
|---|---|---|---|
| `logo-mark-transparent-512x512.png` | 440x512 | 44.1% | 555 |
| `logo-mark-transparent.png` | 331x382 | 68.6% | **33** |
| `logo-mark-padded-transparent-1024x1024.png` (scaled to 512) | 386x448 | 56.7% | 1478 |

33 colours against 555 means it is flat-filled where the others are anti-aliased, and its content
box is smaller and centred. It is not the padded variant either — 76% of pixels differ. Something
was deliberately made here; nothing records what. Name it and it can be renamed in one move.

### Found while renaming

`banner-github-Final-1280x640.webp` and `banner-github-clean-Final-1280x640.webp` are
**byte-identical** (210690 each). Whatever `-clean` distinguishes, it does not survive into webp —
the PNG pair does differ (1409365 against 1370127). One of the two webp files is redundant.

---

## Projects

### Incomplete ladders

Against the nine-rung standard, 29 files.

| Subject | Files | Missing | Note |
|---|---|---|---|
| HQM-Afterglow-Final | 29 | — | complete |
| HQM-DocuTale-Final | 29 | — | complete |
| HQM-IconForge-Final | 29 | — | complete |
| HQM-Polaris-Final | 29 | — | complete |
| HQM-Warpgate-Final | 29 | — | complete |
| NibbleBloom-Final | 29 | — | complete |
| VeinsOfNexus-Final | 29 | — | complete |
| HQM-LightSpeed-Final | 26 | 512 | **archiving soon — leave it** |
| HQM-Astra-Final | 17 | 16, 48, 512, `.ico` at 1024 | |
| HQM-Quartermaster-Final | 9 | every `.bmp` and `.ico`, 48, the multi-ico | no interface; uniformity only |

Astra and Quartermaster are the two left. Neither is urgent: Quartermaster has no interface, and
Astra's missing rungs were never asked for by a real surface.

### Other

- `HQM-NibbleBloom.png` carries no size. As the company splash version it owes no ladder, but
  rule 4 still wants `_1024x1024`.
- Folder `Lightspeed/` against project name **LightSpeed**. The filenames are right; the folder
  disagrees. Moot once the project is archived.

---

## Blocked on a human answer

1. **`logo-mark-transparent.png` vs `logo-mark-512.png`** — both 512x512, **different pixels**
   (11.9 KB against 19.1 KB). Nothing in either name says what differs, so neither can be renamed
   until someone says which is which.
2. **The cosmic V2 pair is not source-and-derivative** as the naming implies. Where the transparent
   file keeps pixels, they differ from the opaque file by mean RGB 50.7 — a knockout leaves the
   foreground untouched, so one of the two is stale.
3. **`banner-github-1280x640-Final-clean.*`** — what "clean" distinguishes from the plain `-Final`.

---

## Not violations

Recorded so they are not "fixed" by someone reading the standard without the context.

- **`-Final` throughout `Projects/`.** It marks the selected variant. Rule 6.
- **`Projects/Quartermaster/Tools/Resources/`.** The nested `Resources` folder deliberately marks
  its contents as resource files only. The repetition is the point.
- **Games carrying no `HQM-` prefix.** NibbleBloom and Veins of Nexus own their marks; the company
  mark appears in the same folders as the splash version.
- **Quartermaster's thin ladder.** It has no interface, so nothing reads those files. Generate for
  uniformity if you like, but it is not a gap in the sense the other rows are.
- **App icons at 90% alpha.** `app-icon-*.png` have a navy ground at alpha 229-255 rather than a
  clear one. Flagged once as possibly unintended; not a naming issue either way.
- **A fully opaque `.png` in a ladder.** Not a defect by itself — a full-bleed icon has no
  silhouette to cut out. Measured share of clear pixels at the 256 rung: Polaris 0.0%, Afterglow
  2.2% (rounded corners only), IconForge 12.6%, NibbleBloom 15.7%, Astra 21.5%, DocuTale 23.2%,
  VeinsOfNexus 29.0%, Quartermaster 36.8%, Warpgate 61.2%, LightSpeed 72.4%. Full-bleed and
  cut-out are both valid designs.
- **BMP flatten colour differing per subject.** Black for Warpgate and Astra, white for DocuTale
  and Veins of Nexus, off-white for NibbleBloom. Not standardised, and standardising it would be
  a re-export decision rather than a naming one.

---

## Cross-repo links a rename would break

| File | Refs |
|---|---|
| `HyperQuantMedia/README.md` | 10 asset paths |
| `HQM-dotgithub/profile/README.md` | 9 asset paths |
| `HQM-Warpgate/design/archive/_composite.js` | 1 — a hardcoded absolute `F:/Git/...` path to `logo-mark-1024 - 90 -anticlock-skewed-steel.png` |
| `NibbleBloom/onboarding/art/AssetStandards.md` | folder reference |
| `HQM-Warpgate/docs/icon-prompt.md` | folder reference |

The `_composite.js` path is absolute across repos, which breaks if the workspace is ever moved —
worth fixing whether or not anything is renamed.

Note that `HyperQuantMedia/.claude/worktrees/` holds three stale copies of `README.md`, so any
grep for asset references reports roughly triple the real count until they are cleared.
