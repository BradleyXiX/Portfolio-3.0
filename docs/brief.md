# Portfolio 3.0 — Project Brief

## 1. Why a New Portfolio?
- **Primary issue with previous portfolio:** Slow loading speed.
- **Goal for 3.0:** Keep the old portfolio untouched as a fallback while building a much faster, cleaner, and stronger portfolio from scratch.
- **Non-negotiable:** Speed optimizations must not restrict visual design, typography, or motion quality.

## 2. Chosen Stack & Hosting
- **Framework:** **Astro** (+ Tailwind CSS, plus React islands only where interactive state is needed) — ships 0 KB JS by default for maximum loading speed without limiting design, typography, or animations, and can connect to a headless CMS (e.g., WordPress) later.
- **Hosting:** **Cloudflare Pages** — automatic GitHub deploys, unlimited free bandwidth on Cloudflare's global edge network, and a clean `*.pages.dev` URL.

## 3. Performance Budget & Guardrails
To make sure 3.0 stays fast regardless of framework:
- **Images:** Serve modern formats (`AVIF`/`WebP`), explicit width/height, responsive `srcset`, and lazy-load anything below the fold.
- **Video/Media:** Avoid heavy auto-playing hero videos; use compressed MP4/WebM with poster frames if motion media is used.
- **Fonts:** Self-host or preload only the weights actually used (`font-display: swap`).
- **JavaScript & Animations:** Prefer CSS/GPU-composited transforms (`transform`, `opacity`); lazy-load heavy interactive libraries only when visible.
- **Target Metrics:** Lighthouse Performance >= 95 on mobile, LCP < 1.5s, CLS < 0.05.

## 4. Open Questions to Fill In Before Building
- **Positioning / Headline:** What role or specialty should visitors understand in the first 3 seconds?
- **Visual Direction:** Minimal editorial, bold typographic, dark technical, warm studio, etc.?
- **Featured Projects:** Which 3–5 projects should be front and center?
- **Custom Domain:** Will this use a custom domain or start on a free `.pages.dev` / `.vercel.app` URL?
