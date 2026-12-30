# Covebridge Systems LLC — SMB Automation ROI & Payback Calculator

A sleek, iPhone-first, zero-backend, single-file (`index.html`) ROI & Payback Calculator designed for live B2B consulting discovery calls and post-call follow-ups.

## Features

- **Zero Dependencies / Standalone**: Works directly via `file://` or any static host with no external CDNs, frameworks, or backend services.
- **High-Trust Advisory UI**: Crisp light theme default for client-facing calls with a subtle dark mode toggle, tabular numerals, and optional Client Name & Prepared Date fields.
- **iPhone-First Ergonomics**: Every interactive button, preset pill, slider, and numeric input meets `>= 44px` touch-target sizing with `16px` input font sizes (preventing iOS Safari auto-zoom) and zero horizontal overflow.
- **One-Tap Industry Presets**: Realistic SMB benchmarks for `Steel / Fabrication`, `Field Service / HVAC`, `Wholesale / Distribution`, `Professional Services`, and `Custom`.
- **Live Executive Outputs**:
  - 4 Headline KPI Cards: `Year-1 Net Savings`, `Payback Period`, `12-Month ROI`, and `Hours Reclaimed / Yr` (with FTE equivalent).
  - Interactive 12-Month Cumulative Cash-Flow & Break-Even SVG chart with tap/hover month inspection and highlighted break-even marker.
  - 3-Scenario Sensitivity Strip (`Conservative 35%`, `Expected 55%`, `Aggressive 75%`) showing downside protection at a glance.
- **Client-Ready Exports**:
  - **Copy Plain-Text Summary**: Copies a clean, structured brief formatted for iMessage, Apple Notes, or email follow-ups.
  - **Print / Save 1-Page PDF**: Uses a dedicated `@media print` stylesheet to produce a sharp, 1-page Covebridge Systems LLC executive ROI brief.

## Usage

### Local (Zero Setup)
Open `index.html` directly in Safari, Chrome, or Edge, or preview locally:

```bash
python3 -m http.server 8769 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:8769/`.

### iPhone Discovery-Call Setup
1. Host `index.html` on any static URL (Cloudflare Pages, Netlify Drop, Vercel, GitHub Pages, or a private S3/R2 bucket).
2. Open the URL in iOS Safari.
3. Tap **Share → Add to Home Screen** to launch it full-screen like a native app during client meetings.

## Customization Notes

All configuration lives inside `index.html`:

- **Industry Presets**: Edit the `PRESETS` object in the inline `<script>` to update default headcount, loaded hourly rate, manual hours/week, monthly error/rework cost, capture %, implementation fee, or monthly retainer.
- **Brand & Palette**: Update the CSS custom properties in `:root` and `[data-theme="dark"]` (`--brand`, `--brand-accent`, `--positive`, etc.) or replace the inline SVG mark inside `.brand-mark`.
- **Financial Methodology**: The `computeMetrics()` function calculates:
  - `hoursReclaimed = staff * hoursPerWeek * 52 * (capture / 100)`
  - `annualGrossSavings = (hoursReclaimed * hourlyRate) + (monthlyErrorCost * 12 * (capture / 100))`
  - `year1Investment = implementationFee + (monthlyRetainer * 12)`
  - `year1NetSavings = annualGrossSavings - year1Investment`
  - `paybackMonths = implementationFee / ((annualGrossSavings / 12) - monthlyRetainer)`

## Files

- `index.html` — Complete standalone application
- `README.md` — Usage, hosting, and customization guide
