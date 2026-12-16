# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the API documentation and reference library for [Showcase Workshop](https://showcaseworkshop.com), a presentation builder and distribution platform. It contains API docs, integration examples, and one published NPM package. The only production code is in `html-zip-api/`.

## Build and Test Commands

The only buildable/testable module is `html-zip-api/`:

```bash
cd html-zip-api
npm install
npm run build    # tsc (TypeScript compile)
npm test         # Jest with jsdom environment
```

Publishing (GitHub npm registry):
```bash
npm version patch
npm publish
```

## Architecture

### Subdirectories

- **html-zip-api/** — The NPM package `@showcasesoftwareltd/html-zip-api` (v11.x). Published to GitHub Packages. This is the modern, Promise-based API for HTML zip content to communicate with the Showcase app. Supports iOS (WKWebView message handlers), Android/Windows/Mac (postMessage), and a test mode for browser development.
- **javascript-api/** — Legacy callback-based Data API (v10). Requires jQuery 2.1.1. Two example apps: a simple form and a Backbone.js quotes manager. This is the predecessor to `html-zip-api/`.
- **rest-api/** — Documentation for the server-side REST API (`/api/v1/data/`) and Business Intelligence API (`/api/v1/bi/`). Includes a Python 2 example script. Auth is via `access_token` query parameter.
- **webhook-api/** — Documentation for server-push webhook callbacks when data arrives via the JavaScript Data API.
- **html-zip/** — Guide and samples for packaging HTML content as `.html.zip` bundles that run inside Showcase apps. Includes a sample layout with jQuery/Bootstrap/Underscore.
- **app-links/** — Deep linking documentation (incoming links to open the app, outgoing links to external apps).
- **salesforce/** — Salesforce Web-to-Lead integration template and guide.
- **web-content-zip/** — Stub that redirects to `html-zip/`.

### Cross-Platform Communication Model

The core technical concept is cross-platform message passing between HTML content and the native Showcase app:
- **iOS:** `window.webkit.messageHandlers.showcaseData`
- **Android/Windows/Mac:** `window.postMessage`
- **Browser/Test mode:** Mock implementation using localStorage

Both `html-zip-api/` (modern, Promise-based) and `javascript-api/` (legacy, callback-based) implement this same communication pattern with different interfaces.

### API Surface

The Data APIs (both versions) expose: `put`/`get` (local storage), `putRemote` (local + server sync), `getEmail`, `hideControls`/`showControls`, `back`/`home`/`share` navigation.

The REST API provides CRUD at `/api/v1/data/` and read-only BI endpoints at `/api/v1/bi/` (users, groups, files, showcases, shared, tags, analytics_events).
