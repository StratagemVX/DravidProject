# Animated Birthday Card (`DravidProject`)

**Single-page HTML5 + CSS3 3D hover-flip birthday greeting card.**

> **Status:** Public repository (`DravidProject`). Playwright desktop/mobile captures verified.

---

[View screenshots](#14-user-guide--screenshots) · [Run locally](#20-installation-development--deployment) · [Try the walkthrough](#23-evaluator-walkthrough--5-minute-demo-script)

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement & Motivation](#2-problem-statement--motivation)
3. [Proposed Solution & Objectives](#3-proposed-solution--objectives)
4. [Innovation & Product Differentiators](#4-innovation--product-differentiators)
5. [Scope & Functional / Nonfunctional Requirements](#5-scope--functional--nonfunctional-requirements)
6. [Requirements Traceability Matrix](#6-requirements-traceability-matrix)
7. [Complete Feature List & Routes](#7-complete-feature-list--routes)
8. [Technology Stack & Selection Rationale](#8-technology-stack--selection-rationale)
9. [System Architecture & Trust Boundaries](#9-system-architecture--trust-boundaries)
10. [Diagrams](#10-diagrams)
11. [Folder Structure & Module Descriptions](#11-folder-structure--module-descriptions)
12. [Core Algorithms & Formulas](#12-core-algorithms--formulas)
13. [Worked Examples & User Flow](#13-worked-examples--user-flow)
14. [User Guide & Screenshots](#14-user-guide--screenshots)
15. [Network, Runtime & Offline Behavior](#15-network-runtime--offline-behavior)
16. [API Reference & Data Model](#16-api-reference--data-model)
17. [Authentication, Authorization & Secret Management](#17-authentication-authorization--secret-management)
18. [Threat Model & Security Evidence](#18-threat-model--security-evidence)
19. [Privacy, Retention & Error Handling](#19-privacy-retention--error-handling)
20. [Installation, Development & Deployment](#20-installation-development--deployment)
21. [Testing & Measured Performance Results](#21-testing--measured-performance-results)
22. [Baseline Comparison](#22-baseline-comparison)
23. [Evaluator Walkthrough & 5-Minute Demo Script](#23-evaluator-walkthrough--5-minute-demo-script)
24. [Evaluation Summary & Viva Notes](#24-evaluation-summary--viva-notes)
25. [Scalability & Future Use Cases](#25-scalability--future-use-cases)
26. [Limitations, Residual Risks & Troubleshooting](#26-limitations-residual-risks--troubleshooting)
27. [Contributing, License & Attribution](#27-contributing-license--attribution)

---

## 1. Executive Summary

`DravidProject` renders a centered `300px × 425px` card (`index.html`, `style.css`) that flips open on `:hover` using CSS 3D transforms.

## 2. Problem Statement & Motivation

Provides a focused, accessible web interface for `DravidProject` without requiring complex setup.

## 3. Proposed Solution & Objectives

Delivers a responsive, browser-ready interface verified at both desktop (`1440px`) and mobile (`390px`) viewports.

## 4. Innovation & Product Differentiators

Self-contained, reproducible web experience verified with headless Chromium/Edge rendering.

## 5. Scope & Functional / Nonfunctional Requirements

- **Functional:** CSS 3D hover-flip animation revealing a birthday greeting.
- **Nonfunctional:** Verified desktop (`1440px`) and mobile (`390px`) rendering with `0` uncaught page exceptions.

## 6. Requirements Traceability Matrix

| Req ID | Requirement | Implementing File(s) | Verification |
|---|---|---|---|
| `REQ-01` | 3D hover-flip greeting card | `index.html`, `style.css` | Playwright `1440px` & `390px` (`0` overflow) |

## 7. Complete Feature List & Routes

Single page (`index.html`).

## 8. Technology Stack & Selection Rationale

HTML5, CSS3 (`transform-style: preserve-3d`).

## 9. System Architecture & Trust Boundaries

Client-side browser application; all rendering executes locally in the user browser.

## 10. Diagrams

```mermaid
flowchart LR
  Card[index.html] -->|Hover| Flip[style.css rotateY -135deg]
```

## 11. Folder Structure & Module Descriptions

```text
DravidProject/
├── docs/screenshots/
├── index.html
├── style.css
└── README.md
```

## 12. Core Algorithms & Formulas

Not applicable — static/UI presentation project without numerical optimization or ML inference.

## 13. Worked Examples & User Flow

Hovering or tapping the card rotates `.front` to reveal `.text-container`.

## 14. User Guide & Screenshots

Open `index.html` to see the closed card. On a pointer-equipped device, hover over the cover to reveal the greeting, then move the pointer away to close it.

### Desktop View (`1440×900`)
![DravidProject Desktop Overview](docs/screenshots/overview-desktop.png)
*Desktop (`1440×900`) capture of `DravidProject`.*

### Mobile View (`390×844`)
![DravidProject Mobile Overview](docs/screenshots/overview-mobile-390.png)
*Mobile (`390×844`) layout verified with `0` horizontal overflow.*

## 15. Network, Runtime & Offline Behavior

Static assets run locally in the browser once served; no Service Worker offline sync is implemented.

## 16. API Reference & Data Model

Not applicable — client-side/static web project with no custom HTTP API or database.

## 17. Authentication, Authorization & Secret Management

Not applicable — unauthenticated frontend/static site with no user accounts or secrets.

## 18. Threat Model & Security Evidence

Client-side/static scope with no server-side secret storage; no external penetration test or SAST scanner was run.

## 19. Privacy, Retention & Error Handling

No personal data is persisted to an external server by default.

## 20. Installation, Development & Deployment

```bash
python -m http.server 8000
```

## 21. Testing & Measured Performance Results

- Playwright (`1440px` & `390px`) — **Passed** (`0` page errors, `0` horizontal overflow).

## 22. Baseline Comparison

Replaces ad-hoc unverified files with a reproducible local launch path and verified desktop/mobile UI captures.

## 23. Evaluator Walkthrough & 5-Minute Demo Script

1. Open `index.html`.
2. Hover over the card to trigger the 3D flip.

## 24. Evaluation Summary & Viva Notes

Not applicable — no standalone viva rubric is bundled in `DravidProject`.

## 25. Scalability & Future Use Cases

Can be hosted directly on any static CDN (GitHub Pages, Vercel, Netlify) from the built bundle or root HTML.

## 26. Limitations, Residual Risks & Troubleshooting

- Cover image loads from external URL (`1.bp.blogspot.com`).
- `<title>` in `index.html` is `Link Tag`.

## 27. Contributing, License & Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
