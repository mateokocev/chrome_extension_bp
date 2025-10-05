# Mateo Boilerplate explanation

Each remaining file has a single responsibility in the CRXJS + React + Vite structure:

manifest.config.ts
Defines everything Chrome needs: permissions, entrypoints (popup, content scripts, side panel, background), icons, and metadata. CRXJS compiles this into manifest.json during build.

vite.config.ts
Defines how Vite builds the extension: plugin setup (react, crx, tailwindcss, zip), alias resolution, and development server behavior.

src/popup/
React application for the extension popup window.

index.html: HTML wrapper loaded by Chrome when user clicks extension icon.

main.tsx: React entrypoint, attaches App to the DOM.

App.tsx: main popup UI logic and layout.

index.css: global or Tailwind styles for popup.

src/sidepanel/
React application for Chrome’s optional side panel UI.

index.html: HTML shell for side panel view.

main.tsx: React entrypoint.

App.tsx: side panel UI placeholder.
(You deleted CSS, so it’s skeletal and ready for future use.)

src/content/
Scripts injected into external web pages.

main.tsx: runs in the context of visited sites (currently only logs a message).

assets/
Static files (icons, logos, images) bundled by Vite and referenced in the manifest.

package.json
Dependency manifest; defines scripts (dev, build, release) and dependencies (React, CRXJS, Tailwind, etc.).

tsconfig.json
TypeScript compiler configuration; determines module resolution, JSX settings, and strictness.

release/ (output)
Generated zip archive of the extension for upload to the Chrome Web Store.

dist/ (build output)
Compiled extension files (manifest, HTML, JS, CSS) ready for local testing or packing.

This set represents the full working skeleton for a maintainable, modular Chrome extension using React, Tailwind, and CRXJS.


# React + Vite + CRXJS

This template helps you quickly start developing Chrome extensions with React, TypeScript and Vite. It includes the CRXJS Vite plugin for seamless Chrome extension development.

## Features

- React with TypeScript
- TypeScript support
- Vite build tool
- CRXJS Vite plugin integration
- Chrome extension manifest configuration

## Quick Start

1. Install dependencies:

```bash
npm install
```

2. Start development server:

```bash
npm run dev
```

3. Open Chrome and navigate to `chrome://extensions/`, enable "Developer mode", and load the unpacked extension from the `dist` directory.

4. Build for production:

```bash
npm run build
```

## Project Structure

- `src/popup/` - Extension popup UI
- `src/content/` - Content scripts
- `manifest.config.ts` - Chrome extension manifest configuration

## Documentation

- [React Documentation](https://reactjs.org/)
- [Vite Documentation](https://vitejs.dev/)
- [CRXJS Documentation](https://crxjs.dev/vite-plugin)

## Chrome Extension Development Notes

- Use `manifest.config.ts` to configure your extension
- The CRXJS plugin automatically handles manifest generation
- Content scripts should be placed in `src/content/`
- Popup UI should be placed in `src/popup/`
