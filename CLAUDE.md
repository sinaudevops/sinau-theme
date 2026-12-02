# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Sinau** (Learn) is an Indonesian-language technical blog built with **Hugo** static site generator. The site features a modern theme with responsive design, article discovery tools, and technical SEO/analytics integration. It deploys to Netlify with production and branch deployment contexts.

## Common Commands

### Development
- `HUGO_ENV=development hugo server` - Start local dev server (accessible at http://localhost:1313)
- `HUGO_ENV=development hugo server -D` - Include draft posts in preview (analytics disabled)
- `HUGO_ENV=development hugo server --disableFastRender` - Full rebuild on file changes (useful for layout debugging)

**Note:** `HUGO_ENV=development` disables analytics script injection during development

### Build & Deployment
- `hugo --gc --minify` - Production build (optimized, removes unused CSS, minified output)
- `hugo --gc --minify -b <URL>` - Build with specific base URL (used for branch deployments)
- Build output goes to `public/` directory

### Testing/Debugging
- Build locally before pushing to verify output
- Check `public/` directory after build to inspect generated HTML/CSS
- Hugo version: 0.161.0 (set in netlify.toml for consistency)

## Project Structure

```
├── themes/sinau-theme/          # Main theme (custom, not community theme)
│   ├── assets/                   # Processed by Hugo Pipes
│   │   ├── scss/                 # Styling (main.scss + components)
│   │   ├── js/                   # Frontend scripts
│   │   └── icons/                # SVG icons (Tabler icon set)
│   ├── layouts/                  # Hugo templates
│   │   ├── partials/             # Reusable template components
│   │   └── shortcodes/           # Custom markdown shortcodes
│   ├── static/                   # Static files (unchanged by Hugo Pipes)
│   └── archetypes/               # Scaffolds for new content
├── content/                      # Blog posts & pages
│   └── posts/                    # Main section (specified in hugo.toml mainSections)
├── layouts/                      # Project-level layout overrides (empty typically)
├── assets/                       # Project-level assets
│── hugo.toml                     # Main Hugo configuration
├── netlify.toml                  # Netlify build commands & contexts
├── PANDUAN_KONTEN.md             # Content guidelines (Indonesian)
├── FEATURES_GUIDE.md             # Feature documentation
└── DOKUMENTASI_SEO_ANALYTIC.md   # Analytics configuration guide
```

## Theme Architecture

The **sinau-theme** is custom-built with these key components:

### Layouts & Partials
- **Index**: Homepage with featured posts slider (Splide.js) and editor's picks grid
- **Article**: Single post template with table of contents, related posts, series navigation
- **Taxonomies**: Category, tag, and series listing pages
- **Archive**: All posts with filtering and search
- **Navigation**: Navbar (top) and footer with social links, newsletter signup

Key partials:
- `series-nav.html` - Navigation within a series
- `toc.html` - Table of contents (startLevel: 2, endLevel: 3)
- `icon.html` - SVG icon rendering (from assets/icons/)
- `search-script.html` / `search-modal.html` - Fuse.js integration

### Styling
- **Framework**: SCSS (not Tailwind) with modular component structure
- **Pipeline**: Hugo processes `assets/scss/main.scss` → compiled to `main.css`
- **Components** in `assets/scss/components/`:
  - `_copy-code.scss` - Copy button styling for code blocks
  - `_progress-bar.scss` - Reading progress bar
  - `_scroll-top.scss` - Scroll-to-top button
  - `_authors-page.scss` - Author grid layout
  - `_footer.scss` - Footer styling
- **Design**: Responsive mobile-first, no Tailwind classes (previous cleanup removed legacy)

### JavaScript
- `copy-code.js` - Injects copy button to code blocks (detects `div.highlight`)
- `progress.js` - Reading progress bar logic
- `main.js` - General utilities and Alpine.js initialization
- **Dependencies**: Alpine.js (3.15.11), Splide.js (slider), Fuse.js (search)

### Shortcodes
- `{{< icon name="icon-name" >}}` - Render SVG icons from assets/icons/
- `{{< custom-table style="modern|badge|card" >}}...{{< /custom-table >}}` - Styled table layouts

## Content Guidelines

### Front Matter Fields
All posts should include:
```yaml
---
title: "Article Title"
date: 2026-04-17T14:00:00+07:00
image: "https://example.com/image.jpg"
description: "Short summary for homepage cards"
featured: false                    # Set true for popular posts slider
editorspick: false                 # Set true for editor's choice section
series: "Series Name"              # Optional: adds to series taxonomy
categories: ["category-name"]      # Optional: article categories
tags: ["tag1", "tag2"]             # Optional: article tags
author: "alex"                     # Optional: matches params.authors id
---
```

### Content Features
- **Homepage Behavior**: Featured + Editor's Pick sections only show on page 1 (for UX focus)
- **Images**: Use landscape aspect ratio (16:9) to avoid cropping in slider
- **Copy Button**: Auto-injected on syntax-highlighted code blocks (no action needed)
- **Search**: Integrated via Fuse.js, triggered by search icon in navbar
- **Related Posts**: Automatically shown below post content

## Analytics & SEO

- **Configurable via hugo.toml** [params.analytics]:
  - Umami, Plausible, Google Analytics (self-hosted or cloud options)
  - Activate by setting ID/domain in config
- **Disqus comments** (optional, via env var on Netlify)
- **Markdown TOC**: Auto-generated from h2/h3 headings

## Deployment

### Netlify Configuration
- **Publish directory**: `public/`
- **Build command**: `hugo --gc --minify` (or `-b $URL` for context)
- **Contexts**:
  - `production` - Main branch (uses `$URL` env var for base URL)
  - `branch-deploy` - Feature branches (uses `$DEPLOY_PRIME_URL`)
  - `deploy-preview` - Pull requests (uses `$DEPLOY_PRIME_URL`)
- **Hugo Version**: 0.161.0 (pinned in netlify.toml)

Environment variables override in netlify.toml:
- `HUGO_BASEURL` → `baseURL` in hugo.toml (empty by default, overridden per context)
- `HUGO_PARAMS_DISQUSSHORTNAME` → Disqus shortname
- `HUGO_PARAMS_ANALYTICS_*` → Analytics IDs

## Recent Development Focus

Recent commits show work on:
1. Archive & taxonomy overhauls (counts, navigation)
2. Copy-to-clipboard for code blocks
3. Tailwind cleanup → pure SCSS migration
4. SEO & modular analytics implementation
5. UX improvements (syntax highlighting, author grid)
6. Netlify routing fixes

When modifying:
- **Frontend**: Edit theme SCSS in `themes/sinau-theme/assets/scss/` (never root assets/)
- **Templates**: Theme layouts in `themes/sinau-theme/layouts/` (override at project level if needed)
- **Content**: Add `.md` files to `content/posts/` with proper front matter
- **Configuration**: Update `hugo.toml` for site-wide settings

## Key Files to Reference

- `hugo.toml` - Main config (taxonomies, params, menus)
- `netlify.toml` - Deployment settings
- `PANDUAN_KONTEN.md` - Content creation guide
- `FEATURES_GUIDE.md` - Custom features documentation
- `themes/sinau-theme/theme.toml` - Theme metadata
