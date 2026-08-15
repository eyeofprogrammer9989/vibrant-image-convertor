# Vibrant Image Converter

A fast, privacy-friendly image converter and compressor that runs entirely in the browser — no uploads, no server, no data collection. Convert between formats and shrink file sizes with target-size optimization and adjustable quality, all processed locally using the Canvas API.

Built as a web app and packaged into a standalone, offline-capable Android app using the same codebase.

🔗 **Live demo:** https://soupofheaven-glitch.github.io/
📱 **Android APK:** see [Releases](../../releases)

## Features

- Convert images between common formats (JPG, PNG, WebP, etc.)
- Compress files with adjustable quality and target file size
- 100% client-side — no files ever leave your device
- Works fully offline once loaded (PWA with service worker caching)
- Installable as a Progressive Web App or as a native Android app

## Tech Stack

- **React** + **TypeScript** — UI and app logic
- **Vite** — build tooling
- **Canvas API** — client-side image processing
- **Tailwind CSS** — styling
- **Capacitor** — packages the web app into a native Android build
- Hosted on **GitHub Pages**, packaged for Android via **PWABuilder** / **Capacitor**

## Project Structure

```
├── src/            # App source code (React components, logic)
├── public/          # Static assets, manifest, service worker, icons
├── android/          # Native Android project (Capacitor-generated)
├── index.html
└── vite.config.ts
```

## Running Locally

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
```

## How It's Deployed

This project ships to two platforms from a single codebase:

1. **Web / PWA** — `npm run build` produces a static site deployed to GitHub Pages. A service worker precaches all assets so it works offline after the first visit.
2. **Android APK** — the same built files are wrapped natively using [Capacitor](https://capacitorjs.com/), bundling everything directly into the app with no network dependency at all.

## What I Learned

Packaging one codebase for both the web and a native Android target — including PWA manifest configuration, service worker caching strategies, Digital Asset Link verification for Trusted Web Activities, and native app builds with Capacitor and Android Studio.

## License

MIT
