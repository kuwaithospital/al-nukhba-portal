# Al-Nukhba Card Registration Portal

Registration portal for the free Al-Nukhba Card (Kuwait Hospital × GlobeMed).

**Live address:** https://kuwaithospital.github.io/al-nukhba-portal/
**IT dashboard:** https://kuwaithospital.github.io/al-nukhba-portal/#start (Microsoft sign-in, Portal.IT role)

## How it works
- Patients and GlobeMed staff open the form from the QR code — no login.
- "Scan card" reads the GlobeMed card on the patient's phone and fills name, company, card number, Civil ID and expiry.
- Each registration and card photo is sent to the Power Automate flow and saved in Kuwait Hospital's SharePoint
  (site /sites/AlNukhba, list "AlNukhba Registrations", library "CardPhotos").
- **No patient data is stored on GitHub.** This repository holds the web page only.

## Files
| File | Purpose |
|---|---|
| index.html | The whole portal: form, thank-you card, IT dashboard |
| config.js | Settings: Entra IDs, SharePoint names, flow URL (`submitUrl`), `redirectUri` |
| msal-browser.min.js | Microsoft sign-in library (IT dashboard) |
| xlsx.full.min.js | Excel export library (IT dashboard) |
| tesseract.min.js, worker.min.js, tesseract-core-lstm.wasm.js, tesseract-core-simd-lstm.wasm.js, eng.traineddata.gz | Card reader (runs in the browser) |
| kuwait-hospital.png, globemed.png, kuwait-hospital-white.png, globemed-white.png | Logos |
| FLOW-SETUP.md | How the Power Automate registration flow is built |

## Updating
Upload the new file (Add file → Upload files) → Commit → wait for the green tick under Actions → Ctrl + F5.
Do not change `config.js` unless a setting changes.

Prepared and developed by Mohamed Sirajudeen — Information Technology, Kuwait Hospital.
