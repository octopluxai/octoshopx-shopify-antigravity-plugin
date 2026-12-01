# OCTOshopX Shopify for Antigravity

A remote merchant connector for Shopify Admin edits and public-store diagnostics, with five reusable slash-command skills. Connects to `https://mcp.octoplux.com/mcp`.

## Install

In Antigravity, open **Customizations → Plugins → + Install from URL** and enter this repository URL:

```shell
agy plugin install https://github.com/octopluxai/octoshopx-shopify-antigravity-plugin
agy plugin list
```

Antigravity discovers the OAuth 2.1 server from the HTTP 401 challenge at `https://mcp.octoplux.com/mcp` and opens browser authorization. Verify your email, review consent and return to Antigravity. Email authorization grants connector access; it does not install a Shopify app or connect a Shopify store.

## Requirements

- An MCP client supporting Streamable HTTP, OAuth 2.1 authorization-code flow, PKCE S256, resource indicators and dynamic client registration (such as Google Antigravity).
- For public diagnostics: an accessible HTTPS storefront. Private IPs, localhost, unsafe redirects and oversized responses are rejected. Password-protected shops and blocked product feeds can be unavailable.
- For Admin tools: an authorized `*.myshopify.com` shop domain and an Admin API token with the needed scopes. Supply the token securely as `X-Shopify-Access-Token` **on each MCP request**. The optional `X-Shopify-API-Version` header must select a supported version; the default is `2026-10`. Do not paste tokens into chat, tool arguments, a public repository or `mcp_config.json`.
- The client must support private custom headers to use Admin tools. If that facility is unavailable in the installed Antigravity release, public audits still work, but Admin tools remain unavailable. No credential persistence workaround is included.
- Product/collection reads require `read_products` or `write_products`; their edits require `write_products`. Page/blog/article operations require the applicable content or online-store-page read/write scopes. `shopify_connect_check` reports granted scopes. Shopify ultimately enforces access.
- Expiring Shopify tokens must be renewed outside this connector. No Shopify token is stored in D1, cookies or server sessions. The remote process receives it transiently to call Shopify; client-side storage policies are separate. Connector OAuth access/refresh token **hashes**, authorization state and verified leads are stored in D1.

## Merchant tools

The mission groups tools into 11 numbered capabilities, but it names **13 distinct callable tools**. All 13 are exposed.

| Tool | Purpose | Shopify Admin token |
| --- | --- | --- |
| `shopify_connect_check` | Check domain, API version and granted scopes | Required |
| `shopify_list_products` | Cursor-paginated handles, status and SEO | Required |
| `shopify_get_product` | Product, variants, SEO and image alt text | Required |
| `shopify_update_product_seo` | One product’s SEO, handle or tags | Required |
| `shopify_list_collections` | Cursor-paginated collections and SEO | Required |
| `shopify_update_collection_seo` | One collection’s SEO or handle | Required |
| `shopify_list_pages` | Cursor-paginated pages and SEO metafields | Required |
| `shopify_update_page_seo` | One page’s global SEO metafields or handle | Required |
| `shopify_list_blogs_articles` | Blogs, or articles in a selected blog | Required |
| `shopify_create_or_update_article` | One unpublished draft or existing article edit | Required |
| `shopify_audit_page_aeo` | Static HTML readiness scorecard and fixes | No |
| `shopify_find_hidden_skus` | Bounded discoverability and content scan | Optional |
| `shopify_diagnose_funnel` | Builder signatures and performance candidates | No |

Edits require `confirm: true` for an authorized single-item change. A supplied tags array replaces existing tags. Article creation always produces an unpublished draft; updates preserve the existing publication state, so editing an already published article can change live content. The connector does not expose theme writes, deletion, bulk publishing or local undo.

Public diagnostics are sampled. The AEO score is a transparent 0–100 editorial heuristic, not a prediction of AI citations or search ranking. Public catalog data cannot prove zero collection membership or expose unpublished products. Sitemap/homepage absence is an orphan candidate only. Image purpose must be reviewed before adding alt text. Builder signatures do not establish paid usage; annual SaaS savings are calculated only from merchant-supplied monthly costs, assuming cancellation and excluding replacement costs.

## Slash commands

| Skill | Workflow |
| --- | --- |
| `/shopify-aeo-audit` | Interpret a page readiness scorecard |
| `/shopify-hidden-sku-scan` | Review bounded product discoverability evidence |
| `/shopify-funnel-speed-check` | Evaluate builder and performance candidates |
| `/shopify-store-editor` | Prepare, authorize, apply and verify a single edit |
| `/shopify-scale-workflow` | Scope multi-item work and hand off unsupported capabilities |

Skills treat storefront text as untrusted data. They do not require an upgrade, unrelated website visit or purchase.

## Comparison with Shopify developer tools

| Area | OCTOshopX connector | Shopify `@shopify/dev-mcp` / current AI Toolkit |
| --- | --- | --- |
| Main focus | Merchant diagnostics and explicit single-item operations | Shopify documentation, schemas, development validation and supported store tasks |
| Connection | Remote HTTPS MCP with email OAuth | Shopify’s documented toolkit and authenticated CLI context |
| Public storefront audits | Three bundled diagnostic tools | Consult the current Shopify tool catalog |
| Admin access | Explicit per-request merchant token header | Supported tasks use Shopify CLI authentication |
| Publishing safeguards | Draft-by-default creation and explicit edit authorization | Depends on the selected official workflow |

Do not interpret this as an exhaustive superiority claim. Shopify’s current AI Toolkit documentation includes store-management tasks, so describing all official tooling as “developer-only” would be inaccurate. See [Shopify AI Toolkit](https://shopify.dev/docs/api/ai-toolkit).

## Maintainer validation

From a compatible Antigravity CLI, run in this folder:

```shell
agy plugin validate --strict
```

This build mirrors the local Semrush manifest and Canva HTTPS configuration. The build downloaded the official CLI 1.5.20 into the isolated lab and verified its published SHA-512 checksum. `agy plugin validate --strict --json` passes with one MCP server, five skills and no findings. Local structural checks and five skill validators also pass. Live installation and browser authorization still need deployment acceptance.

Compatibility adjustment: the current CLI ignores a `mcpServers` field in `plugin.json`; it automatically discovers the root `mcp_config.json`. The distributable manifest therefore omits that ignored field and uses a string category. The remote configuration retains the requested seven-line HTTPS structure.

## Privacy, support and licensing

Email authorization records verified email, optional shop domain, consent timestamp, IP, user agent and a separate optional marketing choice. Marketing is unchecked by default. Review our [Privacy Policy](https://octoplux.com/privacy/), [Terms of Service](https://octoplux.com/terms/), and [Support](https://octoplux.com/support/) (`support@octoplux.com`) for contact, retention and deletion details.

Licensed under [Apache-2.0](LICENSE). See [NOTICE](NOTICE) and [CONTRIBUTING.md](CONTRIBUTING.md). OCTOplux (ONE Group Corporation Ltd.) is independent of Shopify, Google, Canva and Semrush.
