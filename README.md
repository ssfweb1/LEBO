# LEBO Services & Solutions — V3 prototype

Static HTML/CSS/JavaScript website, multilingual German/English/Arabic, Arabic RTL, service cards, request form draft and separate legal template pages.

## Deployment
Upload the contents of this folder to the root of the GitHub repository. `index.html` must be at the repository root. For Cloudflare Pages static deployment, use no framework and the root folder as output.

## Important configuration before production
- Set `BUSINESS_PHONE` in `script.js` to the confirmed business number in international digits-only format. Until configured, WhatsApp/phone sending is intentionally disabled.
- Verify all remote illustrative image URLs and replace with properly licensed, locally hosted images. Images are intended to illustrate service categories and are not claimed to be company work. They are selected to avoid depicting people, but remotely hosted images should be inspected before launch.
- Complete `impressum.html` and `datenschutz.html` with actual company details and legal review.
- Verify `info@lebo-Group.com` is configured.
- Contact form does not upload/store form data or photos. Email opens a mailto draft; selected photos must be manually attached. WhatsApp/phone require configured company number.
- Check language translations and image content on devices before public launch.
