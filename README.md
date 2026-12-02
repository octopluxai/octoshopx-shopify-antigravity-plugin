# OCTOshopX Shopify SEO, AEO & Store Manager for Antigravity

Connect Google Antigravity to your Shopify store for instant AI-search (AEO/GEO) audits, hidden-SKU discovery, storefront speed diagnostics, and authorized single-item SEO edits via Streamable HTTP MCP (`https://mcp.octoplux.com/mcp`).

## What's inside

- **OCTOshopX Remote MCP Server** (`https://mcp.octoplux.com/mcp`) — Cross-platform HTTPS MCP server using standard OAuth 2.1 + PKCE sign-in. Public storefront audits work immediately with zero Shopify API setup, and single-item Admin edits work with an optional encrypted 24-hour store session or per-request header.
- **5 Reusable Slash-Command Skills** (`skills/<skill-name>/SKILL.md`) — Available directly in chat as `/<skill-name>`:

| Skill | What it does |
| :--- | :--- |
| `/shopify-aeo-audit` | Score any public Shopify product, collection, or page for AI-search (AEO/GEO) & structured-data readiness |
| `/shopify-hidden-sku-scan` | Scan your Shopify catalog for orphan SKU candidates, missing image alt text, thin descriptions, and duplicate meta titles |
| `/shopify-funnel-speed-check` | Inspect storefront HTML for third-party page-builder scripts, render-blocking assets, and lazy-loaded hero images |
| `/shopify-store-editor` | Prepare, explicitly confirm, apply, and verify single-item Shopify Admin SEO edits (Products, Collections, Pages, Blogs & draft Articles) |
| `/shopify-scale-workflow` | Plan larger catalog, blog, or storefront workflows and see what single-item MCP handles vs. local studio automation |

## Installing

Once approved on the Google Antigravity Marketplace, click **Add** on **OCTOshopX Shopify SEO, AEO & Store Manager** under **Customizations → Marketplace**.

To install directly from GitHub today via the Antigravity CLI:

```shell
agy plugin install https://github.com/octopluxai/octoshopx-shopify-antigravity-plugin
agy plugin list
```

After installing, open **Customizations → Installed → OCTOshopX Shopify SEO, AEO & Store Manager → Accounts** and click **Sign in** to complete the browser OAuth 2.1 email verification flow:

- **Public Audits (Default — Zero Shopify Credentials):** Leave the optional **Connect Shopify Store** section blank to run all 3 public diagnostic tools immediately.
- **Optional Single-Session Store Connect (24-Hour Encrypted Session):** Expand **Connect Shopify Store** on the consent step and provide your `*.myshopify.com` domain plus a single-session Shopify Admin API access token (`shpat_...` or `shpua_...`) to enable single-item Admin reads and edits directly in chat.

## Merchant tools (13)

| Tool | Purpose | Shopify Admin token |
| :--- | :--- | :--- |
| `shopify_audit_page_aeo` | Static HTML AI-search (AEO/GEO) readiness scorecard and prioritized fixes | Not required |
| `shopify_find_hidden_skus` | Bounded catalog discoverability, alt-text, and duplicate-SEO audit | Optional |
| `shopify_diagnose_funnel` | Storefront script, page-builder signature, and hero loading diagnostics | Not required |
| `shopify_connect_check` | Verify store domain, Admin API version, and granted scopes | Required |
| `shopify_list_products` | Cursor-paginated product list with handles, status, and SEO fields | Required |
| `shopify_get_product` | Single product details, variants, SEO metadata, and image alt text | Required |
| `shopify_update_product_seo` | Update one product's SEO title, meta description, handle, or tags | Required |
| `shopify_list_collections` | Cursor-paginated collections and SEO metadata | Required |
| `shopify_update_collection_seo` | Update one collection's SEO title, meta description, or handle | Required |
| `shopify_list_pages` | Cursor-paginated store pages and SEO metafields | Required |
| `shopify_update_page_seo` | Update one page's global SEO metafields or handle | Required |
| `shopify_list_blogs_articles` | List store blogs or articles within a selected blog | Required |
| `shopify_create_or_update_article` | Create an unpublished draft article or update an existing article | Required |

### Editing safeguards & encrypted 24-hour session handling

- **Public diagnostics require zero credentials:** `/shopify-aeo-audit`, `/shopify-hidden-sku-scan`, and `/shopify-funnel-speed-check` inspect public HTTPS storefront HTML safely (private IPs, localhost, and unsafe redirects are blocked).
- **Optional AES-256-GCM 24-hour store session:** If you opt in on the OAuth consent page, your single-session Shopify Admin API access token (`shpat_...` or `shpua_...`) is encrypted at rest using **AES-256-GCM** with a fresh 96-bit IV and Additional Authenticated Data (AAD) strictly bound to your grant ID and `*.myshopify.com` store domain. Per Shopify's 2026 API security policy, single-session Admin access tokens expire every 24 hours—stored ciphertext is automatically purged after 24 hours, rejected if a request targets any other store domain, and wiped immediately when you **Sign Out** (`/oauth/revoke`).
- **Per-request header override:** Developers may also supply a transient per-request `X-Shopify-Access-Token` HTTP header, which takes precedence and is never persisted. Never supply Shopify app Client IDs or Client Secrets, and never paste tokens into chat or tool arguments.
- **Safe single-item writes:** Every write tool requires explicit `confirm: true`. New articles are always created as unpublished drafts (`isPublished: false`). Theme file edits, deletions, bulk publishing, and automated OAuth token lifecycle management are not performed by this remote connector.

## Working alongside Shopify's official tooling

OCTOshopX is designed specifically for merchant storefront diagnostics and safe single-item SEO workflows in Antigravity, complementing [Shopify's official developer & AI Toolkit](https://shopify.dev/docs/api/ai-toolkit). See our full feature breakdown at [octoplux.com/shopify-mcp-vs-official](https://octoplux.com/shopify-mcp-vs-official/).

For full-scale local storefront automation—including built-in automated OAuth token lifecycle management, multi-article blog clusters, `<=100 KB` WebP/CDN media pipelines, pre-built landing page layouts, and local 1-click HTML undo snapshots—see **OCTOshopX Studio** at [octoplux.com](https://octoplux.com/).

## Privacy, support & licensing

- **Privacy:** OAuth sign-in stores token hashes, authorization state, and verified email consent records. Optional marketing emails (Shopify AEO checklists, 2026 API updates, and OCTOplux releases) are strictly unchecked by default and support instant 1-click unsubscribe anytime via `GET`/`POST /unsubscribe` (RFC 8058 One-Click Unsubscribe; essential transactional verification codes are unaffected). Optional single-session Shopify Admin tokens are AES-256-GCM encrypted, automatically purged after 24 hours, and wiped immediately upon sign-out. See our [Privacy Policy](https://octoplux.com/privacy/) and [Terms of Service](https://octoplux.com/terms/).
- **Account & Support:** Manage connected tools at [octoplux.com/account](https://octoplux.com/account/) or contact [support@octoplux.com](mailto:support@octoplux.com) ([Help Center](https://octoplux.com/support/)).
- **License:** Licensed under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) and [CONTRIBUTING.md](CONTRIBUTING.md).

AI-generated recommendations and static diagnostic scores should be reviewed before making live storefront changes. OCTOplux (ONE Group Corporation Ltd.) is independent of Shopify and Google.
