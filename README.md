# Portfolio 3.0

A fast, design-forward personal portfolio built from the ground up to fix the loading speed issues of previous iterations without compromising visual creativity.

## Goals
- **Fast by default:** Sub-second perceived load, optimized media (AVIF/WebP), and minimal client-side JavaScript.
- **Unrestricted design:** Full control over layout, typography, motion, and interactive details.
- **Future-ready:** Structured cleanly so a headless CMS (e.g., WordPress) or blog can be connected later if needed.

## Stack & Hosting
- **Framework:** Astro (+ Tailwind CSS, with React islands where needed)
- **Hosting:** Cloudflare Pages (`*.pages.dev`)

## Repository Structure
```text
├── docs/
│   ├── brief.md        # Goals, performance budget, and lessons from previous portfolio
│   └── sitemap.md      # Planned pages, sections, and content inventory
├── assets/
│   └── README.md       # Staging area for media, headshots, screenshots, and resume
├── .gitignore
└── README.md
```

## Status
Pre-build planning & setup. No application code scaffolded yet.
