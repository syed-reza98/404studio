> **Snapshot from November 2026, kept for history.** The page has changed since, so parts of this report (FAQ markup, breakpoints, contrast, domain) are out of date. Do not copy code from it; `index.html` is the source of truth. The live site is https://404studio-opal.vercel.app.

# 404 Studio Website Comprehensive Review & Audit Report

**Target**: [`index.html`](file:///home/syed/Workspace/404STUDIO/index.html)  
**Date**: November 11, 2026  
**Auditor**: Browser Automation & UI Review Subagent  
**Scope**: Desktop & Mobile Visual Audit, Interaction Testing, Responsiveness, Lighthouse Diagnostics & Accessibility Analysis

---

## 1. Executive Summary

The landing page for **404 Studio** employs a neo-brutalist tech aesthetic tailored for modern digital product development. It pairs editorial sans-serif headers (`Archivo`) with monospace technical elements (`JetBrains Mono`), high-contrast lime green accents (`#C8FF2E`), terminal-inspired status cards, and direct, conversion-focused copywriting.

The site is lightweight, dependency-free, and contains zero external script dependencies. All dynamic client-side logic (market switcher, live timezone clocks, dynamic scope estimator, FAQ accordion, and infinite marquee) runs on vanilla JavaScript with zero runtime errors.

### Lighthouse & Audit Scores
* **Accessibility**: **96 / 100**
* **Best Practices**: **100 / 100**
* **SEO**: **80 / 100**
* **Console Errors & Warnings**: **0 errors / 0 warnings**

---

## 2. Interactive Components Testing Matrix

| Component | Tested Action | Test Result | Detailed Notes |
| :--- | :--- | :---: | :--- |
| **Market Switcher** | Toggled between `🇧🇩 Bangladesh` and `🌎 US & Canada` | **PASS** | Instantly switches tailored localized copy, BDT vs. USD pricing context, local payment rails (bKash/Nagad vs cards), and timezone overlap explanations. Synchronizes `aria-pressed` states on button toggles. |
| **Rough Scope Estimator** | Tested 6 distinct combinations (Offers × Markets) | **PASS** | Terminal prompt command (`$ estimate --type=... --market=...`), project timeline, and deliverable descriptions update reactively. Configured with `aria-live="polite"` for screen readers. |
| **FAQ Accordions** | Clicked each question expander button | **PASS** | Toggles `.open` class, updates `aria-expanded="true/false"`, and smoothly rotates indicator icon from `+` to `×`. Content flows naturally without layout shifts. |
| **Live Timezone Clocks** | Inspected Dhaka (BST) and Toronto (ET) display | **PASS** | Uses native `Intl.DateTimeFormat` on a 30-second interval timer. Formats accurately without external timezone libraries (e.g. `03:30 BST` and `16:30 ET`). |
| **Infinite Marquee** | Monitored ticker animation & reduced motion media query | **PASS** | Runs seamless CSS keyframe loop (`animation: scroll 26s linear infinite`). Duplicated programmatically in JS for seamless wrapping. Properly pauses when `prefers-reduced-motion: reduce` is detected. |
| **CTAs & Mailto Links** | Clicked header, hero, estimator, and footer CTA links | **PASS** | Properly anchors to targets (`#offers`, `#work`, `#process`, `#faq`, `#start`). Mailto links pre-populate subject query parameters (`subject=404%20Studio%20—%20project%20enquiry`). |

---

## 3. Responsive Design & Breakpoint Analysis

### A. Mobile Viewports (360px – 480px, tested on iPhone 375×812 & Android 412×915)
* **Horizontal Overflow (`overflow-x`)**: **Verified clean**. Zero horizontal scrollbars. `document.documentElement.scrollWidth` strictly equals `window.innerWidth`. Elements with decorative overshoot (e.g., `.hero-404`, `.cta-404`, `.marquee-track`) are securely clipped inside parent containers with `overflow: hidden`.
* **Mobile Top Navigation**: Under 760px, desktop navigation links (`Offers`, `Work`, `Process`, `FAQ`) and the status pill (`2 SLOTS OPEN — NOV`) automatically collapse, preserving space for the logo and the primary `"Start a project →"` button.
* **Layout Reflow**: All multi-column sections (3-column service cards, 2-column market comparison, 2-column case studies, 4-step process cards, estimator grid) stack into a clean, single-column reading hierarchy.
* **Watermark Sizing**: The giant background `404` watermark scales dynamically using viewport units (`64vw`) on mobile to maintain ambient depth without obstructing foreground copy.

### B. Tablet & Intermediate Breakpoints (768px – 900px)
* Service cards reflow to 2 columns.
* Market clocks align beside localized value proposition copy.
* Topbar re-introduces the live status badge.

### C. Desktop Viewports (1024px – 1440px+)
* Full 3-column layout for service tiers.
* 4-column step progression for project workflow.
* Side-by-side terminal card and hero copy.
* Sticky navigation bar maintains blur backdrop filter (`backdrop-filter: blur(14px)`).

---

## 4. Visual Design, Typography & Accessibility Audit

### Color Palette & Contrast Validation
* **Dark Mode (Default)**:
  - Background: `#0B0B0C`, `#121214`
  - Text: `#F4F3ED` (Contrast ratio ~16:1, exceeds WCAG AAA)
  - Secondary Text: `#A7A7A0` (Contrast ratio ~7.5:1, exceeds WCAG AAA)
  - Accent Lime: `#C8FF2E` paired with `#10130A` text (Contrast ratio ~15:1)
* **Light Mode (`@media (prefers-color-scheme: light)`)**:
  - Automatically switches variables to paper-white background (`#F2F1EA`), dark ink (`#131311`), and adjusted olive-lime accent (`#BFEF1F`).

### Typography Hierarchy
* Headings: `Archivo` (font-weights: 700 to 900) with fluid clamp scaling (`clamp(42px, 8.2vw, 92px)` for H1).
* Monospace Accents: `JetBrains Mono` for badges, tags, code snippets, timestamps, and terminal elements.

---

## 5. Recommended Optimizations & Minor Polish

1. **Sticky Header Scroll Offset (`scroll-padding-top`)**:
   - *Current Behavior*: Clicking anchor links (`#offers`, `#work`, etc.) aligns the section to `y: 0`, which places the top ~60px of the section header under the sticky topbar.
   - *Suggested Fix*: Add `scroll-padding-top: 75px;` to `html` in the CSS.

2. **Mobile Touch Target Optimization (WCAG 2.5.5 / 2.5.8)**:
   - *Current Behavior*: Mobile link targets such as `"Scope mine →"` (height ~18px) and condensed mobile top CTA button are slightly below the recommended 44×44px / 48×48px minimum touch dimensions.
   - *Suggested Fix*: Increase vertical padding or apply an invisible touch-target expansion pseudo-element (`::after`).

3. **Eyebrow Pill Font Scaling (< 375px)**:
   - *Current Behavior*: The badge `ERROR 404 · BORING AGENCY NOT FOUND · DHAKA → WORLDWIDE` wraps into two lines on narrow 360px displays.
   - *Suggested Fix*: Add a media query for `@media(max-width: 380px) { .eyebrow { font-size: 10.5px; padding: 6px 10px; } }`.

4. **SEO & Social Metadata Additions**:
   - Add OpenGraph (`og:title`, `og:description`, `og:image`, `og:url`) and Twitter card meta tags to reach 100/100 on SEO audit.
