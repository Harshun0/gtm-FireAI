# Outbound Bench

A single-page, zero-dependency toolkit for go-to-market work. No sign-up, no API key, no backend — every tool runs entirely in the browser via `outbound-bench.html`. Open the file directly or host it on any static platform.

## Tools

### 1. ICP Lead Scorer
Upload a CSV of companies (`company,industry,employees,region,signal`) and rank them against your ideal customer profile. Set fit industries, regions, buying signals, an employee size range, and weights across four signals (must total 100). Each company gets a score, a High/Medium/Low priority tag, and a plain-English reason for the score. Results export as a ranked CSV.

### 2. ICP Worksheet Builder
A nine-field form covering the full ideal-customer-profile picture: offer and problem solved, target industry and exclusions, company size, target regions, buyer role and decision process, observable buying signals, data gaps and assumptions, the qualification metric, and review history. Fill it once, generate a clean Markdown document, copy or download it.

### 3. Cold Email Builder
Builds a cold email around three beats — a specific observation, why it matters to the recipient's role, and one low-friction question — kept under an 80-word cap with a live word counter. Pick a persona/problem pairing (VP Sales, CFO, VP Eng, Head of Support) and an ask style, and it assembles a subject line and body ready to copy.

### 4. Outreach Pattern Picker
Pick what an audit actually found on a prospect's site (missing meta description, broken element, unindexed blog, a competitor gap, a clean site, or no audit at all) and get the matching outreach pattern with your variables filled in, plus the standard 4-touch follow-up sequence (day 0, 3, 10, 21) with the angle for each touch.

### 5. MEDDIC Scorecard
Score a deal across the six MEDDIC elements (Metrics, Economic Buyer, Decision Criteria, Decision Process, Identify Pain, Champion) from 0–2 each, with a note field for evidence from the call. Produces a total out of 12 and a verdict — qualified, gappy, or not a deal — and a 0 on Economic Buyer or Identify Pain overrides the total regardless of the sum.

### 6. Plain-Copy Linter
Paste a draft and get it checked against ten plain-writing rules: flags sentences over 15 words, hedge phrases ("just", "really", "I think", "hope this email finds you well", etc.), stacked adjectives, and likely passive voice, alongside a word/sentence count.

## Usage

Open `outbound-bench.html` in any browser, or deploy it as-is to Netlify, Vercel, GitHub Pages, or any static host. No build step, no install, no environment variables.
