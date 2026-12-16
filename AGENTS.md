# Previews Workspace - Engineering & UI Quality Rules

This repository hosts static single-page web previews for local businesses, clinics, and professionals. Every preview must look like a **bespoke, domain-authentic website**-never a generic AI-generated landing page.

## 1. Anti-AI-Slop Rules (Strict)

### Visual & Layout Restraint
- **No unnecessary grey borders:** Do not wrap every card, section, image, or table in `1px solid #cbd5e1` boxes. Use **tonal surface contrast** (`#ffffff` vs. `#f4f8fc`) and subtle layered shadows (`0 1px 3px rgba(11,34,57,0.05), 0 6px 18px -8px rgba(11,34,57,0.08)`).
- **No icon backdrops:** Never place icons inside tinted square/circle boxes (`.ico-chip`, `.q-stat-ico`, `.diag-ico`). Embed icons **inline** directly inside headings, labels, or buttons (`width: 1em; height: 1em; vertical-align: -0.125em; flex-shrink: 0`).
- **No decorative template clichés:**
  - No `01`, `02`, `03`, `04` giant serif numbers on service cards.
  - No `::before` dash eyebrows above every `<h2>`.
  - No ambient radial gradient blobs behind light sections.
  - No redundant post-hero stat strips that repeat hero metadata.
  - No stacked full-bleed dark CTA bands directly above a dark footer.
  - No buzzword pill rows below testimonials.
- **No repetitive clones:** Each preview in the same domain (e.g., multiple doctors) must use a **distinct page structure** tailored to its actual data (e.g., single-clinic asymmetric hero vs. dual-branch comparison + filterable services vs. compact residential clinic schedule), rather than cloning the exact same layout.

### Copy & Content Integrity
- **Never invent facts:** Only publish verified degrees, registration numbers, hospital affiliations, fees, timings, and reviews found in the user's input or verified web search results. If a fee or degree is not publicly listed, state clearly to confirm with the clinic rather than fabricating it.
- **Cut AI prose & ban em-dashes:** Never use em-dashes (`—` or `&mdash;`) anywhere in HTML, `<title>`, meta descriptions, `previews.json`, or visible copy (use `·`, `,`, `:`, or `-` for separators, and `–` only for numeric/time ranges like `9:00 AM – 1:30 PM`). Avoid em-dash-heavy marketing fluff (`"Care that looks for the cause, not just the symptom"`), vague superlatives, and repetitive filler. Write concise, practical, scannable copy.
- **Direct communication only (no external site/aggregator links):** Include phone (`tel:`), WhatsApp, email (`mailto:`), and Google Maps directions. Never add outbound links to existing clinic websites or third-party booking/directory portals (e.g., Eka Care, GoMedii, Practo, Lybrate, Justdial, Wix).

## 2. Taxonomy & Domain Language
- Match headings and navigation to real-world domain taxonomy:
  - **Medical / Doctor:** `Doctor Profile`, `Qualifications & Training`, `Clinical Specialties`, `Conditions Treated`, `Consultation Hours`, `Clinic Location`, `Patient Reviews`, `FAQ` (avoid generic SaaS labels like `Features`, `Solutions`, `Patient Voices`).
  - **Local Business:** Use the industry's actual service and booking terminology.
- Group services logically by clinical or functional area rather than dumping an unstructured 20-item wall of text.

## 3. Typography, Sizing & Iconography
- **Fonts:** Use clean, legible pairings (`Plus Jakarta Sans` + `Inter` for medical/professional sites; avoid quirky editorial serifs like `Fraunces` with italic surname flourishes unless explicitly requested).
- **Units & Fluid Scale:** Use `rem` for font sizes and `clamp()` for headings (keeping `max <= 2.5 * min` for WCAG 1.4.4 zoom support). Use unitless `line-height` (`1.2` headings, `1.6` body).
- **Numeric Alignment:** Set `font-variant-numeric: tabular-nums` on `body` so timings, phone numbers, fees, and registration numbers align cleanly.
- **Readable Line Lengths & Wrapping:** Cap body paragraphs at `54ch–68ch`, apply `text-wrap: balance` on `h1–h4`, and `text-wrap: pretty` on `p`.
- **Icons & Brand Logos:**
  - Use the lightweight **Iconify** CDN (`https://cdn.jsdelivr.net/npm/iconify-icon@2.1.0/dist/iconify-icon.min.js` with `defer`) for UI icons (`lucide:*`), keeping sizes proportional (`14px` in small stat labels, `16px` in buttons, `1.08em` in headings).
  - Use crisp inline SVGs for **Google "G"** (next to Google ratings, review headings, and reviewer citations) and **WhatsApp** (inside WhatsApp booking buttons).
- **Button Layout & Mobile-First Header:** Keep primary hero actions balanced (either single-row or 1 full-width primary CTA on Row 1 + 2 equal-width secondary CTAs on Row 2 with `white-space: nowrap` and concise labels like `WhatsApp` / `Directions` so button text never wraps on `360px` mobile). Keep `<header>` a single clean row on mobile (`min-block-size: 60px`, hide/truncate long subtitle text on `< 720px`, and keep the header CTA `white-space: nowrap`).

## 4. Technical & SEO Standards
- **Non-indexable previews:** Every preview page and the root index must include `<meta name="robots" content="noindex, nofollow, noarchive">`.
- **WhatsApp / Open Graph Previews:** Every preview must include `og:type`, `og:title` (`<Name> | Website Preview`), `og:description`, absolute `og:url` (`https://devravik.github.io/previews/<Slug>/`), absolute `og:image` (`https://devravik.github.io/previews/<Slug>/og-image.jpg`), `og:image:width` (`1200`), `og:image:height` (`630`), and `twitter:card` (`summary_large_image`), backed by a real `1200 × 630` `og-image.jpg` containing `"Website Concept by Ravi Gupta"`.
- **Structured Data:** Include valid JSON-LD (`Physician`, `MedicalClinic`, `LocalBusiness`, etc.) inside `<script type="application/ld+json">`.
- **Accessibility:** Maintain WCAG AA contrast (`>= 4.5:1` normal text, `>= 3:1` UI), visible `:focus-visible` outlines, `@media (prefers-reduced-motion: reduce)`, and `@media (forced-colors: active)`.
- **Engineering Intelligence Loop:** Before finishing any preview, run `detect → attribute → prioritize → repair → verify`:
  - Validate `previews.json` (`python3 -m json.tool`).
  - Validate JSON-LD (`json.loads`).
  - Validate inline JS (`node --check`).
  - Check all internal links, images, and responsive breakpoints.
