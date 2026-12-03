# Site unslop redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Apply the fuller unslop design to the Jekyll site and clean its content.

**Architecture:** Same Jekyll layout and includes. Tokens move into `_variables.scss`; components read only tokens. One shared `.link-buttons` component replaces the `.pub-item`-scoped `.pub-links`.

**Tech Stack:** Jekyll 4.3, Sass (`@use`), Google Fonts (IBM Plex Sans, IBM Plex Sans KR, IBM Plex Mono), Font Awesome 6.5.1, Academicons.

**Spec:** `docs/superpowers/specs/2026-12-04-site-unslop-design.md`

## Global Constraints

- Text roles: primary #171a2b, secondary #4b5565, muted #6b7487. Accent #111535. Hairline rgba(23,26,43,0.08). Raised #f4f5f8.
- Sizes 12/13/14/15/16/20/32. Weights 400/500, 600 only for own name in authors.
- Spacing on 4px grid. Radius 6/8/12. Easing cubic-bezier(0.22, 1, 0.36, 1), 150ms, color/border/background only.
- No em dash, no emoji, no italic emphasis in rendered pages.
- Do not merge. Serve locally for the user.

## Review Focus

- Long Korean titles on a 390px screen: no mid-word breaks (`word-break: keep-all`).
- Pub without thumb (`thumb: ""`): layout keeps the title column aligned.
- Project detail page link buttons look the same as on the homepage.
- Keyboard focus: every link and filter button shows a visible ring.
- Nav at 390px: name stays on one line, links stay reachable.

---

### Task 1: Tokens, base, nav, footer

**Files:** `_sass/_variables.scss`, `_sass/_base.scss`, `_sass/_nav.scss`, `_layouts/default.html`, `_includes/nav.html`, `_includes/footer.html` (new), `_config.yml`

- [ ] Replace tokens per Global Constraints. Add `--font-sans`, `--font-mono`, `--ease`.
- [ ] Load fonts in `default.html` with preconnect and `display=swap`. Include `footer.html`.
- [ ] Inline links: underline at 30% accent, solid on hover. `:focus-visible` ring 2px accent, offset 2px.
- [ ] Nav: white, sticky, hairline bottom, 56 tall; mobile two rows.
- [ ] Footer: `© {{ site.time | date: '%Y' }} Jinwon Kim · Privacy`.
- [ ] `_config.yml`: `url: "https://mqjinwon.com"`, exclude `docs/`. Blog link `/blogs/`.
- [ ] Verify: `jekyll build` exits 0. Commit.

### Task 2: Profile and sections

**Files:** `_includes/profile.html`, `_includes/news.html`, `_includes/publications.html`, `_includes/awards.html`, `_includes/projects.html`, `_layouts/project.html`, `_sass/_profile.scss`, `_sass/_sections.scss`

- [ ] Profile left-aligned, photo 128 with hairline ring, mailto email, Google-tool paragraph removed.
- [ ] Date column (`.meta-date`, mono, tabular, width 64) shared by News and Awards. Remove 🎉.
- [ ] `.link-buttons` shared component (28 tall, radius 6, hairline). Used by pubs and project detail.
- [ ] Pubs: thumb 144x96 / mobile 96x64, venue mono, "* Corresponding author" note.
- [ ] Projects: radius 12 card, hairline, border-only hover.
- [ ] Verify: build, screenshot 1280 and 390. Commit.

### Task 3: Content

**Files:** `_config.yml` (bio), `_data/news.yml`, `_data/awards.yml`, `_data/publications.yml`, `_projects/*.md`

- [ ] Changes exactly as listed in spec "Content changes".
- [ ] Verify: built `index.html` has no `—`, no `🎉`, no `<em>` in bio, has `mailto:` and `/privacy/` in footer. Commit.

### Task 4: Serve locally

- [ ] `jekyll serve` on port 4000 in the background. Give the user the URL.
