# Vexora

A React sidebar UI experiment — a collapsible, theme-aware sidebar of the kind used in AI chat products, built with React, Vite and Tailwind CSS.

## Features

- Collapsible sidebar (icon rail when closed, full panel when open)
- Dark and light theme toggle
- Hover states on the logo/toggle area
- New Chat button and navigation items with Font Awesome icons
- Smooth width and colour transitions

## Status

Work in progress. The app currently renders the sidebar component; the main content area is not built yet.

## Tech stack

- React 19
- Vite
- Tailwind CSS 4
- Font Awesome

## Run locally

```bash
npm install
npm run dev
```

## Project structure

```text
src/
  App.jsx                 App entry — renders the sidebar
  components/Sidebar.jsx  Collapsible, theme-aware sidebar
  assets/                 Logo and images
```
