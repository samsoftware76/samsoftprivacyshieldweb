# Sam Soft Privacy Shield — Website

Marketing + SEO site for **Sam Soft Privacy Shield**, the Chrome extension that lets you lock your browser like your phone, block 200+ trackers, stop fingerprinting, store passwords in an encrypted vault, and prevent WebRTC leaks.

🔗 **Live:** https://samsoftprivacyshield.online/
🧩 **Install:** https://chromewebstore.google.com/detail/sam-soft-privacy-shield/nhfcgjeakopinjdccphgbibikhkdelmj

## Stack
Plain static HTML/CSS — no build step. Deploys to Vercel as-is.

## Files
- `index.html` — landing page (SEO + AI-SEO: Open Graph, Twitter cards, JSON-LD `SoftwareApplication` + `FAQPage` + `Organization`, comparison table, FAQ).
- `privacy.html` — privacy policy.
- `goodbye.html` — uninstall feedback page (the extension's uninstall URL points here; it POSTs feedback to the `privacy-shield-feedback` function, which emails the developer).
- `llms.txt` — structured summary for AI / answer-engine crawlers.
- `sitemap.xml`, `robots.txt` — crawl + indexing (AI bots explicitly allowed).
- `vercel.json` — clean URLs + caching/security headers.
- `assets/` — logo, favicon, OG image.

## Deploy (Vercel)
1. Push this repo to GitHub.
2. Import the repo in Vercel (Framework preset: **Other** — it's static).
3. Add the domain **samsoftprivacyshield.online** in Vercel → Domains.

## Notes
- Replace `assets/og-image.png` with a 1200×630 social image for richer link previews (currently the 128px logo).
- Developer contact: samsoftware75@gmail.com
