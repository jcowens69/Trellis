# Trellis Data Partners website

Marketing site for Trellis Data Partners, an audit and CRM-migration data consultancy run by Abbey Cowens (Founder & Principal). Verticals: Nonprofits, Law Firms, Real Estate, Businesses. Live domain: trellisdatapartners.com.

## How it ships
- Plain static HTML/CSS/JS. No build step. Netlify publishes the repo root (`netlify.toml`).
- **Every push to `main` goes live automatically.** Check your work locally before pushing.
- Run `git pull` before you start editing and again before you push. Never force-push.
- Preview locally with `python -m http.server 8000` from the repo root and open http://localhost:8000. Opening files directly works for most pages, but the home page fetches `data/testimonials.json`, which needs a server.
- Clone to a short path (e.g. `C:\Trellis`). Long Windows paths break git.

## Layout
- Each page is its own `*/index.html` (home is `index.html`): `nonprofit/`, `nonprofit/audit/`, `legal/`, `real-estate/`, `business/`, `migration-management/`, `already-migrated/`, `security/`, `faq/`, `contact/`, `terms/`, `privacy/`.
- There is no templating. Header, footer and the contact/Cal.com block are copied into every page, so a nav or footer change must be made on every page. Search for the old text across the repo to find them all.
- `sitemap.xml` lists every public page. Add new pages to it, and give them a canonical URL, title, meta description and Open Graph tags like the existing pages.
- CSS: Bootstrap-based "Ensurx" template. **Put site styling in `assets/css/trellis.css`.** Leave `bootstrap.min.css`, `ensurx.css` and `ensurx-media.css` alone. Brand colors are CSS variables at the top of `trellis.css` (navy `#04285C`, sage `#4E7145`, cream `#FAF6EF`).
- Reuse existing patterns rather than inventing new ones: `.page-banner.band-photo.on-dark`, `.section.section-cream` / `.section-paper` / `.band-dark.on-dark`, `.common_heading` + `.title_style`, `.common_btn`, `.pt-card` / `.pt-idx`, `.process-step`, `.t-faq details`, `.fine-note`, `.section-intro`, `.arrow-link`, `.cta-section`. The newest page, `already-migrated/index.html`, is a good template for a new sub-page.
- `styles.css` and `wordmark.js` in the repo root are unused leftovers from an older design. Confirm nothing references them before deleting.

## Logos and fonts
- Logos are inline SVG in each page. The wordmark is live text in Lato Semibold / Semibold Italic, loaded from `assets/fonts/`. Sub-pages use the per-vertical versions (`brand/logo-full-color_NP`, `_Law`, `_RE`, `_Biz`); the home page uses `logo-full-color`.
- For anything outside the website (LinkedIn, Canva, email), use `brand/*-outlined.svg`. The plain `brand/*.svg` files render in a fallback font anywhere Lato isn't installed.
- Body fonts: Archivo (display), Instrument Sans (body), IBM Plex Mono (kickers).

## The testimonials editor (the only CMS)
- Decap CMS at `/admin`, config in `admin/config.yml`. It edits only `data/testimonials.json`; each save is a commit to `main`.
- Login is GitHub OAuth through `netlify/functions/auth.js` and `callback.js`. It needs the Netlify env vars `OAUTH_GITHUB_CLIENT_ID` and `OAUTH_GITHUB_CLIENT_SECRET`. A person needs write access to the GitHub repo to log in.
- `visible: false` hides the testimonials section and its nav link. Placeholder quotes are flagged and styled as placeholders until real ones replace them.
- CMS saves create commits, so `git pull` first or a push may be rejected ("fetch first").
- Everything else on the site is edited in the HTML directly, on purpose.

## Integrations
- Cal.com booking embed on each page: `calLink: "abbey-trellis"`.
- Contact form on `contact/index.html` uses Netlify Forms (`data-netlify="true"`, honeypot `bot-field`).

## Copy rules
Abbey reviews the copy. Keep it accurate and precise; don't overclaim.
- **Pricing:** the Data Health Audit is $895 for up to 5,000 records ("Audits starting at $895 for up to 5,000 records"). The old audit tiers were removed; don't bring them back. Check any page you touch for stale prices.
- **Security wording:** "hosted on SOC 2 Type II audited infrastructure". Do not say Trellis itself is SOC 2 certified, or use "the same standard banks and auditors expect".
- **Insurance line:** "General Liability and Professional Liability (Errors and Omissions) insurance".
- **Contact block:** Abbey Cowens, Founder & Principal, with her one line of proof. Don't shorten it to "Abbey".
- Keep per-vertical subtitles in the logo ("for Nonprofits" etc.).
- Don't add statistics, testimonials, client names or guarantees that Abbey hasn't supplied.
- Prefer plain, specific wording over marketing language.

## When you change something
- Check the page at desktop and phone width.
- Update `sitemap.xml` and the FAQ structured data (JSON-LD in `faq/index.html`) if you add or change questions or pages.
- Commit with a short message that says what changed, then `git pull` and `git push`.
