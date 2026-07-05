# JobFinder v2 — Session Recap (2026-07-05)

## Creation
- New repo `ucfzem/job-finder` with full single-page HTML job search app
- Deployed to `https://ucfzem.github.io/job-finder/`
- Deployed to Vercel: `https://job-finder-ucfzem-s-projects.vercel.app`

## Theme
- **Dark mode**: brown background, gold/yellow accents, warm white text
- **Light mode**: beige/brown background, gold accents, dark brown text
- Toggle button saved to localStorage

## APIs Integrated (all free, no key required)
1. **Arbeitnow** — France, Spain, Belgium, Netherlands
2. **Freehire** — Global (Europe + Africa), covers Morocco
3. **CosmoQuick** — Global job listings
4. **MeetFrank** — Per-country job search

## Languages
FR, EN, ES, NL, AR — full i18n for all UI text

## Features
- Country flag badges
- Filters: search, country, type, remote mode, category
- Sort: newest/oldest
- Stats cards with animation
- Job detail modal
- Source badge on each job card
- Demo data fallback if APIs fail
- Deduplication across APIs

## Fixes
- Flag badges now change language + filter country on click (instead of just country filter)
- Fixed Arbeitnow redirect to `www.` domain
- Fixed Freehire field mapping (company vs company_name, work_mode vs job_type)
- Added html tag stripping for descriptions
