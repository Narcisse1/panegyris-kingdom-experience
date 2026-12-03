# Panegyris — The Kingdom Experience

Delegate registration site for *Panegyris: The Kingdom Experience* (Christ Generation Ministries), 10–13 December 2026, Bamenda.

- `index.html` — the whole site: registration form, confirmation ticket, styles and script.
- `seal.png` — Christ Generation Ministries seal.

Live: https://panegyris-kingdom-experience.netlify.app

## How registrations are collected

The form submits to **Netlify Forms** (form name `registration`). Each submission appears under
*Netlify → panegyris-kingdom-experience → Forms*, where it can be exported as CSV.
Email notifications to kingdomnowexperience@gmail.com are set under
*Forms → Form notifications → Add notification → Email notification*.

If the automatic submission fails, the page offers the visitor email and WhatsApp buttons instead.

## Deploying

Static site, no build step. Deploy the folder as-is to Netlify (form detection must be enabled).
