# Saksham Sharma: CRM and RevOps portfolio

**Live site: https://sakshamrevops.github.io**

A walk-through of real client builds in HubSpot, Zoho, GoHighLevel and Salesforce, plus the n8n, Make and Zapier automations around them. Each client is a room: the problem, the build, the screenshots and the result measured in that client's own CRM.

## What's on the site

- **The reporting wall:** 11 client dashboards (HubSpot, Zoho Analytics, Salesforce) in a scroll-driven 3D carousel.
- **Client rooms:**
  - Gienic (Zoho One, WooCommerce, Xero): $140K MRR recovered within 90 days, $488K revenue
  - Gillespie Landscape (HubSpot, JobTread, n8n): $4.5M pipeline tracked
  - Kulu (HubSpot custom app, QuickBooks, Make.com, Claude automations): operating system for about 23 users
  - Adrian Magnus (HubSpot, 20+ connected apps): $276K revenue in 60 days, up $80K
  - MyNYCDentist (HubSpot, clinic systems, Make.com, n8n): about 80% of repetitive admin work automated
  - Wadhwani Foundation (Zoho One to HubSpot, custom React platform, n8n): 3.74M records migrated in 6 weeks
  - Elev8 Media (HubSpot, Smartlead, Instantly, Dripify): 218 presentations booked, $153K revenue supported in 30 days
  - Each room ends with a scope block: mandate, headline numbers, numbered deliverables, stack and reported outcome.
- **Study collection:** more builds grouped by platform: HubSpot, GoHighLevel, n8n, Make, Zapier and Salesforce.
- **Results checklist, credentials and visitor questions.**

## How it's built

- One static `index.html` with no frameworks and no build step at runtime.
- Motion is hand-written: CSS 3D transforms plus a single `requestAnimationFrame` loop driven by scroll. It covers the gallery model, the tool-logo flight stages and the dashboard carousel. Reduced-motion users get a still version.
- Images are AVIF with WebP fallback, at two sizes (800 and 1400 px). They lazy-load with explicit dimensions, so nothing jumps while loading. The first load is about 330 KB on desktop.
- SEO:
  - A meta description, a canonical URL and Open Graph and Twitter tags.
  - JSON-LD for `Person`, `ProfessionalService` and `FAQPage`.
  - A `robots.txt` and a `sitemap.xml`.
- The font is Archivo (variable width), self-hosted.

## Structure

```
index.html      the whole site (markup, styles, script)
imgo/           screenshots: {name}-{800|1400}.{avif|webp}
fonts/          Archivo variable font
og.jpg          social share image (1200x630)
robots.txt, sitemap.xml
```

## Contact

Book a 30-minute call: https://calendly.com/automation-ai-consultant-sharma/30min

All screenshots are from real client builds and are shared with permission.
