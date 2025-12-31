# Sharable

Sharable is a tiny client-side web app for writing Markdown and sharing full notes instantly via the URL. Notes are compressed into the URL fragment (hash) so nothing is stored on any server — sharing a link is enough to reproduce the full note.

- A single-page static app (primary artifact: `index.html`).
- Client-side Markdown editor and preview with safe HTML sanitisation.
- Features:
  - Live Markdown editing and preview (marked)
  - Sanitization with DOMPurify to avoid XSS
  - Compact URL encoding (LZ-String) so entire notes live in the URL fragment
  - Pretty preview-only links (`#p:<token>`) that hide the editor and show a read-only view
  - Templates and an inline help popup to onboard new users
  - Dark mode toggle and a Stripe buy button for donations

Tech used
- HTML, CSS, vanilla JavaScript
- marked (Markdown -> HTML)
- DOMPurify (sanitize rendered HTML)
- lz-string (compress/decompress note content for compact URL tokens)
- Stripe Buy Button (optional, runtime custom element)
- No server-side code – the app is purely client-side and static-page friendly.

How it's hosted
- S3 (object storage) + CloudFront (CDN + HTTPS) + ACM for TLS + Route53 for DNS.
- The app is designed to be hosted as static content: CloudFront serves `index.html` and the client JavaScript reads and writes the URL fragment. Nothing about notes is sent to a server.
- See `HOSTING.md` for step-by-step console instructions to provision S3 + ACM + CloudFront + Route53 and secure the site.

Notes about security and privacy
- The app intentionally does not store notes anywhere — note content is encoded into the URL fragment. Keep in mind: anyone who sees a URL can read the note.
- Marked + DOMPurify are used so rendered HTML is sanitised client-side before insertion into the DOM.

Repository status
- This repo has been reduced to the minimal static site files.
