# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Landing page for Metal, a mobile app for tracking personal records (PRs) in Olympic weightlifting and CrossFit workouts. Static site with no build process or dependencies.

## Development

Open `index.html` directly in a browser to view the page. No build step or local server required.

## Architecture

- **index.html** - Single-page structure with hero section, App Store buttons, and footer
- **styles.css** - CSS custom properties for theming, animated gradient background, film grain overlay, responsive breakpoints at 768px
- **script.js** - Mouse-driven parallax effect on background gradient

## Design System

CSS variables defined in `:root`:
- `--color-accent: #ff0080` (hot pink) for highlights and app icon
- Dark surfaces (`--color-bg: #0a0a0b`, `--color-surface: #1a1a1c`)
- Typography uses SF Pro via system font stack: `-apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro Text", system-ui, sans-serif`
