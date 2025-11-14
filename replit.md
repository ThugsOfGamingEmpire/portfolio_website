# Abhinav's Portfolio Website

## Overview
A multi-page portfolio website featuring:
- **home_page.html**: Animated landing page with dynamic text effects and navigation
- **Writing.html**: Writing extracts page with interactive eye navigation element
- **portfolio.html**: Project portfolio grid with dark mode toggle

The site showcases Abhinav's work as a Designer, Writer, and Strategist with clean, modern design and smooth transitions.

## Recent Changes (November 13, 2025)

### Latest Updates
- **Hamburger Menu Expansion**: Updated navigation menu with 9 items (Home Page, Design, Writing, Strategy, V&V Design Studio, Unseen Memos, R-chive: (Bayes)icily Data, Hinduism as a living philosophy, Profit Blueprint)
- **CSS Adjustments**: Reduced menu font size (64px → 36px) and padding (18px → 10px) to accommodate longer menu list
- **Contact Page Addition**: Created contact_page.html with matching aesthetic
- **Home Page Update**: Changed animated text from "ViewWork" to "@ContactMe", now links to contact page instead of portfolio
- **"Design" Link**: Hamburger menu "Design" item links to portfolio.html (same as previous "My Projects")

### Previous Updates
- Fixed dark mode toggle functionality by adding JavaScript event listener
- Updated dark mode theme:
  - Background color: Black (#000000) instead of dark blue
  - Card backgrounds: Dark blue (#1a2744) for better contrast
  - Border colors: Dark gray (#444444) for subtle separation
- Redesigned close button:
  - Bold font weight (900) for prominence
  - Rounded pill shape (20px border-radius) with bubbly appearance
  - Inverted colors with scale animation on hover
- Enhanced card styling:
  - Increased border-radius from 8px to 16px for smoother appearance
  - Maintained responsive grid layout
- Content updates:
  - Changed "Pocketjar" to "Pocket Jar" (two words)
  - Changed all tag labels from "Designer" to "Design" across all 6 projects
- Added three new portfolio projects:
  - **003 - Frames**: Photography collection with emotional journey from B&W to color
  - **002 - Prorata**: Innovative car co-owning concept with marketing/branding focus
  - **001 - Text Animations**: Motion graphics for words representing themselves
- Added localStorage support to remember dark mode preference
- Added smooth transitions for all color changes

## Project Architecture
- Multi-page static HTML website with vanilla JavaScript
- **index.html**: Auto-redirects to home_page.html (entry point)
- **home_page.html**: Landing page with animated text and hover effects
- **Writing.html**: Writing portfolio with mouse-tracking eye navigation
- **portfolio.html**: Project grid with dark mode toggle
- **contact_page.html**: Contact page with email and social links
- CSS custom properties for dynamic theming on portfolio page
- Grid layout (4 columns responsive to 3, 2, 1 on smaller screens)
- Google Fonts integration (Zalando Sans, Zalando Sans Expanded, Lato)

## Navigation Structure
- Home page → Writing page (down arrow button or keyboard arrow down)
- Home page → Contact page (click "@ContactMe" animated text)
- Home page → Expanded hamburger menu (9 navigation items)
- All pages have hamburger menu/navigation bar with links
- Portfolio close button (✕) returns to home page
- Writing navigation bar links to home and portfolio pages

## Hamburger Menu Items
1. Home Page
2. Design (→ portfolio.html)
3. Writing (→ Writing.html)
4. Strategy (placeholder #)
5. V&V Design Studio (placeholder #)
6. Unseen Memos (placeholder #)
7. R-chive: (Bayes)icily Data (placeholder #)
8. Hinduism as a living philosophy (placeholder #)
9. Profit Blueprint (placeholder #)

## Features
- Dark mode toggle with sun/moon icon animation
- Responsive grid layout for project cards
- Tag-based categorization (Designer, Branding, Writing, Motion Graphics, etc.)
- Smooth color transitions on theme change
- Local storage persistence for dark mode preference
