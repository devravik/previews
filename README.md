# Web Previews - Usage & Skill Guide

Static web page previews hosted at `https://devravik.github.io/previews/`, built using the `preview-generator` skill and governed by [AGENTS.md](AGENTS.md).

---

## Quick Start: Using the `preview-generator` Skill

1. **Open `/var/www/previews` in Antigravity (`agy`).**
2. **Invoke or reference the skill** with any snippet you have (Google Maps copy-paste, directory text, or just a name + phone + locality):

   ```text
   Use preview-generator to create a preview for:
   Dr. Example Name
   4.9 (120) · Dentist
   Sector 78, Noida · +91 98XXXXXXXX
   Open · Closes 8 PM
   ```

   *(You can also mention `@preview-generator` or `/goal` if you want it to research, build, verify, and push end-to-end.)*

3. **What the skill does automatically:**
   - **Researches** the business/doctor via web search for verified credentials, services, hours, fees, address, and reviews (without inventing missing facts).
   - **Fetches a unique photo** from Pexels or Unsplash using keys in `/var/www/previews/.env` (saved locally to `<Slug>/images/hero-still.jpg`).
   - **Chooses a distinct layout** tailored to the data (never cloning an existing preview) while following [AGENTS.md](AGENTS.md) anti-AI-slop, taxonomy, typography, and inline-icon rules.
   - **Adds SEO & privacy metadata:** `<meta name="robots" content="noindex, nofollow, noarchive">` and JSON-LD structured data.
   - **Registers the preview** in [previews.json](previews.json) so it appears on the root [index.html](index.html) directory page.
   - **Verifies** JSON, JSON-LD, and inline JS before committing and pushing to `main`.

---

## Image API Setup (`.env`)

Copy `.env.example` to `.env` (already gitignored) and add your Pexels and/or Unsplash keys:

```bash
cp .env.example .env
```

```env
PEXELS_API_KEY=your_pexels_key
UNSPLASH_ACCESS_KEY=your_unsplash_access_key
```

- Keys are read from `/var/www/previews/.env` at generation time.
- `.env` is ignored by `.gitignore` and will never be committed.

---

## Project Structure

```text
/var/www/previews/
├── AGENTS.md                  # Anti-AI-slop, taxonomy, typography & UI rules
├── previews.json              # Dynamic list of previews rendered on index.html
├── index.html                 # Root preview directory page
├── robots.txt                 # Disallows search engine crawling
├── .env.example               # Template for PEXELS_API_KEY & UNSPLASH_ACCESS_KEY
├── Dr_Khushboo_Singh/         # Preview 1
├── Dr_Rajan_Jaiswal/          # Preview 2
└── Dr_Anurag_Maheshwari/      # Preview 3
```

---

## Skill Location

The `preview-generator` skill is installed at:
- `/home/ravi/.agents/skills/preview-generator/SKILL.md`
- Symlinked at `/home/ravi/.gemini/config/skills/preview-generator`
