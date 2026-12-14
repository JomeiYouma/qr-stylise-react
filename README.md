# QR Stylisé

Styled QR code generator that runs entirely in the browser: colours, gradients, shapes, logo and PNG / SVG / JPG export.

**Live demo:** https://jomeiyouma.github.io/qr-stylise-react/

## Features

- Live preview of the QR code as every setting changes.
- Eight presets (Aurora, Sunset, Mono, Mint, Cyber, Rose, Ink, Paper) and a random style button.
- Dot, corner frame and corner dot shapes; solid colour or linear / radial gradient for the dots.
- Solid or transparent background with rounded corners; black & white mode for maximum scannability.
- Centre logo by file picker or drag & drop, with size and margin controls.
- Error correction level, size and quiet zone settings.
- Download as PNG, SVG or JPG, or copy the PNG to the clipboard.
- Export / import the whole configuration as a single copy-paste token.
- Nothing is uploaded: generation happens client-side.

The interface is in French.

## Stack

React 18, Vite, [qr-code-styling](https://github.com/kozakdenys/qr-code-styling), Three.js with React Three Fiber (animated "Silk" shader background), vanilla CSS.

## Run locally

```bash
npm install
npm run dev       # development server on http://localhost:5180
npm run build     # production build in dist/
npm run preview   # serve the production build
```

Pushing to `main` builds the app and deploys it to GitHub Pages
(`.github/workflows/deploy.yml`). `base: './'` in `vite.config.js` keeps the
build working from any sub-path.

## Context

Personal project.
