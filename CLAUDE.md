# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Modelo Advogado Site is a Next.js 16 template website for law firms and lawyers. It uses the App Router with React Server Components. This is a template project designed to be customized for different law firms.

## Tech Stack

- **Framework:** Next.js 16.0.5 with App Router
- **React:** 19.2.0
- **Styling:** Tailwind CSS 4.x with PostCSS
- **Language:** TypeScript (strict mode)
- **Linting:** ESLint 9.x with Next.js and TypeScript presets

## Commands

```bash
npm run dev      # Start development server on localhost:3000
npm run build    # Create production build
npm start        # Start production server (requires build first)
npm run lint     # Run ESLint
```

## Architecture

### Routing

Uses Next.js App Router (`app/` directory). Pages are server components by default.

### Styling

- Tailwind utility classes throughout
- CSS custom properties for theming in `app/globals.css`
- Color scheme: Navy blue and gold (professional law firm theme)
- Font variables: `--font-geist-sans`, `--font-geist-mono`

### Path Aliases

Import from root using `@/*` (e.g., `import { Component } from '@/components/Button'`)

## Key Files

| File | Purpose |
|------|---------|
| `app/layout.tsx` | Root layout with metadata and fonts |
| `app/page.tsx` | Home page with all sections |
| `app/globals.css` | Global styles and Tailwind directives |
| `next.config.ts` | Next.js configuration |
| `tsconfig.json` | TypeScript configuration |
| `public/` | Static assets (images, icons) |

## Customization Guide

When adapting this template for a client:

1. Update contact information in `app/page.tsx` (phone, email, WhatsApp, address)
2. Replace placeholder images in `/public` with client's actual photos
3. Update metadata in `app/layout.tsx` (title, description)
4. Adjust service areas in the services array
5. Update social media links
6. Customize color scheme in `app/globals.css` if needed

## Workflow Notes

- **Git push:** Do not push automatically on every change. Only push when explicitly requested by the user.
