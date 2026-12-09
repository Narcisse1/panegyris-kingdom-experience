# Panegyris — The Kingdom Experience

Delegate registration site for *Panegyris: The Kingdom Experience* (Christ Generation Ministries), 10–13 December 2026, Bamenda.

- `index.html` — the whole site: registration form, confirmation ticket, styles and script.
- `seal.png` — Christ Generation Ministries seal.

Live: https://narcisse1.github.io/panegyris-kingdom-experience/

## How registrations are collected

Each registration is sent by [FormSubmit](https://formsubmit.co) as an email to
kingdomnowexperience@gmail.com. FormSubmit sends a one-time activation email to that
address on the first submission; registrations are delivered only after it is confirmed.

If sending fails, the page offers the visitor email and WhatsApp buttons instead.

## Deploying

Static site, no build step, served by GitHub Pages from the `main` branch root.
Pushing to `main` updates the live site within a minute or two.
