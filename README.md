# StreamTube UI

> A high-fidelity, highly responsive video platform dashboard UI, built from scratch to master complex CSS layouts.

StreamTube is a rigorous frontend design challenge aimed at creating a pixel-perfect replication of modern video platform layouts using zero external CSS libraries. It features an interactive layout, sticky navigation, and a fully responsive grid system engineered purely with vanilla CSS.

---

## Table of Contents
- [Description](#description)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Technology Stack](#technology-stack)

---

## Description
Modern UI development often obfuscates fundamental browser mechanics behind powerful component layers and utility frameworks like Tailwind or Bootstrap. This project serves as a "Proof of Fundamentals"—a demonstration of the ability to manipulate the DOM's lowest-level layout rules to achieve a fully responsive, pixel-perfect design. 

The focus was specifically on mastering CSS Grid mapping, complex Flexbox alignments, and semantic HTML5 structuring.

## Features
- **Dynamic CSS Grid Architecture**: The video thumbnail grid dynamically calculates and adjusts columns based on exact viewport breakpoints (scaling smoothly from 1 to 4 columns).
- **Advanced Flexbox**: Header navigation and sidebar layouts utilize robust `flex` alignments for semantic UI positioning.
- **Interactive Tooltips**: Fully custom, vanilla CSS tooltips engineered with absolute positioning and hardware-accelerated opacity transitions.
- **Zero Dependencies**: 100% pure HTML5 and Vanilla CSS. No JavaScript frameworks, no external CSS libraries.
- **Custom SVG Icons**: Hand-coded transparent SVG icons to match precise UI sizes and styles, featuring a custom red 'pause' motif.

## Installation

As this is a pure HTML/CSS static project, no complex installation or build steps are required. 

1. Clone the repository to your local machine:
   ```bash
   git clone https://github.com/yourusername/StreamTube.git
   ```
2. Navigate into the project directory:
   ```bash
   cd StreamTube
   ```

## Usage

Simply open the `index.html` file in any modern web browser to view and interact with the UI.

```bash
# Example for Mac:
open index.html

# Example for Windows:
start index.html

# Example for Linux:
xdg-open index.html
```
Alternatively, you can use a local development server like VS Code's "Live Server" extension for a better development experience.

## Technology Stack
- **HTML5**: Semantic tags and structure (`<header>`, `<nav>`, `<main>`, `<section>`).
- **CSS3**: BEM-inspired modular stylesheets (`general.css`, `header.css`, `sidebar.css`, `video.css`).
- **Typography**: Google Fonts (Roboto).
- **Graphics**: Scalable Vector Graphics (SVG) and optimized WebP images.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request
