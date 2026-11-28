# Module 02: Group Lab Submission Report

**Group:** Group 3  
**Topic:** Open-Source Developer Bounty & Issue Tracker (GitBounty)  
**Branch Name:** `feat/m02-grp-3`  
**Partner A:** Joshua (@joshuabface) — System Shell, Navigation & Browse Views  
**Partner B:** Ngbede (@Ngbede) — Core Transaction, Modals & State Flows  

---

## 1. Prototype & Pull Request Links

- **Google Stitch Prototype URL:** https://stitch.google.com/projects/16012615581281553891
- **Group Pull Request URL:** To be opened via `gh pr create` upon partner review
- **Controlled Overlap Point:** `submissions/module-02/groups/group-3/SPEC.md` & `tokens.css`

---

## 2. UI/UX Engineering Audit

### 8pt Spatial Grid
- **Base Grid:** `8px` (`8, 16, 24, 32, 48, 64px`)
- **Micro-Grid:** `4px` (restricted to badge padding, icon-label clearance, avatar clusters)
- **Layout Columns / Gutter / Margin:**
  - Desktop (`1440px`): 12 columns, 24px gutter, 64px outer margin, 64px header height
  - Tablet (`768px`): 8 columns, 16px gutter, 32px outer margin
  - Mobile (`390px`): 4 columns, 16px gutter, 16px outer margin

### 60-30-10 Color Tokens & WCAG AA Contrast Audit

| Role | Share | Hex Token | Paired Foreground/Background | Contrast Ratio | WCAG AA Pass (`>= 4.5:1`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Dominant / Neutral (Canvas)** | 60% | `#0D1117` / `#161B22` | `#C9D1D9` text on `#0D1117` | `11.75:1` | Yes (AAA) |
| **Secondary Surface (Cards)** | 30% | `#21262D` | `#F0F6FC` text on `#21262D` | `13.41:1` | Yes (AAA) |
| **Secondary Metadata** | 30% | `#8B949E` | `#8B949E` text on `#0D1117` | `5.42:1` | Yes (AA) |
| **Accent / Primary CTA** | 10% | `#238636` | `#FFFFFF` text on `#238636` | `4.68:1` | Yes (AA) |
| **Semantic Success** | 10% | `#3FB950` / `#13231B` | `#3FB950` on `#13231B` | `6.24:1` | Yes (AA) |
| **Semantic Warning** | 10% | `#E3B341` / `#272115` | `#E3B341` on `#272115` | `7.31:1` | Yes (AAA) |
| **Semantic Critical** | 10% | `#FF7B72` / `#2C1517` | `#FF7B72` on `#2C1517` | `6.55:1` | Yes (AA) |
| **Component Boundary / Focus** | 10% | `#30363D` / `#58A6FF` | `#58A6FF` on `#0D1117` | `7.86:1` | Yes (`>= 3.0:1`) |

### 5 Interactive Component States Checklist (Partner A)
- [x] **Default**
- [x] **Hover**
- [x] **Focus** (visible keyboard focus ring meeting >= 3:1)
- [x] **Active / Pressed**
- [x] **Disabled**

---

## 3. Peer Merge Conflict Resolution Guide (Group 3)

- **Conflicting File(s):** `submissions/module-02/groups/group-3/SPEC.md` & `tokens.css`
- **Designated Conflict Zone:** Line blocks marked `/* PARTNER B CONFLICT-RESOLUTION ZONE */` in `tokens.css` and Section 6 in `SPEC.md`.
- **Resolution Procedure:**
  1. Partner A pushes initial baseline to `origin feat/m02-grp-3`.
  2. Partner B edits the shared token section concurrently with modal/drawer tokens.
  3. Partner B merges `origin/feat/m02-grp-3`, resolves the markers cleanly, preserves both sets of tokens, and commits the merge commit.
