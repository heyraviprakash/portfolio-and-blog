# Ravi Prakash — Professional Portfolio

A clean, production-grade Astro website presenting Ravi Prakash's professional profile, case studies, career experience, recognition, skills, education, and contact information.

## Run locally

Install Node.js (LTS), open a terminal in this folder, and run:

```bash
npm install
npm run dev
```

Open the local URL printed by Astro (`http://localhost:3000`).

## Website content

- **Home (`/`):** professional introduction, key metrics, core stack, case studies, recognition highlights, and current role.
- **Experience (`/experience/`):** career history and education with interactive filters and PDF print support.
- **Recognition (`/recognition/`):** delivery commendations, milestones, and academic credentials.
- **About (`/about/`):** professional summary, working approach, and full tools & skills list.
- **Contact (`/contact/`):** email (with copy button), LinkedIn, and GitHub.

## Site mode: portfolio or freelance

At the top of `src/config/site.ts`:

```ts
export const freelanceMode = false;
```

- `false` (current): portfolio only. The Services page, availability, and "hire me" sections are hidden, and `/services/` redirects to the home page.
- `true`: shows the Services page, time-zone availability, project call-to-actions, and client-focused wording.

## Where to make common manual changes

| What you want to change | File to edit |
| --- | --- |
| Name, bio, hero, core stack, case studies, recognition, experience, education, skills | `src/config/site.ts` |
| Brand name / logo mark | `src/components/BrandMark.astro` |
| Top navigation bar & mobile menu | `src/components/Header.astro` |
| Footer links & copyright | `src/components/Footer.astro` |
| Colors, fonts, dark mode, container width, border radius | `src/styles/tokens.css` |
| Reset, typography, container, motion & print styles | `src/styles/base.css` |
| Header, footer, navigation & theme switcher styles | `src/styles/layout.css` |
| Buttons, links, metadata, tabs, cards, CTA band & modals | `src/styles/components.css` |
| Page layouts & responsive breakpoints | `src/styles/pages.css` |
| CSS import order | `src/styles/global.css` |
| SEO & Google Schema.org (`Person`, `ProfilePage`, `BreadcrumbList`) | `src/lib/seo.ts` |

## Project structure

```text
public/
  images/              Active portrait & fallback image
  favicon.svg          Site icon
  llms.txt             Plain-text summary for crawlers
  robots.txt           Search crawler rules
  site.webmanifest     Web app metadata
src/
  config/site.ts       Single source of truth for all site content & toggles
  lib/
    seo.ts             Schema.org JSON-LD builder for Google identity
  layouts/
    BaseLayout.astro   Shared page shell (<head>, Header, main slot, Footer, scripts)
  components/
    BrandMark.astro    Reusable brand link/mark
    Header.astro       Sticky top navigation & mobile drawer
    Footer.astro       Footer links & theme switcher
    AvailabilityPanel.astro  Time-zone availability (used when freelanceMode = true)
    CtaBand.astro      Reusable call-to-action band
    PageIntro.astro    Shared inner-page header
    ServicesGrid.astro Freelance services grid
  pages/               One file per route (+ sitemap.xml.ts)
  styles/
    global.css         Font & stylesheet imports only
    tokens.css         Theme colors, fonts, dark mode & sizing variables
    base.css           Reset, typography, container, motion & print
    layout.css         Header, nav, footer & theme switch
    components.css     Buttons, links, tabs, cards, CTA band & modals
    pages.css          Section layouts & responsive breakpoints
```
