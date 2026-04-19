# nexus-fixture-vite-spa

A minimal Vite + React SPA used as a test fixture for Nexus XCUITests.

## Purpose

This app exists solely to expose **port 5173** so that Nexus port-detection tests can verify the workspace daemon correctly discovers and surfaces running dev servers.

## Usage

```bash
npm install
npm run dev
```

The dev server starts on `http://0.0.0.0:5173`.

## Notes

- Do not use this app for anything other than testing.
- The UI is intentionally minimal — it only needs to be a running HTTP server.
