# Group 3: Open-Source Developer Bounty & Issue Tracker (GitBounty)
## Module 02 UI/UX Engineering & Collaborative Git Deliverable (Partner A)

**Group:** Group 3  
**Topic:** Open-Source Developer Bounty & Issue Tracker (GitBounty)  
**Assigned Partners:**  
* **Partner A (Joshua — @joshuabface):** System Shell, Navigation & Browse Views (Repo Header, Bounty Filters & Issue Feed)  
* **Partner B (Ngbede — @Ngbede):** Core Transaction, Modals & State Flows (Issue Detail Drawer, Claim Bounty Modal & Payout Badges)  

**Target Feature Branch:** `feat/m02-grp-3`  
**Google Stitch Prototype URL:** [https://stitch.google.com/projects/16012615581281553891](https://stitch.google.com/projects/16012615581281553891)  

---

## 1. Project Overview & Architecture

GitBounty is a decentralized developer bounty coordination platform designed to fund, discover, and resolve open-source issues transparently. The interface combines institutional code repository paradigms with real-time bounty reward mechanics.

### Component Tree & Responsibility Division

```
┌────────────────────────────────────────────────────────────────────────┐
│ App Shell & Navigation (Partner A — Joshua)                            │
│ ┌────────────────────────────────────────────────────────────────────┐ │
│ │ Repository Header & Funded Bounty Pool Stats ($24,500 USD)         │ │
│ └────────────────────────────────────────────────────────────────────┘ │
│ ┌────────────────────────────────────────────────────────────────────┐ │
│ │ Search, Bounty Amount Pills & Multi-Tag Filter Bar                 │ │
│ └────────────────────────────────────────────────────────────────────┘ │
│ ┌────────────────────────────────────────────────────────────────────┐ │
│ │ Issue Feed & Bounty Card Stream (Listing, Tags, Backers, Value)    │ │
│ └────────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ Inspect Issue / Claim Bounty
┌───────────────────────────────────▼────────────────────────────────────┐
│ Modals & Transactional Flows (Partner B — Ngbede)                      │
│ ┌────────────────────────────────────────────────────────────────────┐ │
│ │ Issue Detail Drawer (Deep dive, requirements, code references)     │ │
│ └────────────────────────────────────────────────────────────────────┘ │
│ ┌────────────────────────────────────────────────────────────────────┐ │
│ │ Claim Bounty Modal (Developer staking, timeline agreement, wallet) │ │
│ └────────────────────────────────────────────────────────────────────┘ │
│ ┌────────────────────────────────────────────────────────────────────┐ │
│ │ Payout Verification Badges & Escrow Receipt Tokens                 │ │
│ └────────────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Partner A Implementation Details

### A. Repository Header & Stats Bar
- **Breadcrumb Navigation:** Displays `org / repository-name` with verified organization badge.
- **Funded Bounty Metric:** High-visibility banner displaying total active reward capital (`$24,500 Available`).
- **Quick Controls:** "Watch (1.2k)", "Star (8.9k)", and "Fork (420)" actions built with 8pt spacing and WCAG AA contrast.

### B. Bounty Filter & Search System
- **Amount Filters:** Pills for `All Bounties`, `< $250`, `$250 - $1,000`, and `> $1,000`.
- **Difficulty / Scope Tags:** `good-first-issue`, `bug-fix`, `performance`, `security-audit`.
- **Ecosystem Tags:** `Rust`, `TypeScript`, `Python`, `Go`, `Solidity`.
- **Sort Dropdown:** Highest bounty reward, most recent, earliest deadline.

### C. Issue Feed & Bounty Cards
- Elevated card container (`#21262D`) with `8px` corner radius.
- Distinct bounty badge chip (`#3FB950` on `#13231B`, border `#238636`).
- Interactive hover and focus ring meeting `>= 3.0:1` component contrast standard.
- Backer contributor avatar cluster demonstrating the `4px` micro-grid exception.

---

## 3. Shared Files & Merge Conflict Readiness

* **`tokens.css`:** Defines all global CSS Custom Properties. Contains Partner A tokens and a reserved conflict resolution zone for Partner B.
* **`SPEC.md`:** Comprehensive architectural specification, 8pt spatial grid scale, 60-30-10 color tokens, WCAG AA contrast audit table, and 5 interactive component states.
* **`submission.md`:** Standardized lab report ready for peer review and cohort registration.
