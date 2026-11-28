# Repository Guidelines

## Project Structure

This repository contains a Rabbit R1 Creation: a small static web app intended to display `https://khfg.de/contact` on the R1. Keep app files under `app/`; keep SDK research and implementation notes under `docs/`; repository requirements live in `specs/`.

## Build and Development

The app uses plain HTML, CSS, and JavaScript and has no build step. Run a local preview from the repository root with `python3 -m http.server 8000`, then open `http://localhost:8000/app/` in a browser. Host the static `app/` directory at an HTTPS URL for Rabbit Creations QR installation.

## Coding Style

Use two spaces for HTML, CSS, and JavaScript indentation. Keep JavaScript dependency-free and compatible with the Android WebView used by R1. Design for the 240 × 282 pixel portrait viewport, with readable text, touch targets, and restrained DOM work. Use semantic HTML and descriptive kebab-case CSS classes.

## Testing

No automated test framework is configured. Check the page in a desktop browser at 240 × 282 pixels and verify that it remains usable with touch-sized controls. Before publishing, confirm the hosted page is HTTPS and opens directly at its entry point.

## Deployment

Rabbit Creations are hosted web experiences installed by scanning a QR code on the R1. Serve the static files from a stable HTTPS URL and install through Rabbit's Creations QR flow; USB debugging is not required for that workflow. Do not attempt ADB installation unless the device exposes Android Debug Bridge and the user explicitly requests that deployment path.

## Security and Configuration

Do not commit credentials, private contact data, or device-specific secrets. Prefer loading the requested public contact page over copying its content into the app, so the page remains current and no details need to be guessed.
