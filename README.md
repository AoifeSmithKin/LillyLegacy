# Lilly Legacy

**Celebrating 150 Years — Kinsale**

*Inspired by the celebration of Lilly's 150th Anniversary. Exceptional people doing exceptional things. Celebrating 150 years of innovation, impact, and a legacy that inspires our future.*

A motivational quote app built for the Lilly Kinsale site, featuring 365 Lilly-only quotes that reflect the values, culture, and mission of Eli Lilly and Company. One quote for every day of the year.

---

## Overview

Lilly Legacy is a single-file React application designed for daily use across the Kinsale manufacturing site. It delivers motivational quotes from Lilly's founders, leaders, values, and site culture — organised across six pillars that reflect how we work, why we work, and who we work for.

The app is built to Lilly brand guidelines (Lilly Red, IBM Plex Sans, WCAG AA contrast) and deploys as a static single-page app via GitHub Pages with no build pipeline required.

---

## Quote Library

**365 quotes** sourced from across the Lilly ecosystem:

| Source | Examples |
|---|---|
| Lilly Founders | Colonel Eli Lilly, J.K. Lilly Sr., J.K. Lilly Jr. |
| Modern Leaders | David A. Ricks (Chairman & CEO), Daniel Skovronsky (CSO) |
| Company Values | Integrity, Excellence, Respect for People |
| Kinsale Site Culture | Shipping Operations, Quality Culture, DigiApps / C4E, Safety Culture |
| Lilly Principles | GMP, EHS, Continuous Improvement, DEI, Supply Chain, Patient Promise |

### Six Pillars

| Pillar | Icon | Count | Themes |
|---|---|---|---|
| Values & Integrity | 🏛 | 69 | Ethics, trust, compliance, heritage, Lilly values |
| Quality & Safety | 🛡 | 67 | GMP, EHS, SOPs, data integrity, safety culture, zero incidents |
| Innovation & Growth | 🚀 | 66 | R&D, digital transformation, learning, DigiApps, curiosity |
| People & Team | 🤝 | 57 | Teamwork, mentorship, DEI, leadership, wellbeing |
| Operations Excellence | ⚙️ | 48 | Supply chain, lean, cold chain, warehouse, GDP, scheduling |
| Patient Focus | ❤️ | 58 | Patient centricity, purpose, access, Lilly mission |

### Quote Eras

Each quote is tagged with an era to show the thread from Lilly's founding to today:

- **Founding Era** — Colonel Eli Lilly and the origins of the company
- **Legacy** — J.K. Lilly Sr., J.K. Lilly Jr., and early Lilly history
- **Modern Lilly** — Current leadership, values, and company-wide principles
- **Kinsale** — Quotes specific to the Lilly Kinsale site and its teams

---

## Features

### Core

- **Quote of the Day** — auto-selects based on the calendar day (day 1–365)
- **Focus mode** — single quote display with smooth fade transitions
- **Gallery mode** — browse all quotes in a responsive card grid
- **Category filtering** — filter by any of the six pillars, with live counts
- **Search** — find quotes by keyword, author, or role
- **Favourites** — heart any quote, filter to show saved favourites only
- **Autoplay** — cycles quotes every 6 seconds for passive display
- **"Inspire Me" button** — random quote generator

### Kiosk / TV Mode

Full-screen dark mode designed for wall-mounted screens in common areas (canteen, warehouse, gowning rooms). Features:

- Large typography optimised for distance reading
- Auto-cycles every 8 seconds with smooth crossfade
- Displays date, era badge, and category
- Tap anywhere to exit
- No visible controls — clean, immersive display

### Quote of the Day Poster

Generates a branded poster image (PNG) for each quote, ready for printing or sharing:

- Lilly Red header bar with Lilly Legacy branding
- Quote text, author, role, category, and date
- "Save Poster" downloads a high-res PNG (1200px wide)
- "Copy Text" copies the formatted quote to clipboard
- Designed for A4 printing on site noticeboards

### Submit a Quote

Form for Kinsale team members to contribute their own quotes:

- Fields: quote text, author name, role/title, category
- Submitted quotes are added to the collection instantly (tagged as Kinsale era)
- Confirmation includes a link to email DigiApps for permanent inclusion

### DigiApps Contact

Email integration throughout the app for error reporting and support:

- All links open the user's email client with a pre-filled subject: `LilQuotes: [topic]`
- Contact points: footer, poster errors, poster help, submit form confirmation, no-results page
- Email: `DigiApps@elililly.onmicrosoft.com`

---

## Branding & Accessibility

Built to Eli Lilly brand guidelines:

- **Primary colour**: Lilly Red (`#D31710`)
- **Typography**: IBM Plex Sans (primary), Playfair Display (quotes)
- **Text colour**: Lilly Black (`#191919`) — never `#000000`
- **Contrast**: WCAG AA compliant for all text/background combinations
- **No gradients** — solid colours only, per Lilly brand rules
- **Sentence case** for body copy, no all-caps body text

---

## Tech Stack

| Component | Detail |
|---|---|
| Framework | React (single-file JSX) |
| Styling | Inline styles with Lilly brand CSS variables |
| Fonts | Google Fonts (IBM Plex Sans, Playfair Display) |
| Poster generation | HTML5 Canvas API (PNG export) |
| Clipboard | `document.execCommand("copy")` with textarea fallback |
| Deployment | GitHub Pages (static, no build pipeline) |
| Dependencies | None — self-contained single file |

---

## Deployment

The app is a single `.jsx` file that renders as a React artifact. To deploy to GitHub Pages:

1. Place `index.html` in the repository
2. Ensure GitHub Pages is enabled in repository settings
3. No build step, bundler, or node_modules required

---

## File Structure

```
├── index.html           # Complete application (single file)
├── README.md            # This file
```

---

## Support

For issues, feedback, or quote submissions:

**Email**: [DigiApps@elililly.onmicrosoft.com](mailto:DigiApps@elililly.onmicrosoft.com?subject=LilQuotes%3A%20General%20Enquiry)

Use subject line: `LilQuotes: [your topic]`

---

## Future Enhancements

Potential additions for future iterations:

- Teams integration via Power Automate (daily quote to a channel)
- "Who said it?" quiz mode with leaderboard
- Dark/light theme toggle
- QR codes on printed posters linking back to the app
- Weekly poster pack (Mon–Fri) for shift leads
- Quote categories mapped to Lilly events (Safety Week, Quality Month)
- Multilingual support (Irish / Gaeilge)
- "On this day in Lilly history" companion facts

---

*Lilly Kinsale — We Make Quality Medicine & Data*
