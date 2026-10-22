---
name: yanga-visualizer
description: "Adapt standalone interactive HTML visualizations, concept explainers, and simulators into the Yanga cybersecurity blog. Use when the user provides an HTML file (uploaded or referenced) containing an interactive demo, animation, or educational visualization and wants it integrated into the Yanga site with the correct nav, styling, hero section, and section page card. Also trigger when the user says things like 'add this visualization', 'adapt this to the site', 'put this in pentesting/AI/frontier', or references adding an interactive explainer to the blog."
---

# Yanga Interactive Visualizer — Adaptation Skill

## Purpose

Take standalone single-file HTML visualizations (concept explainers, attack simulators, protocol animations, etc.) and adapt them into fully integrated Yanga blog pages with the correct site chrome, styling, and navigation.

## When to Use

- User uploads or references a standalone `.html` file containing an interactive visualization
- User asks to "add this to the site" or "put this in [section]"
- User wants a new concept explainer page under any section (Pentesting, AI Pentesting, Frontier)

## Site Architecture Reference

### File structure

```
yanga/
├── index.html                  # Homepage
├── favicon.svg
├── css/style.css               # Master stylesheet
├── js/
│   ├── matrix.js               # Matrix rain canvas
│   ├── global.js               # Search, scroll-to-top, TOC, reading progress
│   └── quotes.js               # Homepage quote typer
├── pages/
│   ├── blog.html               # Blog listing
│   ├── about.html
│   ├── tools.html
│   ├── clearance.html          # Certifications
│   ├── augmentations.html      # Skills
│   └── ghost.html              # Personal
├── posts/                      # Blog articles
│   └── ai-red-teamer-001.html
└── projects/
    ├── pentesting.html         # Section landing pages
    ├── ai-red-teaming.html
    ├── frontier.html
    ├── pentest/                 # Sub-project pages
    │   ├── wifi-4way-handshake.html  # ← Example of adapted visualization
    │   ├── ad-attack-toolkit.html
    │   └── ...
    ├── ai/
    └── blockchain/
```

### Color palette

| Name       | Hex       | Usage                              |
|------------|-----------|-------------------------------------|
| Green      | `#00ff9d` | Primary accent, Pentesting section  |
| Pink       | `#ff006e` | AI Pentesting section               |
| Gold       | `#ffaa00` | Frontier section, Series tags       |
| Blue       | `#00d4ff` | Blockchain (archived), Dossier      |
| Red        | `#f85149` | Attack/danger states                |
| Purple     | `#bc8cff` | Crypto/key derivation states        |
| Orange     | `#d29922` | Warning/intermediate states         |

### Fonts

- Headings: `'Orbitron', sans-serif`
- Body/Code: `'Share Tech Mono', monospace`

### Nav structure (3 Sections + 3 Dossier)

**Sections dropdown:** Pentesting (green) → AI Pentesting (pink) → Frontier (gold)
**Dossier dropdown:** Clearance (green) → Augmentations (pink) → Ghost (blue)

## Step-by-Step Adaptation Process

### 1. Read the source visualization

Read the uploaded/referenced HTML file completely. Identify:
- All CSS (inline `<style>` blocks)
- All HTML structure (interactive elements, containers)
- All JavaScript (logic, state, animations)
- External dependencies (CDN imports)
- Color scheme used in the original

### 2. Determine target section and file path

Ask or infer which section this belongs to:
- **Pentesting** → `projects/pentest/[name].html`
- **AI Pentesting** → `projects/ai/[name].html`
- **Frontier** → `projects/frontier/[name].html` (create subfolder if needed)

### 3. Build the page shell

Use this exact template structure. Paths shown are for `projects/pentest/` — adjust `../../` vs `../` based on depth:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[TITLE] — GHOSTSEC</title>
  <meta name="description" content="[description]">
  <meta property="og:title" content="[TITLE]">
  <meta property="og:description" content="[short description]">
  <meta property="og:type" content="article">
  <meta property="og:site_name" content="GHOSTSEC">
  <meta name="twitter:card" content="summary">
  <meta name="twitter:title" content="[TITLE] — GHOSTSEC">
  <meta name="twitter:description" content="[short description]">
  <link rel="icon" type="image/svg+xml" href="../../favicon.svg">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/prism/1.29.0/themes/prism-tomorrow.min.css">
  <link rel="stylesheet" href="../../css/style.css">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Share+Tech+Mono&display=swap" rel="stylesheet">
</head>
<body>
<div class="reading-progress"></div>
<canvas id="matrix-bg"></canvas>
<div class="overlay">

  <!-- NAV — adjust paths based on file depth -->
  <nav>
    <a href="../../index.html" class="logo">GHOST<span>SEC</span></a>
    <div class="nav-links">
      <a href="../../index.html"><i class="fa-solid fa-house nav-icon"></i> Home</a>
      <a href="../../pages/blog.html"><i class="fa-solid fa-newspaper nav-icon"></i> Blog</a>
      <div class="nav-dropdown">
        <button class="dropdown-toggle"><i class="fa-solid fa-diagram-project nav-icon"></i> Sections</button>
        <div class="dropdown-menu">
          <a href="../pentesting.html" class="accent-green"><i class="fa-solid fa-skull-crossbones menu-icon"></i> Pentesting</a>
          <a href="../ai-red-teaming.html" class="accent-pink"><i class="fa-solid fa-robot menu-icon"></i> AI Pentesting</a>
          <a href="../frontier.html" class="accent-gold"><i class="fa-solid fa-atom menu-icon"></i> Frontier</a>
        </div>
      </div>
      <div class="nav-dropdown">
        <button class="dropdown-toggle"><i class="fa-solid fa-id-card nav-icon"></i> Dossier</button>
        <div class="dropdown-menu">
          <a href="../../pages/clearance.html" class="accent-green"><i class="fa-solid fa-certificate menu-icon"></i> Clearance</a>
          <a href="../../pages/augmentations.html" class="accent-pink"><i class="fa-solid fa-microchip menu-icon"></i> Augmentations</a>
          <a href="../../pages/ghost.html" class="accent-blue"><i class="fa-solid fa-ghost menu-icon"></i> Ghost</a>
        </div>
      </div>
      <a href="../../pages/tools.html"><i class="fa-solid fa-screwdriver-wrench nav-icon"></i> Tools</a>
      <a href="../../pages/about.html"><i class="fa-solid fa-terminal nav-icon"></i> About</a>
    </div>
    <div class="nav-utils">
      <button class="search-trigger" title="Search (Ctrl+K)"><i class="fa-solid fa-magnifying-glass"></i></button>
      <a href="https://github.com" title="GitHub" target="_blank"><i class="fa-brands fa-github"></i></a>
      <a href="#" title="RSS"><i class="fa-solid fa-rss"></i></a>
    </div>
  </nav>

  <!-- HERO -->
  <div class="project-hero">
    <a href="../[section].html" class="back-link"><i class="fa-solid fa-arrow-left"></i> BACK TO [SECTION NAME]</a>
    <h1>[PAGE TITLE]</h1>
    <p class="project-subtitle">[One-line description of the interactive content]</p>
    <div class="accent-bar" style="height:4px; background:[SECTION_COLOR]; margin:24px auto 0; max-width:240px;"></div>
    <div class="project-tags" style="margin-top:20px;">
      <span class="tag">[Tag 1]</span>
      <span class="tag">[Tag 2]</span>
      <!-- ... more tags ... -->
    </div>
    <div class="article-meta" style="margin-top:16px;">
      <span><i class="fa-solid fa-gamepad"></i> INTERACTIVE</span>
      <span><i class="fa-solid fa-[icon]"></i> [CATEGORY]</span>
      <span><i class="fa-regular fa-user"></i> LAURY</span>
    </div>
  </div>

  <!-- SIMULATOR CONTENT -->
  <div class="article-body" style="max-width:100%; padding:0;">
    <div class="simulator-wrap">
      <style>
        /* Scoped styles here — see Section 4 */
      </style>

      <!-- Adapted HTML content here -->
    </div>
  </div>

  <!-- FOOTER -->
  <footer>
    <p>&copy; 2026 GHOSTSEC — ALL CONNECTIONS ENCRYPTED — STAND ALONE COMPLEX</p>
    <div class="footer-links">
      <a href="https://github.com" target="_blank"><i class="fa-brands fa-github"></i> GitHub</a>
      <a href="https://twitter.com" target="_blank"><i class="fa-brands fa-x-twitter"></i> Twitter</a>
      <a href="#"><i class="fa-solid fa-rss"></i> RSS</a>
    </div>
  </footer>
</div>

<!-- SEARCH MODAL -->
<div class="search-overlay">
  <div class="search-box">
    <div class="search-input-wrap">
      <i class="fa-solid fa-magnifying-glass"></i>
      <input type="text" class="search-input" placeholder="Search posts..." autocomplete="off">
      <button class="search-close search-close-btn">ESC</button>
    </div>
    <div class="search-results"><div class="search-empty">Type to search posts...</div></div>
  </div>
</div>

<button class="scroll-top" aria-label="Scroll to top"><i class="fa-solid fa-chevron-up"></i></button>

<script src="../../js/matrix.js"></script>
<script src="../../js/global.js"></script>
<script>
  // Adapted JavaScript here
</script>
</body>
</html>
```

### 4. Restyle the CSS

All original CSS must be **scoped** inside `.simulator-wrap` to avoid conflicts with the site's `style.css`. Rules:

1. **Wrap everything** in `.simulator-wrap { ... }` as CSS custom properties
2. **Prefix every selector** with `.simulator-wrap` (e.g., `.hero` → `.simulator-wrap .hero`)
3. **Replace the color scheme** with Yanga values:

```css
.simulator-wrap {
  --bg: #0a0a0f;
  --s1: #0d1117;
  --s2: #161b22;
  --border: #30363d;
  --text: #e6edf3;
  --muted: #8b949e;
  --accent: #00ff9d;    /* Primary — was likely blue in original */
  --green: #3fb950;     /* Success states */
  --orange: #d29922;    /* Warning states */
  --red: #f85149;       /* Attack/danger states */
  --purple: #bc8cff;    /* Crypto/derivation */
  --cyan: #39d2c0;      /* Secondary info */
  --yellow: #e3b341;    /* Tertiary highlight */
}
```

4. **Replace fonts**:
   - Body: `font-family: 'Share Tech Mono', monospace;`
   - Headings: `font-family: 'Orbitron', sans-serif;`
   - Buttons: `font-family: 'Share Tech Mono', monospace;`
   - Code: `font-family: 'Share Tech Mono', Consolas, monospace;`

5. **Key visual patterns** to maintain:
   - Rounded borders: `border-radius: 8-16px`
   - Surface layering: `--bg` → `--s1` → `--s2`
   - Glow effects: `box-shadow: 0 0 Npx rgba(color, 0.3-0.5)`
   - Border styling: `1px solid var(--border)` with color highlights for states

6. **Info panels and result banners** should be placed ABOVE the main visualization stage (not below) with sticky positioning for visibility:

```css
.simulator-wrap .sticky-panels {
  position: sticky;
  top: 60px;
  z-index: 15;
  padding: 8px 0;
  background: var(--bg);
}
```

### 5. Adapt the JavaScript

- Keep ALL original logic intact — never simplify or remove functionality
- If the original uses `$` as a selector shorthand, keep it (won't conflict with jQuery since it's scoped)
- Ensure keyboard event listeners don't conflict with global.js (the search Ctrl+K handler)
- Keep all animation timings, state management, and mode switching

### 6. Add to the section landing page

After creating the visualization page, add a card to the appropriate section page (e.g., `projects/pentesting.html`):

- Add a `// CONCEPT EXPLAINERS` section label if it doesn't exist
- Add a post card linking to the new page:

```html
<p class="section-label">// <span>CONCEPT EXPLAINERS</span></p>
<div class="project-posts-grid">
  <a href="pentest/[filename].html" class="post-card" data-category="pentest">
    <div class="post-card-meta">
      <span class="tag tag-pentest">[Category Tag]</span>
      <span class="post-date">INTERACTIVE</span>
    </div>
    <h3 class="post-card-title">[Title]</h3>
    <p class="post-card-excerpt">[Description of the interactive content]</p>
    <div class="post-card-footer">
      <span class="read-time"><i class="fa-solid fa-gamepad"></i> INTERACTIVE</span>
    </div>
  </a>
</div>
```

### 7. Add hero tag to section page (if new topic)

If the visualization introduces a new topic not already in the section's hero tags, add it:

```html
<div class="hero-tags">
  <!-- existing tags -->
  <a href="#">[New Topic Tag]</a>
</div>
```

## Quality Checklist

Before delivering, verify:

- [ ] Full Yanga nav with correct relative paths for the file's depth
- [ ] All 3 Section links + 3 Dossier links present in nav dropdown
- [ ] Hero section with back link, title, tags, accent bar, and article meta
- [ ] CSS fully scoped with `.simulator-wrap` prefix
- [ ] Colors remapped to Yanga palette (especially primary accent → `#00ff9d`)
- [ ] Fonts replaced with Orbitron + Share Tech Mono
- [ ] ALL original HTML rows/elements preserved (never truncate interactive content)
- [ ] ALL original JavaScript preserved and functional
- [ ] Info panels / result banners positioned above the stage with sticky behavior
- [ ] Footer with copyright and social links
- [ ] Search modal included
- [ ] Matrix canvas background present
- [ ] Card added to the parent section landing page
- [ ] Hero tag added if new topic

## Section-Specific Accent Colors for Hero

| Section        | Accent Bar Color | Tag Color Class |
|----------------|-----------------|-----------------|
| Pentesting     | `#00ff9d`       | `tag-pentest`   |
| AI Pentesting  | `#ff006e`       | `tag-ai`        |
| Frontier       | `#ffaa00`       | `tag-frontier`  |

## Example: WiFi 4-Way Handshake (Reference Implementation)

See `/projects/pentest/wifi-4way-handshake.html` for a complete working example of this skill applied to a WPA2 handshake simulator. Key decisions made:

- Original blue accent (#58a6ff) → Yanga green (#00ff9d)
- Attack states kept as red (#f85149) — maps naturally
- Success states kept as green (#3fb950)
- Crypto/key derivation kept as purple (#bc8cff)
- Result banners + info panel moved above stage with sticky positioning
- 1488 lines total — large files are expected and normal for interactive content
- All 5 modes (normal + 4 attacks) with ~20 HTML rows preserved in full
