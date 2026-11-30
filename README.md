Obsidian Dashboard
/* ==========================================================================
   Vibrant Bento-Box Dashboard for Obsidian (Zero Third-Party Plugins)
   Usage: Add `cssclasses: [bento-dashboard]` to your note's YAML frontmatter
   ========================================================================== */

.bento-dashboard {
  --bento-gap: 16px;
  --bento-radius: 14px;
  --card-coral: #ff5e7e;
  --card-amber: #ff9f1c;
  --card-emerald: #10b981;
  --card-cyan: #06b6d4;
  --card-violet: #8b5cf6;
}

/* Widen the page canvas so the bento grid has room to breathe */
.markdown-preview-view.bento-dashboard .markdown-preview-sizer,
.markdown-source-view.bento-dashboard .cm-sizer {
  max-width: 1200px !important;
  width: 95% !important;
  margin: 0 auto;
}

/* Hide the default inline H1 title if you use a custom hero banner */
.bento-dashboard .inline-title {
  display: none;
}

/* --------------------------------------------------------------------------
   Bento Grid Container: [!bento-grid]
   -------------------------------------------------------------------------- */
.bento-dashboard .callout[data-callout="bento-grid"] {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0 0 var(--bento-gap) 0 !important;
}

.bento-dashboard .callout[data-callout="bento-grid"] > .callout-title {
  display: none;
}

.bento-dashboard .callout[data-callout="bento-grid"] > .callout-content {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: var(--bento-gap);
  padding: 0 !important;
}

/* --------------------------------------------------------------------------
   Bento Cards: [!bento] with span and color metadata
   -------------------------------------------------------------------------- */
.bento-dashboard .callout[data-callout="bento"] {
  grid-column: span 4; /* Default: 3 cards per row on desktop */
  margin: 0 !important;
  border-radius: var(--bento-radius) !important;
  border: 1px solid rgba(255, 255, 255, 0.14) !important;
  border-top-width: 5px !important;
  background-color: var(--background-secondary) !important;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.12);
  padding: 16px 18px !important;
  transition: transform 0.16s ease, box-shadow 0.16s ease;
  display: flex;
  flex-direction: column;
}

.bento-dashboard .callout[data-callout="bento"]:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 24px rgba(0, 0, 0, 0.18);
}

/* Column Span Modifiers (12-column grid) */
.bento-dashboard .callout[data-callout="bento"][data-callout-metadata*="span-12"] { grid-column: span 12; }
.bento-dashboard .callout[data-callout="bento"][data-callout-metadata*="span-8"]  { grid-column: span 8; }
.bento-dashboard .callout[data-callout="bento"][data-callout-metadata*="span-6"]  { grid-column: span 6; }
.bento-dashboard .callout[data-callout="bento"][data-callout-metadata*="span-4"]  { grid-column: span 4; }
.bento-dashboard .callout[data-callout="bento"][data-callout-metadata*="span-3"]  { grid-column: span 3; }

/* Vibrant Accent Themes */
.bento-dashboard .callout[data-callout="bento"][data-callout-metadata*="coral"] {
  border-top-color: var(--card-coral) !important;
  background: linear-gradient(160deg, rgba(255, 94, 126, 0.14) 0%, var(--background-secondary) 55%) !important;
}
.bento-dashboard .callout[data-callout="bento"][data-callout-metadata*="coral"] .callout-title {
  color: var(--card-coral) !important;
}

.bento-dashboard .callout[data-callout="bento"][data-callout-metadata*="amber"] {
  border-top-color: var(--card-amber) !important;
  background: linear-gradient(160deg, rgba(255, 159, 28, 0.14) 0%, var(--background-secondary) 55%) !important;
}
.bento-dashboard .callout[data-callout="bento"][data-callout-metadata*="amber"] .callout-title {
  color: var(--card-amber) !important;
}

.bento-dashboard .callout[data-callout="bento"][data-callout-metadata*="emerald"] {
  border-top-color: var(--card-emerald) !important;
  background: linear-gradient(160deg, rgba(16, 185, 129, 0.14) 0%, var(--background-secondary) 55%) !important;
}
.bento-dashboard .callout[data-callout="bento"][data-callout-metadata*="emerald"] .callout-title {
  color: var(--card-emerald) !important;
}

.bento-dashboard .callout[data-callout="bento"][data-callout-metadata*="cyan"] {
  border-top-color: var(--card-cyan) !important;
  background: linear-gradient(160deg, rgba(6, 182, 212, 0.14) 0%, var(--background-secondary) 55%) !important;
}
.bento-dashboard .callout[data-callout="bento"][data-callout-metadata*="cyan"] .callout-title {
  color: var(--card-cyan) !important;
}

.bento-dashboard .callout[data-callout="bento"][data-callout-metadata*="violet"] {
  border-top-color: var(--card-violet) !important;
  background: linear-gradient(160deg, rgba(139, 92, 246, 0.14) 0%, var(--background-secondary) 55%) !important;
}
.bento-dashboard .callout[data-callout="bento"][data-callout-metadata*="violet"] .callout-title {
  color: var(--card-violet) !important;
}

/* Card Header Styling */
.bento-dashboard .callout[data-callout="bento"] > .callout-title {
  font-size: 1.05em;
  font-weight: 700;
  letter-spacing: 0.02em;
  margin-bottom: 10px;
  padding-bottom: 8px;
  border-bottom: 1px solid var(--background-modifier-border);
}

.bento-dashboard .callout[data-callout="bento"] > .callout-content {
  font-size: 0.94em;
  flex-grow: 1;
}

/* Clean up lists & quick-link pills inside cards */
.bento-dashboard .callout[data-callout="bento"] ul {
  padding-left: 18px;
  margin: 4px 0;
}

.bento-dashboard .callout[data-callout="bento"] li {
  margin-bottom: 6px;
}

/* Compact styling for native Obsidian ```query``` blocks inside cards */
.bento-dashboard .callout[data-callout="bento"] .internal-query {
  border: none !important;
  background: transparent !important;
  padding: 0 !important;
  margin: 0 !important;
}

.bento-dashboard .callout[data-callout="bento"] .internal-query .internal-query-header {
  display: none !important; /* Hides the raw search string for a cleaner card look */
}

.bento-dashboard .callout[data-callout="bento"] .search-result-container {
  max-height: 220px;
  overflow-y: auto;
  padding: 0 !important;
}

/* --------------------------------------------------------------------------
   Responsive Breakpoints (Tablets & Phones)
   -------------------------------------------------------------------------- */
@media (max-width: 900px) {
  .bento-dashboard .callout[data-callout="bento"] {
    grid-column: span 6 !important;
  }
  .bento-dashboard .callout[data-callout="bento"][data-callout-metadata*="span-12"] {
    grid-column: span 12 !important;
  }
}

@media (max-width: 600px) {
  .bento-dashboard .callout[data-callout="bento"] {
    grid-column: span 12 !important;
  }
}
