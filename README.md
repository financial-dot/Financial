# Financial
Online make money machine
# JobHub – Affiliate Landing Page

This repository hosts a simple affiliate landing page built for GitHub Pages.  
It includes an auto‑redirect, manual list of offers, legal pages, and a static safeguard to prevent duplicate clicks in the same browser.

---

## Features

- **Auto‑redirect**: Users are redirected after 5 seconds to a random available offer.
- **Manual list of offers**: All affiliate links are displayed so users can choose manually if one is broken.
- **Static safeguard**: Offers disappear once clicked in the same browser (via `localStorage`), reducing duplicate completions.
- **Legal pages**: Terms of Service, Privacy Policy, and Disclaimer included for transparency.
- **Affiliate disclosure**: Clearly visible on the landing page footer.

---

## File Overview

- `index.html` – Main landing page with countdown, redirect, and offer list.
- `terms.html` – Terms of Service.
- `privacy.html` – Privacy Policy.
- `disclaimer.html` – Disclaimer.
- `header.png` – Header image displayed at the top of the landing page.
- `README.md` – Documentation and compliance notes.

---

## Setup

1. Fork or clone this repo.
2. Replace `header.png` with your own image (or update the filename in `index.html`).
3. Update affiliate links in `index.html` if needed.
4. Update contact email in all legal pages (`kluission@gmail.com` is currently set).
5. Push to GitHub and enable **GitHub Pages**:
   - Go to **Settings → Pages**.
   - Select branch `main` and folder `/root`.
   - Save and wait for deployment.

---

## Compliance Notes

- **Transparency**: All offers are visible; users are informed about redirects and affiliate disclosure.
- **No deception**: Redirects are explained with a countdown and manual option.
- **Google Safe Browsing**: This setup avoids cloaking, hidden redirects, or misleading UI.
- **Limitations**: The static safeguard only prevents duplicate clicks in the same browser.  
  For strict enforcement across all users/devices, a backend with click‑ID tracking is required.

---

## License

This project is provided as‑is for educational and affiliate use.  
You are responsible for ensuring compliance with your affiliate network’s terms and Google’s policies.
