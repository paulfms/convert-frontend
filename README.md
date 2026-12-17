# Convert

**English** · [Português](./README.pt-BR.md) · [Live demo](https://paulfms.github.io/projeto-convert-frontend/)

## About

Convert an amount in dollars, euros, or pounds to Brazilian reais. The result shows the rate used, so the calculation can be checked directly.

## Screenshots across devices

![Convert · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Mobile |
| --- | --- |
| ![Convert · Tablet](./docs/screenshots/tablet.jpg) | ![Convert · Mobile](./docs/screenshots/mobile.jpg) |

## Technologies and structure

| Location | Responsibility |
| --- | --- |
| [`scripts.js`](./scripts.js) | Reads the currency selection, filters the amount field, and multiplies by a fixed rate defined in the file. |
| [`index.html`](./index.html) | Defines the currency form and the result area updated by JavaScript. |

[Original project notes and acknowledgments](https://github.com/paulfms/projeto-convert-frontend/blob/8db0a1c7f6e07994d78d353827a46262f19c7b2f/README.md)

## How to test locally

From the repository root, serve the files with Python 3 and open <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Enter 10 and select USD. At the fixed rate of 5.36, the result is R$ 53,60.
