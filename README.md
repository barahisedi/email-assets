# Barahi SEDI — Email Signature Assets

This repository stores the image assets and configuration used to render the **Barahi SEDI** HTML email signature (featuring contact details, social links, and promotional banner)[cite: 1, 2].

## Repository Contents & Asset Index

| File | Type | Role in Email Signature |
| :--- | :--- | :--- |
| `LOGO.png` | PNG | Primary **BARAHI SEDI** brand mark displayed on the left side of the signature block |
| `phone.png` | PNG | Landline phone icon next to office phone numbers |
| `mobile.png` | PNG | Mobile/cell icon next to the mobile number |
| `email.png` | PNG | Envelope icon next to the email address |
| `address.png` | PNG | Location pin icon next to the physical address (`Barahi SEDI, Sedi Height, Lakeside, Pokhara-18`) |
| `web.png` | PNG | Globe icon next to the website URL (`www.barahisedi.com`) |
| `v_line.png` | PNG | Vertical divider line separating the contact details column from the tagline/social column |
| `facebook.png` | PNG | Facebook (`f`) social media icon |
| `instagram.png` | PNG | Instagram camera social media icon |
| `youtube.png` | PNG | YouTube play-button social media icon |
| `Linkedin.png` | PNG | LinkedIn (`in`) social media icon *(note capital `L` in filename)* |
| `banner-composite.png` | PNG | Full-width promotional banner featuring lakeside/hillside scenery, quote (*"It's better to see something once than to hear about it a thousand times."*), and Barahi SEDI branding |
| `wrangler.jsonc` | JSONC | Cloudflare Wrangler configuration file (for deployment/routing if hosted via Cloudflare)[cite: 1, 2] |

## Layout Structure Overview

1. **Left Column:** `LOGO.png`[cite: 1, 2]
2. **Center Column:** Name, title, and contact rows paired with `phone.png`, `mobile.png`, `email.png`, `address.png`, and `web.png`[cite: 1, 2]
3. **Divider:** `v_line.png`[cite: 1, 2]
4. **Right Column:** Promotional tagline (*"8+ acres of hillside greenery await you..."*) above the social row (`facebook.png`, `instagram.png`, `youtube.png`, `Linkedin.png`)[cite: 1, 2]
5. **Bottom Banner:** `banner-composite.png` followed by the sales office contact bar[cite: 1, 2]

## Usage & Maintenance Notes

* **Exact Filenames:** Keep filenames and casing exact (such as `LOGO.png`, `Linkedin.png`, and `v_line.png`) so HTML `<img src="...">` references do not break on case-sensitive hosts.
* **Email Client Compatibility:** Because many email clients block or strip external CSS and SVGs, pre-rendered PNG assets and composite banners (`banner-composite.png`) are used for consistent rendering across mail clients.
* **Updating Assets:** Replace the corresponding `.png` file in place using the same filename and similar dimensions to update icons or the banner without changing signature HTML templates.
