<p align="center">
  <img src="docs/readme-banner.svg" alt="SnapQR — Scan. Create. Share." width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/Glisse-Liquid_Glass-ED111D" alt="Glisse Liquid Glass" />
  <img src="https://img.shields.io/badge/PWA-installable-5A45C7" alt="PWA" />
  <img src="https://img.shields.io/badge/License-MIT-168B68" alt="MIT license" />
</p>

<h3 align="center">A small, focused QR toolkit.</h3>
<p align="center">Scan codes, create your own, and keep your library on your device.</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#features">Features</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#tech-stack">Tech stack</a>
</p>

---

## What is SnapQR?

SnapQR is a browser-based QR scanner and generator with an Apple-inspired interface built using the **Glisse** Liquid Glass component library. It is designed as a lightweight, installable PWA rather than a native Android package.

The app icon in `public/icon.png` is the supplied artwork, copied into the project without redrawing. Smaller PWA icon sizes are generated from that same image.

## Features

| | Feature | Details |
|---|---|---|
| <img src="https://api.iconify.design/lucide:scan-line.svg?color=%23ed111d" width="22" alt="" /> | **QR scanner** | Uses the device camera through `@zxing/browser`. |
| <img src="https://api.iconify.design/lucide:qr-code.svg?color=%23ed111d" width="22" alt="" /> | **QR generator** | Creates QR codes for websites, text and Wi-Fi networks. |
| <img src="https://api.iconify.design/lucide:history.svg?color=%23ed111d" width="22" alt="" /> | **Local library** | Stores generated codes and scan history in browser storage. |
| <img src="https://api.iconify.design/lucide:heart.svg?color=%23ed111d" width="22" alt="" /> | **Favorites** | Mark useful codes and filter your saved items. |
| <img src="https://api.iconify.design/lucide:download.svg?color=%23ed111d" width="22" alt="" /> | **PNG export** | Download generated QR codes as PNG images. |
| <img src="https://api.iconify.design/lucide:moon.svg?color=%23ed111d" width="22" alt="" /> | **Appearance** | Light and dark themes, responsive layout and reduced-motion support. |
| <img src="https://api.iconify.design/lucide:smartphone.svg?color=%23ed111d" width="22" alt="" /> | **Installable PWA** | Includes a web app manifest and a small service-worker cache. |

## Preview

The interface uses Glisse components for its glass surfaces and controls. The background is intentionally layered so that the Liquid Glass material has content behind it to refract.

## Quick start

**Requirements:** Node.js 20.19+ or 22.12+, and npm.

```bash
git clone https://github.com/YOUR_USERNAME/snapqr.git
cd snapqr
npm install
npm run dev
```

Open the local URL printed by Vite. Replace `YOUR_USERNAME` with your GitHub username after creating the repository.

### Production build

```bash
npm run build
npm run preview
```

The production-ready static site is generated in `dist/` and can be deployed to any static hosting provider that serves the app over HTTPS.

### Tests

```bash
npm test
```

The current unit tests cover URL scheme validation, URL normalization, Wi-Fi payload escaping, open Wi-Fi payloads, required text and default QR titles.

## Camera permissions

Camera scanning requires a secure browser context: **HTTPS or localhost**. When the browser asks for camera access, allow it to use the camera while the scanner is open. The app does not request camera access on launch.

## Privacy

- QR generation happens in the browser; this project has no application backend or analytics endpoint.
- Scan history and created QR content are stored in the browser's `localStorage` on the current device.
- Wi-Fi QR content includes the network name and, where applicable, its password. Saved Wi-Fi QR entries therefore contain those details in local browser storage. Do not save network credentials on a shared device.
- Clearing browser site data, using private browsing, or switching browsers may remove or separate the library.
- Links found in QR codes are **not opened automatically**. The user chooses whether to open them.

## Tech stack

| Technology | Role |
|---|---|
| React + TypeScript | UI and application logic |
| Vite | Development server and production bundler |
| [Glisse](https://github.com/0kzh/glisse) · [Docs](https://glisse.kelvinzhang.com/) | Apple-inspired Liquid Glass React components |
| [Lucide](https://lucide.dev/) | Interface icons |
| [qrcode](https://www.npmjs.com/package/qrcode) | QR image generation |
| [@zxing/browser](https://github.com/zxing-js/browser) | Camera QR decoding |

## Project structure

```text
snapqr/
├── docs/
│   └── readme-banner.svg
├── public/
│   ├── apple-touch-icon.png
│   ├── icon.png
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── manifest.webmanifest
│   └── sw.js
├── src/
│   ├── lib/
│   │   ├── qr-payload.js
│   │   ├── qr-payload.d.ts
│   │   ├── qr.ts
│   │   └── storage.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── styles.css
├── tests/
│   └── qr-payload.test.mjs
├── index.html
├── package.json
└── vite.config.ts
```

## Design notes

- Glisse components own their Liquid Glass material. The app does not recreate those controls with a manually layered `backdrop-filter`.
- Backdrop content is marked with `data-glisse-backdrop` to enable refraction where supported.
- The UI uses a consistent corner system: `outer radius = inner radius + inset`.
- Glisse's own control API is used: `onValueChange`, `onCheckedChange` and `onOpenChange`.
- The app includes light/dark themes and respects reduced-motion preferences.

## License

MIT. See [LICENSE](LICENSE).
