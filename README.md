# Animated Birthday Card (`DravidProject`)

A lightweight single-page animated birthday greeting card built with semantic HTML5 and CSS3 3D hover-flip styling.

> **Status:** Static web page (`index.html` + `style.css`). No build step or backend required.

---

## Table of Contents

- [Overview](#overview)
- [Implemented Features](#implemented-features)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Known Limitations](#known-limitations)
- [Attribution](#attribution)

---

## Overview

`DravidProject` renders a centered greeting card (`300px × 425px`) that opens on hover using CSS `transform-style: preserve-3d` and `rotateY` transitions to reveal a birthday message (`Happy Birthday Dear Dummi❤!`).

---

## Implemented Features

- **3D Hover Card Flip (`style.css`):** Smooth `0.8s ease-in-out` cover rotation (`rotateY(-135deg)`) revealing the interior message.
- **External Cover Artwork (`index.html`):** Displays a remote PNG cover illustration inside `.front .imgset`.
- **Zero Dependencies:** Pure HTML5 and CSS3 with no JavaScript or build tooling.

---

## Project Structure

```text
DravidProject/
├── index.html   # Card markup, external cover image, and greeting text
├── style.css    # Gradient background, 3D perspective, and hover-flip transitions
└── README.md    # Project documentation
```

---

## Quick Start

Open `index.html` directly in any modern web browser, or serve locally:

```bash
python -m http.server 8000
# Open http://localhost:8000/index.html
```

---

## Known Limitations

- The cover image in `index.html` is loaded from an external URL (`1.bp.blogspot.com`), so offline viewing will not render the cover illustration.
- Hover-based reveal (`:hover`) on touchscreens requires tapping the card.
- `<title>` in `index.html` is currently set to `Link Tag`.

---

## Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
