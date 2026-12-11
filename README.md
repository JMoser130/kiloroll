# KiloRoll website (support + privacy)

Plain static pages, no build step. Apple needs a **Privacy Policy URL** and a **Support URL**; these provide both.

- Live at https://jmoser130.github.io/kiloroll/ (GitHub repo JMoser130/kiloroll, GitHub Pages from `main` / root).
- Privacy Policy URL: https://jmoser130.github.io/kiloroll/privacy.html
- Support URL: https://jmoser130.github.io/kiloroll/support.html
- Storage explainer (linked from the support page): https://jmoser130.github.io/kiloroll/storage.html
- Support email: support.vvdh@gmail.com

To update: edit the files here, then upload the changed files to the GitHub repo (Add file → Upload files). When the privacy policy changes, update its "Effective" date too, and keep it matching the App Privacy answers ("Data Not Collected").

Since 1.0 went live (2026-12-09 draft, not yet uploaded): `index.html` links to the App Store and has the
`apple-itunes-app` banner tag and `SoftwareApplication` data; every page has a description, a canonical link and Open
Graph tags; `sitemap.xml` lists the four pages. Upload `sitemap.xml` with the pages and submit it in Google Search
Console (needs the owner's sign-in). A github.io project site can't have its own robots.txt. No hreflang: the site
is English only.
