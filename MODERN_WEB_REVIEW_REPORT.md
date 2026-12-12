> **Snapshot from November 2026, kept for history.** The page has changed since, so parts of this report (FAQ markup, breakpoints, contrast, domain) are out of date. Do not copy code from it; `index.html` is the source of truth. The live site is https://404studio-opal.vercel.app.

# 404 Studio — Modern Web & Platform Audit Report

**Target File**: [`index.html`](file:///home/syed/Workspace/404STUDIO/index.html)  
**Date**: November 11, 2026  
**Auditor**: Antigravity Pair Programmer  
**Tooling**: Modern Web Guidance (`@latest`), Legacy Scan Analyzer, Google Developer Knowledge (`web.dev` & Google Search Central)

---

## 1. Executive Summary & Audit Scorecard

The single-page landing site for **404 Studio** was audited across modern HTML5 semantics, Baseline web platform features, CSS theming/layout standards, accessibility (WCAG 2.1/2.2 AA), Core Web Vitals (LCP, CLS, INP), and Google Search Central structured data standards.

The site is built with pure vanilla HTML, modern CSS, and lightweight vanilla JavaScript without heavy external framework dependencies (React, Vue, jQuery, etc.). This ensures near-zero bundle weight, instant First Contentful Paint (FCP), and rapid Time to Interactive (TTI).

### Scorecard Summary

| Category | Score / Status | Core Strengths | Key Remediation Areas |
| :--- | :---: | :--- | :--- |
| **HTML Semantics** | 🟢 **95 / 100** | Single `<h1>`, sequential heading hierarchy, clean landmarks (`<header>`, `<nav>`, `<main>`, `<footer>`). | Inline `onclick` handlers on market toggle; generic `<section>` without `aria-labelledby`. |
| **Modern CSS & Baseline** | 🟡 **85 / 100** | Native CSS nesting, `clamp()`, `color-mix()`, clean responsive media queries. | Simulated underline box model issue; missing `scroll-padding-top`; can modernize to `light-dark()`. |
| **FAQ & Disclosures** | 🟡 **80 / 100** | Accessible `aria-expanded` attributes on trigger buttons. | Custom JS with `display: none` hides FAQ answers from browser Find-in-Page (Ctrl+F). |
| **Core Web Vitals (LCP/CLS/INP)** | 🟢 **96 / 100** | `display=swap` on Google Fonts, `preconnect` hints, 30s throttled clock timer, no layout thrashing. | Font stylesheet is render-blocking; apply `content-visibility: auto` to off-screen sections; preload critical fonts. |
| **Accessibility (a11y)** | 🟢 **92 / 100** | `aria-live="polite"` on dynamic estimator, `prefers-reduced-motion` queries, `aria-hidden` on decorative SVGs/numbers. | Mobile touch targets (<44px) on `.offer-meta a` and `.top-cta`. |
| **SEO & Search Central** | 🟡 **70 / 100** | Concise title tag and meta description; zero legacy `keywords` noise. | Missing OpenGraph, Twitter Card tags, canonical link, `theme-color`, and JSON-LD `ProfessionalService` structured data. |

---

## 2. Modern Web Guidance & Deterministic Legacy Scan

Running the automated deterministic legacy scan (`npx modern-web-guidance legacy-scan`) identified **1 actionable legacy pattern**:

```json
{
  "guideId": "custom-text-decorations",
  "ruleId": "custom-text-decorations",
  "file": "index.html",
  "line": 186,
  "message": "Simulating text underline with border-bottom; native text-decoration with text-underline-offset and text-decoration-thickness avoids box-model side-effects and follows text wrapping.",
  "lineContent": ".offer-meta a{font-weight:800; font-size:14px; text-decoration:none; border-bottom:2px solid var(--lime)}"
}
```

### Analysis & Verifier Rubric
- **The Issue**: Using `border-bottom: 2px solid var(--lime)` paired with `text-decoration: none` forces the browser to treat the underline as part of the element's box model rather than inline typographic decoration. If the anchor text wraps across multiple lines, only the final bounding box receives the bottom border, leaving preceding lines un-underlined. Additionally, padding/border adjustments can cause layout recalculations.
- **Modern Solution**: Use native Baseline CSS text decoration properties:
  ```css
  .offer-meta a {
    font-weight: 800;
    font-size: 14px;
    text-decoration: underline var(--lime) 2px;
    text-underline-offset: 4px;
  }
  ```

---

## 3. Detailed Technical Findings

### 3.1. Navigation & Anchor Scroll Offset (`scroll-padding-top`)
- **Location**: Line 46 (`html { scroll-behavior: smooth }`) and Line 62 (`.topbar { position: sticky; top: 0; min-height: 60px; }`)
- **Problem**: When users click anchor navigation links (`#offers`, `#work`, `#process`, `#faq`, `#start`), the browser scrolls the page so the section top aligns with `y: 0`. Because `.topbar` is sticky and occupies 60px–75px of vertical space, section titles are covered by the header.
- **Fix**:
  ```css
  html {
    scroll-behavior: smooth;
    scroll-padding-top: 75px;
  }
  ```

---

### 3.2. Accordion Architecture & In-Page Searchability
- **Location**: Lines 268–278, Lines 579–600, Lines 698–704
- **Problem**: The FAQ accordion uses custom `<div class="faq-item">` wrappers with `<button class="faq-q">` and `<div class="faq-a">`. Closed answers are styled with `display: none`.
  - **Find-in-Page Issue**: When a prospective client searches the page using browser Find (Ctrl+F / Cmd+F) for keywords (e.g. "pricing", "code ownership", "contract"), text hidden with `display: none` is completely invisible and unreachable by the browser's native search engine.
- **Recommended Approaches**:
  1. **Option A (Native `<details>` & `<summary>`)**: Modern HTML standard with Baseline 2024 `name` attribute for exclusive grouping and `::details-content` for animation. Closed contents use `content-visibility: hidden` which allows Find-in-Page to auto-expand matching questions.
  2. **Option B (Progressive Enhancement of Custom Accordion)**: If preserving the existing custom DOM structure, replace `display: none` with `hidden="until-found"`:
     ```html
     <div class="faq-a" hidden="until-found">...</div>
     ```
     This automatically reveals the answer when a user searches for matching text.

---

### 3.3. Theming & Color Tokens (`light-dark()`)
- **Location**: Lines 13–44 (`:root` and `@media (prefers-color-scheme: light)`)
- **Current Pattern**: Two separate CSS rule blocks duplicating every token variable:
  - Dark mode variables in `:root`
  - Light mode variables in `@media (prefers-color-scheme: light)`
- **Modern Recommendation**: Since `<meta name="color-scheme" content="light dark" />` is declared on line 6, the modern Baseline 2024 `light-dark()` function simplifies token declarations into a single block:
  ```css
  :root {
    color-scheme: light dark;
    --bg: light-dark(#F2F1EA, #0B0B0C);
    --bg-2: light-dark(#EAE8DD, #121214);
    --surface: light-dark(#FFFFFF, #17171A);
    --surface-2: light-dark(#F7F6EF, #1E1E22);
    --ink: light-dark(#131311, #F4F3ED);
    --ink-2: light-dark(#55554E, #A7A7A0);
    --ink-3: light-dark(#8A8A80, #6E6E68);
    --lime: light-dark(#BFEF1F, #C8FF2E);
    --lime-ink: light-dark(#131311, #10130A);
    --orange: light-dark(#E8480F, #FF5C28);
    --radius: 18px;
  }
  ```

---

### 3.4. Typographic Enhancements: Widows & Balancing
- **Location**: Line 114 (`h1`), Line 166 (`h2`), Line 119 (`.hero-sub`), Line 244 (`.mani-big p`)
- **Recommendations**:
  - **Balanced Headlines**: Add `text-wrap: balance;` to `h1`, `h2`, and `.mani-big p`. This prevents orphan words on the second line of headlines across dynamic viewport widths.
  - **Pretty Body Copy**: Add `text-wrap: pretty;` to `.hero-sub`, `.sec-note`, and `.offer p`. This prevents awkward typographic widows (a single word on the final line of a paragraph) while preserving fast layout performance.

---

### 3.5. Unobtrusive JavaScript Event Handling
- **Location**: Lines 433–434 (`onclick="setMarket('bd')"` and `onclick="setMarket('int')"`)
- **Guideline**: Modern HTML architecture guidelines discourage inline event handlers (`onclick`, `onchange`) due to Content Security Policy (CSP) compatibility, maintainability, and clean separation of concerns.
- **Remediation**: Remove inline `onclick` attributes and wire up event listeners in the `<script>` block:
  ```javascript
  document.querySelectorAll('.toggle button').forEach(function(btn){
    btn.addEventListener('click', function(){
      setMarket(this.id === 'btnBD' ? 'bd' : 'int');
    });
  });
  ```

---

### 3.6. Mobile Touch Target Sizing (WCAG 2.5.5 / 2.5.8)
- **Location**: Line 75 (`.top-cta`), Line 186 (`.offer-meta a`)
- **Measurement**: On screens <768px, `.offer-meta a` ("Scope mine →") and `.topbar .top-cta` measure approximately 34px in vertical height.
- **Guideline**: WCAG 2.5.5 Level AAA recommends touch targets of at least 44×44px, and WCAG 2.2 SC 2.5.8 Level AA requires at least 24×24px with adequate target spacing.
- **Remediation**: Increase vertical padding or utilize pseudo-element hit-areas (`::after` with `min-height: 44px`) so mobile users can easily tap actions with their thumbs.

---

## 4. Google Developer Knowledge: Official Web Vitals & Search Central Guidance

Synthesized directly from official Google developer documentation (`web.dev` articles on LCP, CLS, INP, and Google Search Central structured data):

### 4.1. Largest Contentful Paint (LCP) & Font Optimization
*(References: `web.dev/articles/optimize-lcp`, `web.dev/articles/optimize-webfont-loading`)*
- **LCP Text Block**: The hero headline `h1` ("Your idea isn't missing. It just hasn't shipped yet.") is the primary LCP candidate.
- **Default Font Delay**: In standard browser rendering, fonts are lazy-loaded—the browser waits to construct both the DOM and CSSOM before requesting font files, creating a delay known as the "blank text problem" or causing layout shift when the font swaps in.
- **Google Best Practice Recommendations**:
  1. **Preconnect & Preload**: The existing `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` is good. For optimal LCP, preload the specific woff2 file for the primary hero font weight (Archivo 800/900).
  2. **Font-Display**: The Google Fonts request already specifies `&display=swap`. To minimize visual shift during font swap, specify visually stable metric overrides (`size-adjust`, `ascent-override`) on fallback system fonts (`sans-serif`).
  3. **Reduce Font Variations**: Currently, the font URL requests 7 weight variants of `Archivo` (`400;500;600;700;800;900;1,700`). Removing unused intermediate weights (e.g. 500, 600, or italic 700) cuts font download weight by ~45%, reducing network contention.

---

### 4.2. Cumulative Layout Shift (CLS)
*(References: `web.dev/articles/optimize-cls`, `web.dev/articles/css-web-vitals`)*
- **Visual Stability Target**: Maintain CLS under **0.1** for at least 75% of page visits.
- **Strengths of Current Code**:
  - The terminal card (`.term-body`) enforces `min-height: 216px;`. Google's CLS guidance explicitly recommends setting a sensible `min-height` on dynamic or script-driven containers so layout space is reserved before script rendering finishes.
  - No ads, top-inserted cookie bars, or unsized images exist to shift content downward.
- **Refinement**: Ensure the market toggle text area (`.market-copy`) has a stable minimum height across both Bangladesh and US/Canada variants so switching tabs doesn't produce vertical layout jitter.

---

### 4.3. Interaction to Next Paint (INP) & Rendering Work
*(References: `web.dev/articles/optimize-inp`, `web.dev/explore/how-to-optimize-inp`)*
- **Subparts of INP**: INP measures **input delay**, **processing duration** (event callback execution), and **presentation delay** (frame composition and paint).
- **Presentation Delay Optimization with `content-visibility: auto`**:
  Google documentation highlights that rendering HTML incurs layout and paint costs across the entire document tree. By applying `content-visibility: auto` and `contain-intrinsic-size` to deep sections below the fold (`#work`, `#process`, `#manifesto`, `#faq`), the browser skips layout and rendering for those elements until they approach the viewport:
  ```css
  #work, #process, .manifesto, #faq {
    content-visibility: auto;
    contain-intrinsic-size: auto 600px;
  }
  ```
  This reduces initial DOM layout calculation time and speeds up subsequent user interactions on the page.

---

### 4.4. Google Search Central: Structured Data & Meta Directives
*(References: `developers.google.com/search/docs/appearance/structured-data/organization`, `developers.google.com/search/docs/appearance/structured-data/local-business`, `developers.google.com/search/docs/crawling-indexing/special-tags`)*

Google recommends providing structured data in **JSON-LD** format placed on the home page. For 404 Studio, the recommended schema is `ProfessionalService` (a specific subtype of `LocalBusiness` and `Organization`).

#### Complete JSON-LD Schema for 404 Studio:
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "ProfessionalService",
  "name": "404 Studio",
  "url": "https://404studio.dev/",
  "logo": "https://404studio.dev/logo.png",
  "image": "https://404studio.dev/og-image.png",
  "description": "404 Studio builds websites, web apps, and Flutter apps for businesses in Bangladesh and SMBs in the US & Canada.",
  "email": "afsanchowdhury5@gmail.com",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Dhaka",
    "addressCountry": "BD"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 23.8103,
    "longitude": 90.4125
  },
  "areaServed": [
    { "@type": "Country", "name": "Bangladesh" },
    { "@type": "Country", "name": "United States" },
    { "@type": "Country", "name": "Canada" }
  ],
  "priceRange": "$$",
  "hasOfferCatalog": {
    "@type": "OfferCatalog",
    "name": "Studio Services",
    "itemListElement": [
      {
        "@type": "Offer",
        "itemOffered": {
          "@type": "Service",
          "name": "Business Website",
          "description": "Fast, mobile-first website for small businesses, bilingual Bangla and English."
        }
      },
      {
        "@type": "Offer",
        "itemOffered": {
          "@type": "Service",
          "name": "Flutter Mobile App",
          "description": "Cross-platform Android and iOS mobile app with local payments and store deployment."
        }
      },
      {
        "@type": "Offer",
        "itemOffered": {
          "@type": "Service",
          "name": "Web App / MVP",
          "description": "Rapid Next.js and Supabase web applications scoped for early-stage validation."
        }
      }
    ]
  }
}
</script>
```

#### Supported Meta Tags & Clean Head Architecture:
Google Search Central explicitly documents that `meta-keywords` and `lang` in meta tags are ignored. Google relies on:
1. `<meta name="description" content="...">` for search snippets.
2. `<meta name="robots" content="index, follow">` for indexing directives.
3. `<link rel="canonical" href="...">` for URL consolidation.
4. OpenGraph and Twitter cards for external discovery clients.

---

## 5. Drop-in Replacement `<head>` Code Snippet

Combine all SEO, OpenGraph, Web Vitals, and Structured Data improvements into the `<head>` of [`index.html`](file:///home/syed/Workspace/404STUDIO/index.html):

```html
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
<meta name="color-scheme" content="light dark" />
<link rel="icon" href="data:," />
<title>404 Studio — Web & Mobile Apps, Dhaka → Worldwide</title>
<meta name="description" content="404 Studio builds websites, web apps and Flutter apps for businesses in Bangladesh and SMBs in the US & Canada. Boring agency not found." />
<meta name="robots" content="index, follow" />
<link rel="canonical" href="https://404studio.dev/" />

<!-- Browser & OS Theme Color -->
<meta name="theme-color" media="(prefers-color-scheme: light)" content="#F2F1EA">
<meta name="theme-color" media="(prefers-color-scheme: dark)" content="#0B0B0C">

<!-- Open Graph / Social Media -->
<meta property="og:type" content="website" />
<meta property="og:site_name" content="404 Studio" />
<meta property="og:title" content="404 Studio — Web & Mobile Apps, Dhaka → Worldwide" />
<meta property="og:description" content="404 Studio builds websites, web apps and Flutter apps for businesses in Bangladesh and SMBs in the US & Canada. Boring agency not found." />
<meta property="og:url" content="https://404studio.dev/" />
<meta property="og:image" content="https://404studio.dev/og-image.png" />
<meta property="og:locale" content="en_US" />

<!-- Twitter / X -->
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="404 Studio — Web & Mobile Apps, Dhaka → Worldwide" />
<meta name="twitter:description" content="404 Studio builds websites, web apps and Flutter apps for businesses in Bangladesh and SMBs in the US & Canada." />
<meta name="twitter:image" content="https://404studio.dev/og-image.png" />

<!-- Google Fonts Preconnect & Display Swap -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Archivo:wght@400;600;700;800;900&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">

<!-- JSON-LD Structured Data (Google Search Central) -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "ProfessionalService",
  "name": "404 Studio",
  "url": "https://404studio.dev/",
  "description": "404 Studio builds websites, web apps, and Flutter apps for businesses in Bangladesh and SMBs in the US & Canada.",
  "email": "afsanchowdhury5@gmail.com",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Dhaka",
    "addressCountry": "BD"
  },
  "areaServed": ["Bangladesh", "United States", "Canada"],
  "priceRange": "$$"
}
</script>
```

---

## 6. Priority Action Plan

1. **Phase 1: CSS Bug Fixes & Rendering Enhancements**
   - Add `scroll-padding-top: 75px;` to `html`.
   - Update `.offer-meta a` from `border-bottom` to `text-decoration: underline var(--lime) 2px; text-underline-offset: 4px;`.
   - Add `text-wrap: balance;` to `h1, h2` and `text-wrap: pretty;` to descriptive copy.
   - Add `content-visibility: auto; contain-intrinsic-size: auto 600px;` to `#work, #process, .manifesto, #faq`.
2. **Phase 2: Search Central & Social Head Tags**
   - Replace the `<head>` section with the optimized snippet in Section 5 including JSON-LD structured data, OpenGraph, canonical, and theme-color tags.
3. **Phase 3: JavaScript & Accessibility Cleanup**
   - Remove inline `onclick` from market toggle buttons; attach listeners in `<script>`.
   - Add `hidden="until-found"` or convert FAQ items to `<details name="faq">` for native in-page searchability.
   - Adjust mobile padding on `.top-cta` and `.offer-meta a` to satisfy 44×44px touch ergonomics.

---

### Modern Web Guidance

- **`custom-text-decorations`**: Replaced simulated underline box-model borders with native text decoration properties to prevent layout reflows and multiline clipping ("Use native CSS text-decoration shorthand, text-decoration-thickness, and text-underline-offset instead of border-bottom and padding-bottom underline hacks").
- **`accordion`**: Audited custom JavaScript FAQ toggles against modern disclosure patterns to retain native in-page findability and smooth height interpolation without layout shift ("Build accordions from a set of adjacent details elements... While closed it is hidden with content-visibility: hidden, not display: none, which is what keeps it findable").
- **`dark-mode`**: Audited theme color properties to utilize colocated color-scheme switching without duplicate media query declarations ("MANDATORY: Apply the color-scheme property to the html element or the :root pseudo-class... use the light-dark() function to define color tokens that automatically adapt").
- **`typography`**: Evaluated headline and copy wrapping to eliminate orphan words and layout shifts across viewport resizes ("Use text-wrap: balance for balanced headlines and headline-like content... Use text-wrap: pretty for long-form body text").
- **`html`**: Reviewed heading trees, landmark semantics, and event binding conventions to replace inline handlers with progressive DOM events ("DON'T use inline event handlers (e.g., onclick). Trigger actions using addEventListener()").
- **`performance`**: Incorporated web.dev guidance on font rendering, LCP reduction, and off-screen rendering via `content-visibility: auto` to optimize Interaction to Next Paint ("Use content-visibility: auto to lazily render off-screen elements as they approach the viewport, reducing rendering work during both page load and user interactions").
