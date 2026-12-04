# LEBO Services & Solutions

Static multilingual website for Cloudflare Pages.

## Features
- German, English and Arabic with RTL support
- Eight service cards with locally hosted images and the supplied LEBO logo
- Responsive navigation, upgraded enquiry form and structured contact/navigation footer
- Optional photo selection (JPG, PNG, WEBP; max 8 MB each)
- WhatsApp, email and phone contact choices
- No backend, database, file upload or server-side file storage

## Contact configuration
WhatsApp: +49 176 41080880 (`4917641080880`)
Phone: +49 176 41080880
Email: `ecpw2018@outlook.com`

Update `PHONE` and `EMAIL` in `script.js` if details change, and update visible contact links in `index.html`.

## Form behavior and photo privacy
- WhatsApp opens a prefilled text message. The visitor reviews and sends it; selected photos must be attached manually in WhatsApp.
- Email opens a prefilled email. Selected photos must be attached manually in the email application.
- Phone opens the dialer. Form contents are not transferred during a phone call.
- Photo selection is optional. The browser only displays the selected file names and includes those names in the prepared message. It does not upload or store the actual files.
- There is no backend or database.

## Cloudflare Pages deployment
Upload the contents of this folder to the root of a GitHub repository. In Cloudflare Pages select framework preset `None`, leave build command empty, and set build output directory to `/` (repository root).

Before public launch, confirm all contact details and add the required German-market legal and privacy disclosures based on the actual business and data handling.
