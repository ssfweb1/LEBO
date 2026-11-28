# LEBO Services & Solutions — Website Prototype V2

Static multilingual website (German, English, Arabic/RTL) for the LEBO services business.

## Files
- `index.html`: page structure and navigation
- `styles.css`: responsive styling
- `script.js`: translations, services, form behavior and company contact configuration
- `assets/logo.jpg`: supplied LEBO logo
- `impressum.html`, `datenschutz.html`: draft legal-information pages; must be completed and reviewed before launch

## Before launch
1. Add the confirmed business phone number to `LEBO_PHONE` at the top of `script.js`.
2. Confirm the business email is configured and can receive messages at `info@lebo-Group.com`.
3. Review and complete `impressum.html` and `datenschutz.html` with actual company details and real site technology details.
4. Review the illustrative service photos; the website uses illustrative external image URLs, not company job photos.
5. Test language switching, mobile navigation, request fields and selected contact method on real devices.
6. The request form does not upload or store selected photos. The user must manually attach them when contacting the business.

## Deploy update
Upload and overwrite the contents of this folder in the GitHub repository root (do not upload the folder as a nested folder). Cloudflare Pages/Workers deployment connected to Git should rebuild after the commit.
