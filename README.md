# Web-page-with-own-Chai-Tailwind

A portfolio page styled with custom `chai-` utility classes, with no external CSS file or framework.

**Live demo:** https://chai-tailwind-css-engine.vercel.app

## Tech stack

- HTML5
- Vanilla JavaScript

## How it works

1. `script.js` starts at `document.body` and recursively visits every child element.
2. Each `chai-*` class maps to a CSS property and value.
3. The value is applied as an inline style.
4. The `class` attribute is removed after processing.

Example: `chai-flex` becomes `style="display: flex;"`.

## Utility classes

| Class | CSS |
| --- | --- |
| `chai-flex` | `display: flex` |
| `chai-justify-between` | `justify-content: space-between` |
| `chai-padding` | `padding: 20px` |
| `chai-heading` | `font-size: 32px` |
| `chai-rounded-full` | `border-radius: 50%` |

## Run locally

1. Clone or download the repository.
2. Open `index.html` in your browser.
