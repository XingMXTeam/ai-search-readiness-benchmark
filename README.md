# Open AI Search Readiness Benchmark: 28 Shopify & SaaS Brands (Dec 2026)

> Reproducible empirical benchmark auditing **12 well-known Shopify / DTC brands** and **16 top SaaS / DevTools sites** on AI crawler accessibility (`OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Claude-SearchBot`), raw no-JS HTML visibility, and AI shopping / software structured data.

- **Test your own store or SaaS live (free, no signup):** [maoxunxing.com/ai/geo-health-check](https://maoxunxing.com/ai/geo-health-check/)
- **Run from Claude Code / Cursor (Official MCP Registry):** `io.github.XingMXTeam/geo-citation-xray-mcp` · Remote MCP: `https://maoxunxing.com/ai/api/mcp/` · [Glama Grade A (100% Uptime)](https://glama.ai/mcp/connectors/io.github.XingMXTeam/geo-citation-xray-mcp)
- **Open Dataset Files:** [`data/benchmark.json`](data/benchmark.json) · [`data/benchmark.csv`](data/benchmark.csv) · [Methodology write-up on dev.to](https://dev.to/xingmxteam/i-audited-28-shopify-saas-sites-for-chatgptperplexity-readiness-100-of-reachable-stores-missed-526d)

---

## Headline Findings (Audited Dec 27, 2026 — Rate-Limit Artifacts Filtered Out)

| Metric | Shopify / DTC (n=12) | SaaS / DevTools (n=16) |
| :--- | ---: | ---: |
| **Average Readiness Score (Reachable Sites)** | **52/100** (n=9) | **86/100** (n=16) |
| **Strict Edge WAF HTTP 403 to Automated Fetches** | **3/12** (`ridge.com`, `grovemade.com`, `hydroflask.com`) | **0/16** |
| **Reachable Stores Missing `MerchantReturnPolicy` / `OfferShippingDetails`** | **9/9 (100%)** | N/A |
| **Reachable Stores Missing `AggregateRating` Schema on Sampled Pages** | **8/9** | N/A |
| **Reachable Stores Missing `Product` + `Offer` Price Schema on Sampled Pages** | **7/9** | N/A |
| **SaaS Sites Missing `/vs` Competitor Comparison Links** | N/A | **6/16** |
| **SaaS Sites Missing `SoftwareApplication` JSON-LD** | N/A | **5/16** |

> **Methodology & Transparency Note:**
> - Any store returning transient `HTTP 429` due to shared CDN burst limits was **excluded** rather than mislabeled as blocking Perplexity/Claude.
> - For the 3 stores returning consistent `HTTP 403` (`ridge.com`, `grovemade.com`, `hydroflask.com` — verified via sequential non-burst requests), strict edge WAFs block automated datacenter crawlers and unverified AI agents; official verified OpenAI/Perplexity IPs may still pass if explicitly allowlisted in **Cloudflare AI Crawl Control**.

---

## Part 1: 12 Shopify & DTC Brands

*(4-Bot Probe column = `OAI-SearchBot / ChatGPT-User / PerplexityBot / Claude-SearchBot`)*

| Brand | Category | Score | Raw HTML (No-JS) | 4-Bot Probe | Missing Signals | Re-run Live |
| :--- | :--- | :---: | :---: | :---: | :--- | :---: |
| `grovemade.com` | Desk Accessories | **0/100** | severe (0w) | `403/403/403/403` | `bot_access`, `ssr_visibility`, `product_offer_schema`, `shipping_returns_schema`, `reviews_schema`, `catalog_feed`, `buying_guide_specs` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fgrovemade.com&track=shopify) |
| `hydroflask.com` | Drinkware | **0/100** | severe (0w) | `403/403/403/403` | `bot_access`, `ssr_visibility`, `product_offer_schema`, `shipping_returns_schema`, `reviews_schema`, `catalog_feed`, `buying_guide_specs` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fwww.hydroflask.com&track=shopify) |
| `ridge.com` | EDC / Wallets | **0/100** | severe (0w) | `403/403/403/403` | `bot_access`, `ssr_visibility`, `product_offer_schema`, `shipping_returns_schema`, `reviews_schema`, `catalog_feed`, `buying_guide_specs` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fwww.ridge.com&track=shopify) |
| `allbirds.com` | Footwear | **45/100** | none (15076w) | `200/200/200/200` | `product_offer_schema`, `shipping_returns_schema`, `reviews_schema`, `buying_guide_specs` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fwww.allbirds.com&track=shopify) |
| `bellroy.com` | Wallets / Carry | **45/100** | none (923w) | `200/200/200/200` | `product_offer_schema`, `shipping_returns_schema`, `reviews_schema`, `buying_guide_specs` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fbellroy.com&track=shopify) |
| `chubbiesshorts.com` | Apparel | **45/100** | none (1203w) | `200/200/200/200` | `product_offer_schema`, `shipping_returns_schema`, `reviews_schema`, `buying_guide_specs` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fwww.chubbiesshorts.com&track=shopify) |
| `deathwishcoffee.com` | Coffee DTC | **45/100** | none (1770w) | `200/200/200/200` | `product_offer_schema`, `shipping_returns_schema`, `reviews_schema`, `buying_guide_specs` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fwww.deathwishcoffee.com&track=shopify) |
| `orbitkey.com` | EDC / Organizers | **45/100** | none (1869w) | `200/200/200/200` | `product_offer_schema`, `shipping_returns_schema`, `reviews_schema`, `buying_guide_specs` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fwww.orbitkey.com&track=shopify) |
| `ugmonk.com` | Desk Accessories | **45/100** | none (3252w) | `200/200/200/200` | `product_offer_schema`, `shipping_returns_schema`, `reviews_schema`, `buying_guide_specs` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fugmonk.com&track=shopify) |
| `fellowproducts.com` | Coffee Gear | **50/100** | none (392w) | `200/200/200/200` | `product_offer_schema`, `shipping_returns_schema`, `reviews_schema` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Ffellowproducts.com&track=shopify) |
| `peakdesign.com` | Camera / Bags | **65/100** | none (213w) | `200/200/200/200` | `shipping_returns_schema`, `reviews_schema`, `buying_guide_specs` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fwww.peakdesign.com&track=shopify) |
| `gymshark.com` | Activewear | **80/100** | none (12585w) | `200/200/200/200` | `shipping_returns_schema`, `buying_guide_specs` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fwww.gymshark.com&track=shopify) |

---

## Part 2: 16 SaaS & DevTools Brands

| Brand | Category | Score | Raw HTML (No-JS) | 4-Bot Probe | Missing Signals | Re-run Live |
| :--- | :--- | :---: | :---: | :---: | :--- | :---: |
| `posthog.com` | Product Analytics | **40/100** | severe (40w) | `200/200/200/200` | `ssr_visibility`, `pricing_crawlable`, `comparison_pages`, `faq_docs` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fposthog.com&track=saas) |
| `framer.com` | Web Builder | **65/100** | none (1060w) | `200/200/200/200` | `comparison_pages`, `software_schema`, `faq_docs` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fframer.com&track=saas) |
| `linear.app` | Issue Tracking | **65/100** | none (749w) | `200/200/200/200` | `comparison_pages`, `software_schema`, `entity_authority` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Flinear.app&track=saas) |
| `clerk.com` | Auth | **70/100** | none (3449w) | `200/200/200/200` | `comparison_pages`, `software_schema` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fclerk.com&track=saas) |
| `plausible.io` | Web Analytics | **85/100** | none (1354w) | `200/200/200/200` | `software_schema` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fplausible.io&track=saas) |
| `raycast.com` | Productivity | **85/100** | none (1516w) | `200/200/200/200` | `software_schema` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fraycast.com&track=saas) |
| `resend.com` | Email API | **85/100** | none (2622w) | `200/200/200/200` | `comparison_pages` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fresend.com&track=saas) |
| `supabase.com` | Backend / Postgres | **85/100** | none (1432w) | `200/200/200/200` | `comparison_pages` | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fsupabase.com&track=saas) |
| `buttondown.com` | Newsletters | **100/100** | none (820w) | `200/200/200/200` | All passed | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fbuttondown.com&track=saas) |
| `cal.com` | Scheduling | **100/100** | none (3650w) | `200/200/200/200` | All passed | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fcal.com&track=saas) |
| `dub.co` | Link Attribution | **100/100** | none (2111w) | `200/200/200/200` | All passed | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fdub.co&track=saas) |
| `loops.so` | SaaS Email | **100/100** | none (1483w) | `200/200/200/200` | All passed | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Floops.so&track=saas) |
| `mintlify.com` | Docs | **100/100** | none (670w) | `200/200/200/200` | All passed | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Fmintlify.com&track=saas) |
| `railway.com` | Cloud Hosting | **100/100** | none (1352w) | `200/200/200/200` | All passed | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Frailway.com&track=saas) |
| `render.com` | Cloud Hosting | **100/100** | none (1458w) | `200/200/200/200` | All passed | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Frender.com&track=saas) |
| `tally.so` | Forms | **100/100** | none (1870w) | `200/200/200/200` | All passed | [Live X-Ray](https://maoxunxing.com/ai/geo-health-check/?url=https%3A%2F%2Ftally.so&track=saas) |

---

## Audit Your Own Site in 10 Seconds

### Option 1: Free Web App (Includes Live Perplexity Buyer-Prompt X-Ray & Drop-in Liquid / JSON-LD Fixes)
👉 **https://maoxunxing.com/ai/geo-health-check/**

### Option 2: Claude Code / Cursor Remote MCP (Official MCP Registry)
```bash
claude mcp add --transport http geo-citation-xray https://maoxunxing.com/ai/api/mcp/
```

## License

MIT
