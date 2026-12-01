# Southern Merit Home Services website

Static site for southernmerithomeservices.com, hosted on Netlify. Every push to `main` goes live automatically.

- `index.html` holds the whole page. Editable lists (services, packages, gallery photos, FAQ, service area, reviews, social links, quote form endpoint) are plain arrays near the top of the `<script>`.
- `img/` holds the logo, photos and the site icon.
- Quote requests post to a Google Apps Script web app that writes to the owner's Google Sheet.
