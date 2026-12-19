# US Resale Tools

Free, ad-supported resale calculators and fee guides for people who sell on US marketplaces.
The first tool is a profit calculator for **eBay, StockX, Poshmark and Mercari**, built on the
2026 US fee schedules: enter a purchase cost, a sale price and your shipping, and it returns net
profit, net margin, ROI, break-even price, the price needed for a target margin, and a
side-by-side comparison of what each platform would pay for the same sale.

Static site, no build step, no dependencies, no back end. Everything runs in the browser.

## Live site

Deployed with Cloudflare Pages (build command empty, output directory `/`). Once the project is
connected, the site is served from `https://<project>.pages.dev` and later from its own domain.

| Path | Page |
|---|---|
| `/` | `index.html` — the resale profit calculator and fee guides |
| `/ebay-fee-profit-guide` | eBay Fee &amp; Profit Guide (2026) |
| `/stockx-payout-guide` | StockX Seller Payout Guide (2026) |
| `/poshmark-fee-guide` | Poshmark 20% Fee Break-Even Guide (2026) |
| `/privacy` | Privacy Policy |
| `/terms` | Terms of Use |
| `/about` | About &amp; Contact |
| `/assets/site.css` | Shared styles for the guides and policy pages |
| `/sitemap.xml` | Sitemap for the seven pages (lastmod 2026-12-02) |
| `/robots.txt` | Crawl rules and the sitemap pointer |

Cloudflare Pages serves **clean URLs**: a request for `*.html` is 308-redirected to the
extensionless path (`/about.html` → `/about`). The files in this folder keep their `.html` names,
but the canonical tags, `og:url`, `sitemap.xml` and every internal link point at the clean URLs
that return 200.

## Local preview

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` directly from disk also works; the calculator is a single self-contained
file. The policy pages load `assets/site.css`, so keep the folder structure together.

## Editing the fee rates

Every rate the calculator uses is a visible, editable field on the page, and the defaults live in
two places in `index.html`:

- the input values in the markup (`#ebayFvf`, `#ebayPerOrder`, `#poshFlat`, `#stockxProcessing`, …)
- `var STOCKX_LEVELS` in the `==CORE-START==` block, which maps seller level to transaction fee

The article text below the tool repeats several of the same numbers (the comparison tables and the
worked examples). If a marketplace changes a rate, update the input defaults, `STOCKX_LEVELS`, the
fee tables in the article, and the "as of" date in the header chips and the footer.

## Before publishing on your own domain

1. **Contact address.** The policy pages use `contact@example.com` as a placeholder. Replace it
   throughout `privacy.html`, `terms.html` and `about.html` with a mailbox on the site's own
   domain, and make sure that mailbox receives mail.
2. **Canonical URL.** All seven pages already carry `rel="canonical"` and `og:url` pointing at
   `https://us-resale-tools.pages.dev` (clean URLs). When the custom domain is connected, swap
   the host in one pass (see `us-resale-tools-애드센스-체크리스트.md` for the command).
3. **Operator details.** The About page describes the operator only as an independent publisher.
   Add the business or trading details that your jurisdiction and the ad network require.
4. **Consent message.** Advertising cookies for visitors in the EEA, the UK and Switzerland should
   be gated behind Google's consent message, which is what the privacy policy says happens.
5. **Ads.** The three advertisement slots are labelled placeholders. Replace each one with the ad
   unit once the site is approved, and keep the "Advertisement" label.
6. **`ads.txt`** at the root once AdSense issues the publisher ID. `sitemap.xml` and `robots.txt`
   are already in the folder root and point at each other, so a Search Console property can be
   verified and the sitemap submitted as soon as the domain is live.

## Disclaimer

Fee data reflects the marketplaces' published US schedules as of November 2026. Rates change
without notice and vary by category, account and country. Everything this site calculates is an
estimate made before income tax and is not tax, legal or financial advice. Not affiliated with,
endorsed by, or sponsored by eBay, StockX, Poshmark or Mercari; all trademarks belong to their
owners.

## Corrections

Corrections to a fee rate, a wrong figure or a broken page are welcome. Open an issue with the
page, the figure you believe is wrong, the marketplace's own source, and the date you checked it.
