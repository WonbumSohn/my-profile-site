# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A personal portfolio/profile website for Wonbum Sohn, an AI Engineer and PhD student at Georgia State University. The site showcases professional experience, skills, projects, and contact information.

## Tech Stack

- **HTML5** - Single-page structure
- **Tailwind CSS** - Styling via CDN (`cdn.tailwindcss.com`)
- **Vanilla JavaScript** - Interactive features (no build step required)
- **Font Awesome** - Icons via CDN
- **Google Fonts** - Inter font family

## Development

No build process required. Open `index.html` directly in a browser or use any local server:

```bash
# Python
python -m http.server 8000

# Node.js (if npx available)
npx serve
```

## Architecture

### index.html
- Contains all HTML structure with embedded Tailwind configuration
- Custom Tailwind theme extends primary color palette (blue-based)
- Custom CSS classes: `.gradient-bg` (hero background), `.card-hover` (lift effect on hover)
- Sections: Navigation, Hero, About, Skills, Projects, Contact, Footer

### script.js
- Mobile menu toggle functionality
- Navbar shadow on scroll (appears after 100px)
- Smooth scrolling for anchor links (accounts for 64px fixed navbar)
- Intersection Observer for fade-in animations on sections

## Key Patterns

- Responsive design using Tailwind breakpoints (`md:`, `lg:`)
- Fixed navigation with backdrop blur effect
- Card components with hover lift animation
- Gradient backgrounds for visual sections
