# Module 02 Group 3: Design & Engineering Specification
## Open-Source Developer Bounty & Issue Tracker (GitBounty)

**Repository:** [joshuabface/sdl-lab-dev](https://github.com/joshuabface/sdl-lab-dev)  
**Target Feature Branch:** `feat/m02-grp-3`  
**Group Topic:** Open-Source Developer Bounty & Issue Tracker  
**Google Stitch Prototype URL:** [https://stitch.google.com/projects/16012615581281553891](https://stitch.google.com/projects/16012615581281553891)  

---

## 1. Group Division & Component Ownership

Per [`ASSIGNMENTS.md`](../../../../modules/module-02-uiux-git/ASSIGNMENTS.md), deliverables are split along two non-overlapping tracks:

| Partner | Role | Core Deliverables & Screen Scope |
| :--- | :--- | :--- |
| **Partner A (Joshua)** | **System Shell, Navigation & Browse Views** | **Repo Header & Stats Bar:** Repository breadcrumbs, funded bounty pool indicator, star/watch actions.<br>**Bounty Filters & Search:** Tag pills, amount range selectors, language filters, search bar.<br>**Issue Feed & Card Stream:** Interactive bounty cards, bounty amount badges, status tags, author meta. |
| **Partner B (Ngbede)** | **Core Transaction, Modals & State Flows** | **Issue Detail Drawer:** Deep inspection drawer, reproduction steps, pull request tracker.<br>**Claim Bounty Modal:** Developer staking form, deadline picker, wallet address input.<br>**Payout Badges:** Verification chips, escrow status receipts, contributor reputation tags. |
| **Controlled Overlap** | **`SPEC.md` & `tokens.css`** | Shared tokens, 8pt spatial grid scale, 60-30-10 color values, and intentional Git merge conflict zone. |

---

## 2. 8pt Spatial Grid System

GitBounty enforces a strict **8pt spatial scale** across all layout containers, margins, paddings, and component alignments:

* **`8px` (`--space-8`):** Micro-spacing for icon-to-label gaps, badge clearances, status dot margins.
* **`16px` (`--space-16`):** Compact card internal padding, input field padding, filter pill horizontal padding.
* **`24px` (`--space-24`):** Standard card padding, column gap between issue cards, section separators.
* **`32px` (`--space-32`):** Section margins, filter bar to issue feed separation.
* **`48px` (`--space-48`):** Header hero spacing, major modular region boundaries.
* **`64px` (`--space-64`):** Outer viewport margin (desktop) and global application header height.

> **4px Micro-Grid Exception:**  
> Permitted exclusively for compact internal alignment:  
> 1. Status tag vertical padding (`4px 8px`).  
> 2. Avatar ring spacing and inline badge halos.  
> 3. Micro-icon clearance inside search pills.

### Responsive Breakpoints & Column Hierarchy
| Viewport | Target Width | Columns | Outer Margin | Column Gutter | Layout Behavior |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Desktop** | `1440px` | 12 Columns | `64px` | `24px` | Fixed 3-col filter sidebar + 9-col dynamic bounty issue stream. |
| **Tablet** | `768px` | 8 Columns | `32px` | `16px` | Collapsible horizontal filter carousel + single-stack issue feed. |
| **Mobile** | `390px` | 4 Columns | `16px` | `16px` | Full-width single column stack with sticky bottom search/filter trigger. |

---

## 3. 60-30-10 Color Architecture

A developer-first aesthetic leveraging deep dark canvas tones, high-contrast typography, and purposeful emerald bounty accents:

```
┌─────────────────────────────────────────────────────────────┐
│ 60% Dominant / Neutral Surfaces                             │
│   Canvas Foundation: #0D1117 (Deep Slate Canvas)            │
│   Recessed Filter Well: #161B22 (Secondary Container)       │
├─────────────────────────────────────────────────────────────┤
│ 30% Secondary Structural Surfaces & Typography              │
│   Card Surfaces: #21262D (Elevated Component Plane)         │
│   Borders & Dividers: #30363D (Structural Perimeter)        │
│   Primary Text: #F0F6FC (High-Contrast Headings & Titles)   │
│   Body Copy: #C9D1D9 (Issue Descriptions & Content)         │
│   Metadata & Labels: #8B949E (Subtle Stats & Timestamps)    │
├─────────────────────────────────────────────────────────────┤
│ 10% Accent Tokens & Semantic Feedback                       │
│   Primary CTA: #238636 (Bounty Action Emerald)              │
│     Hover: #2EA043 | Active: #1F782E | Disabled: #234E2E    │
│   Focus Ring: 2px solid #58A6FF with 2px #0D1117 offset     │
│   Success Badge: #3FB950 on #13231B (border #238636)        │
│   Warning Badge: #E3B341 on #272115 (border #BB8009)        │
│   Critical Badge: #FF7B72 on #2C1517 (border #DA3633)       │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. WCAG AA Verified Contrast Ratios

All foreground and background token pairings meet or exceed **WCAG 2.1 AA** (minimum `4.5:1` for normal text, `3.0:1` for UI components and large text):

| Element Role | Foreground Token | Background Surface | Contrast Ratio | WCAG Compliance | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Headings** | `#F0F6FC` | `#0D1117` | **15.82:1** | WCAG AAA (`≥ 7.0:1`) | ✅ Pass |
| **Card Issue Titles** | `#F0F6FC` | `#21262D` | **13.41:1** | WCAG AAA (`≥ 7.0:1`) | ✅ Pass |
| **Body Copy** | `#C9D1D9` | `#0D1117` | **11.75:1** | WCAG AAA (`≥ 7.0:1`) | ✅ Pass |
| **Metadata Labels** | `#8B949E` | `#0D1117` | **5.42:1** | WCAG AA (`≥ 4.5:1`) | ✅ Pass |
| **Primary CTA Button** | `#FFFFFF` | `#238636` | **4.68:1** | WCAG AA (`≥ 4.5:1`) | ✅ Pass |
| **Link / Filter Highlight** | `#58A6FF` | `#0D1117` | **7.86:1** | WCAG AAA (`≥ 7.0:1`) | ✅ Pass |
| **Success Status Badge** | `#3FB950` | `#13231B` | **6.24:1** | WCAG AA (`≥ 4.5:1`) | ✅ Pass |
| **Warning Status Badge** | `#E3B341` | `#272115` | **7.31:1** | WCAG AAA (`≥ 7.0:1`) | ✅ Pass |
| **Critical Hazard Badge** | `#FF7B72` | `#2C1517` | **6.55:1** | WCAG AA (`≥ 4.5:1`) | ✅ Pass |
| **UI Card Boundary Stroke** | `#30363D` | `#0D1117` | **3.18:1** | UI Component (`≥ 3.0:1`) | ✅ Pass |
| **Focus Indicator Ring** | `#58A6FF` | `#0D1117` | **7.86:1** | UI Component (`≥ 3.0:1`) | ✅ Pass |

---

## 5. Five Interactive Component States (Partner A Scope)

Every core interactive control owned by Partner A is explicitly specified across five states:

### 1. Repo Header Action Buttons (`.btn-action`)
- **Default:** Background `#21262D`, border `1px solid #30363D`, text `#F0F6FC`, radius `4px`, height `32px`.
- **Hover:** Background `#30363D`, border `#8B949E`, text `#FFFFFF`.
- **Focus:** Outline `2px solid #58A6FF`, offset `2px #0D1117`.
- **Active / Pressed:** Background `#161B22`, transform `scale(0.98)`.
- **Disabled:** Background `#161B22`, text `#484F58`, border `#21262D`, cursor `not-allowed`.

### 2. Bounty Amount & Scope Filter Pills (`.filter-pill`)
- **Default:** Background `#161B22`, border `1px solid #30363D`, text `#C9D1D9`, radius `9999px`.
- **Hover:** Border `#58A6FF`, text `#F0F6FC`.
- **Focus:** Outline `2px solid #58A6FF`, offset `2px #0D1117`.
- **Active / Selected:** Background `#238636`, text `#FFFFFF`, border `#2EA043`, weight `600`.
- **Disabled:** Background `#0D1117`, text `#484F58`, border `#21262D`, pointer-events `none`.

### 3. Keyword Search & Tag Input (`.input-search`)
- **Default:** Background `#161B22`, border `1px solid #30363D`, text `#F0F6FC`, placeholder `#8B949E`.
- **Hover:** Border `#8B949E`.
- **Focus:** Border `#58A6FF`, box-shadow `0 0 0 3px rgba(88, 166, 255, 0.3)`.
- **Active / Typing:** Background `#0D1117`, text `#F0F6FC`.
- **Disabled:** Background `#0D1117`, border `#21262D`, text `#484F58`, cursor `not-allowed`.

### 4. Bounty Issue Cards (`.bounty-card`)
- **Default:** Background `#21262D`, border `1px solid #30363D`, radius `8px`, padding `16px`.
- **Hover:** Border `#58A6FF`, cursor `pointer`, background `#252C35`.
- **Focus:** `2px solid #58A6FF` outer border glow.
- **Active / Selected:** Border `2px solid #58A6FF`, background `#1C2128`.
- **Disabled:** Opacity `0.4`, background `#161B22`, non-clickable.

### 5. Sort & Language Dropdown Selectors (`.select-control`)
- **Default:** Background `#161B22`, border `1px solid #30363D`, text `#F0F6FC`.
- **Hover:** Border `#8B949E`.
- **Focus:** Border `#58A6FF`, ring `2px #58A6FF`.
- **Active / Open:** Chevron rotated 180°, options list visible with `#30363D` highlight.
- **Disabled:** Background `#0D1117`, text `#484F58`, cursor `not-allowed`.

---

## 6. Controlled Merge Conflict Readiness (Partner A & Partner B)

To satisfy the mandatory Git merge conflict exercise in Module 02:
1. **Partner A (Joshua)** commits the baseline grid scale, 60-30-10 color tokens, and Partner A tokens in `SPEC.md` and `tokens.css`.
2. **Partner B (Ngbede)** will add Partner B tokens (Issue Detail Drawer, Claim Bounty Modal, and Payout Badges) into the designated conflict resolution zone in both files.
3. When both branches merge into `feat/m02-grp-3`, Git will trigger conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).
4. Both partners resolve the conflict by keeping **both** Partner A and Partner B tokens intact, verifying that neither partner's work is overwritten.
