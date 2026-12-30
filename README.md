# Web-page-with-own-Chai-Tailwind

A portfolio page styled with my own `chai-` utility classes, without any CSS file or library.

## Tech stack

HTML5 and vanilla JavaScript

## How it works

1. `script.js` starts at `body` and visits every child element using recursion.
2. It matches each class with a CSS property and value.
3. The value is applied as an inline style.
4. The `class` attribute is then removed.

Example: `chai-flex` becomes `display: flex`.

## Some classes

| Class | CSS |
| --- | --- |
| `chai-flex` | `display: flex` |
| `chai-justify-between` | `justify-content: space-between` |
| `chai-padding` | `padding: 20px` |
| `chai-heading` | `font-size: 32px` |
| `chai-rounded-full` | `border-radius: 50%` |

## Run locally

Download or clone the repository, then open `index.html` in your browser.
