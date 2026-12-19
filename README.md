# NewPersona

A 100% client-side, zero-dependency synthetic identity generator that runs locally in any modern browser or static host (GitHub Pages, Cloudflare Pages, Vercel, Nginx, or directly from `index.html`).

Working demo: https://peter-stewart.com/projects/NewPersona.html

## Features

- **58 countries** with geographically consistent real cities, local street formats, postal codes, phone area codes, coordinates (linked to OpenStreetMap), timezones, banks, and universities.
- **37 global name sets** covering regional naming conventions (`doubleSurname`, `initial`, `given`, and `none` middle-name styles) across male, female, and gender-neutral pools.
- **Complete 6-section synthetic dossier**:
  - **Contact** — Phone, calling code, RFC 2606 safe email address, coordinates, and timezone.
  - **Online & Security** — Compartmentalized or name-derived username, color-coded password (random or memorable with length control), 6-word Diceware recovery passphrase, personal website, and browser user agent.
  - **Personal Details** — Age-synchronized birthday (`ISO 8601` + formatted), exact age, tropical and Chinese zodiac, distinct mother's maiden name, birthplace, nationality & languages, marital status, and education.
  - **Finance & IDs** — Country-specific check-digit-valid synthetic National IDs (`SSN`, `SIN`, `NI`, `TFN`, `BSN`, `DNI`, `NIR/INSEE`, `CPF`, `PESEL`, `Personnummer`, `Steuer-ID`, `Codice Fiscale`, `HETU`, `Fødselsnummer`, `SA ID`, `My Number`, `NRIC`, and more), passport number, driver license, Luhn-valid synthetic or processor test payment cards, bank, and Mod-97-valid IBAN or domestic routing/account numbers.
  - **Work & Physical** — Age-stratified occupation, company, work email, height, weight, blood type, and eye/hair color.
  - **Cover & Other** — Favorite color swatch, vehicle with ISO 3779 check-digit-valid VIN, cover hobbies, unlinked security questions, GUID, and an offline scannable **MECARD QR code**.
- **Deterministic seeds** — Fresh personas draw from `crypto.getRandomValues`. Supply any seed string (or reuse the displayed `NP-XXXX-XXXX-XXXX` seed) to reproduce the exact same persona deterministically via 128-bit `sfc32`.
- **Save a copy (4 export formats)** — Copy or download the generated dossier as **Plain Text (`.txt`)**, **JSON (`.json`)**, **CSV Row (`.csv`)**, or **SQL Insert (`.sql`)**.
- **Zero backend & zero tracking** — No build step, no external API calls, no cookies, and no data leaves the browser.

## Quick Start

1. Download or clone this repository.
2. Open `index.html` directly in your browser, or serve the folder with any static HTTP server:
   ```bash
   python -m http.server 8000
   ```
3. Visit `http://localhost:8000`.

### Keyboard Shortcuts

- `R` — Generate a new persona
- `Esc` — Close open menus and the QR code modal

## Hosting on GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.

## Project Structure

```text
index.html   Self-contained single-file application (inline CSS, datasets,
             Web Crypto CSPRNG / sfc32 generator, QR encoder, and exporters)
README.md    Repository documentation and disclaimer
```

## Disclaimer & Responsible Use

Responsible use only — Generated identities, financial numbers, and IDs are fictional placeholders intended for privacy protection, journalism safety, research sandboxes, and software testing — never fraud or impersonation of real individuals.

