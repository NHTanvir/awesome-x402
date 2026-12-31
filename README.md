# Awesome `x402` [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of x402 paid APIs, facilitators and SDKs. Every API must answer an unpaid call with a valid HTTP 402, and is tested again each week.

With x402, a program pays for a single API request over HTTP. The server answers `402 Payment Required` with a price; the program pays, usually in a stablecoin such as USDC, and repeats the request. The list also holds entries for MPP, the Machine Payments Protocol, which uses the same status code.

**Add your x402 service:**

1. Fork this repo and branch from `develop`.
2. Add one file, `entries/<slug>.toml`, from the template in [AGENTS.md](AGENTS.md). Touch nothing else.
3. Copy `network` and `asset` from your own 402 (the `PAYMENT-REQUIRED` header is base64 JSON).
4. Run `python scripts/validate.py entries/<slug>.toml && python scripts/probe.py entries/<slug>.toml`.
5. Open a pull request against `develop`. CI calls your endpoint unpaid and expects a valid x402 v2 402.

`README.md`, `entries.json` and `docs/` are generated after the merge: do not edit them. No tokens, presales, airdrops or investment offers. Review within 48 hours. No fork? Use the "Add an x402 entry" issue form.

**55 entries**. On 2026-12-28, 26 of 40 paid APIs answered an unpaid call with a valid 402.

## Contents

- [Paid APIs](#paid-apis)
- [Facilitators](#facilitators)
- [SDKs](#sdks)
- [Tools](#tools)
- [For AI Agents](#for-ai-agents)
- [Guides](#guides)
- [Limits](#limits)

## Paid APIs

The last check called each endpoint once without paying. The price is for that call; its query string is in `entries.json`. A state in bold marks an endpoint that failed.

- [Agent Skill Scan](https://stackintercept.com) - Scans agent instruction files (SKILL.md, AGENTS.md, CLAUDE.md) for prompt-injection, remote-exec and hidden-Unicode patterns. [Docs](https://stackintercept.com/openapi.json), `POST https://stackintercept.com/v1/scan`, 0.01 USDC on Base.
- [AgentMail](https://www.agentmail.to) - Email inboxes for agents. The call shown creates an address that can send and receive. [Docs](https://docs.agentmail.to/integrations/x402), `POST https://x402.api.agentmail.to/v0/inboxes`, 2 USDC on Base.
- [AI Fusion One](https://theaiworldnetwork.com) - Source-attributed lookup of companies, manufacturers, products and organizations from Wikidata. [Docs](https://theaiworldnetwork.com/docs), `GET https://theaiworldnetwork.com/v1/intelligence/search`, 0.05 USDC on Base.
- [Alchemy RPC](https://www.alchemy.com) - JSON-RPC node access without an account. The call shown goes to Base. [Docs](https://www.alchemy.com/docs/x402-payments), `POST https://x402.alchemy.com/base-mainnet/v2`, 0.001 USDC on Base.
- [Apify](https://apify.com) - Runs web scrapers and other automation tools. One payment buys a prepaid API token. [Docs](https://docs.apify.com/integrations/x402), `GET https://agi.apify.com/protocols/x402/prepaid-tokens`, 1 USDC on Base.
- [BlockRun](https://blockrun.ai) - Chat, image, video, music and speech models behind one API. [Docs](https://blockrun.ai/docs), `POST https://blockrun.ai/api/v1/chat/completions`, 0.002 USDC on Base.
- [Blockscout](https://www.blockscout.com) - Block explorer data for many chains: addresses, transactions, tokens and network statistics. [Docs](https://docs.blockscout.com/devs/x402-payments), `GET https://api.blockscout.com/1/api/v2/stats`, 0.002 USDC on Base.
- [BNM Data Shop](https://ticks.bnm.farm) - Official USDA farm market prices (cattle, hay, grain) and other agency records as JSON, paid per request. [Docs](https://ticks.bnm.farm/llms.txt), `GET https://ticks.bnm.farm/ticks`, 0.05 USDC on Base.
- [BuiltWith](https://builtwith.com) - Lists the technologies that a website uses, one domain per call. [Docs](https://api.builtwith.com/), `GET https://api.builtwith.com/agent/domain`, 0.0495 USDC on Base.
- [Checksmith SafeCheck](https://safecheck.checksmith.dev) - Deterministic Base transaction pre-flight auditor, Safe CREATE2 parity verifier, and EIP-7702 inspector. [Docs](https://safecheck.checksmith.dev/llms.txt), `POST https://safecheck.checksmith.dev/v1/preflight`, 0.01 USDC on Base.
- [Checksmith VerifySmith](https://verifysmith.checksmith.dev) - Email deliverability, disposable detection, IANA RDAP age, SPF/DMARC/DKIM audits, and 10-item batch checks. [Docs](https://verifysmith.checksmith.dev/llms.txt), `POST https://verifysmith.checksmith.dev/v1/verify/email`, 0.01 USDC on Base.
- [CiteCheck x402](https://vps.chuktaiwai.com/citecheck/) - Verify academic citations and DOIs against Crossref and OpenAlex to catch fabricated references. [Docs](https://vps.chuktaiwai.com/citecheck/pricing), `POST https://vps.chuktaiwai.com/x402-cite/api/v1/verify`, 0.05 USDC on Base.
- [Clayton Cybersecurity](https://claytoncyber.com) - Deterministic security triage, passive OSINT, cryptographic notarization, and compliance APIs for AI agents on Base USDC. [Docs](https://claytoncyber.com/.well-known/x402.json), `GET https://claytoncyber.com/api/agent/x402`, 0.01 USDC on Base.
- [Exa](https://exa.ai) - Web search that returns ranked pages, with their text or highlights on request. [Docs](https://exa.ai/docs/integrations/payments/x402/quickstart), `POST https://api.exa.ai/search`, 0.007 USDC on Base.
- [Mirai Agent Checks](https://api.mymirai.online) - Pay-per-call checks for AI agents: prompt injection, JSON repair, dependency CVEs, phishing URLs, OFAC addresses. [Docs](https://api.mymirai.online/llms.txt), `POST https://api.mymirai.online/v1/text/guard`, 0.0019 USDC on Base.
- [mpmworld](https://mpmworld.com) - Checks a software package for known malware and vulnerabilities before you install it. [Docs](https://mpmworld.com/docs), `GET https://api.mpmworld.com/v1/check/package`, 0.005 USDC on Base.
- [Neynar](https://neynar.com) - Farcaster data: users, casts and feeds of the social network. [Docs](https://docs.neynar.com/reference/fetch-bulk-users), `GET https://api.neynar.com/v2/farcaster/user/bulk`, 0.01 pathUSD on Tempo, MPP.
- [Official Records Hub](https://officialrecordshub.com) - Public records: US vehicle, company and property data, and property reports for UK postcodes. [Docs](https://officialrecordshub.com/llms.txt), `GET https://officialrecordshub.com/us-vin-decode`, 0.01 USDC on Base.
- [Orizn Visa API](https://visa.orizn.app) - Visa and entry rules for a passport and a destination, with documents, fees and visa-free days. [Docs](https://visa.orizn.app/docs), `GET https://visa.orizn.app/api/x402/visa`, 0.03 USDC on Base.
- [Orthogonal](https://www.orthogonal.com) - Catalog of third-party data APIs. The call shown is a Google search through Serper. [Docs](https://www.orthogonal.com/docs), `POST https://x402.orthogonal.com/serper/search`, 0.001 USDC on Base.
- [Pathmint](https://pathmint.edge.report) - Checks an x402 resource URL before an agent pays it and reports whether it is live or a ghost listing. [Docs](https://pathmint.edge.report/llms.txt), `GET https://pathmint.edge.report/v1/ping`, 0.01 USDC on Base.
- [Perplexity by Locus](https://paywithlocus.com) - Chat answers from Perplexity, one of the third-party APIs that Locus offers per request. [Docs](https://docs.paywithlocus.com/wrapped-apis/pay-without-account), `POST https://perplexity.x402.paywithlocus.com/perplexity/chat`, up to 0.001 USDC on Base.
- [Pinata IPFS Uploads](https://pinata.cloud) - Uploads a public or private file to IPFS without an account. [Docs](https://402.pinata.cloud), `POST https://402.pinata.cloud/v1/pin/public`, 0.001 USDC on Base.
- [Porchlight Bots](https://porchlightbots.com) - 212 public-data datasets and verdicts: verify a business or contractor license, pay per confirmed row, receipt with source and date. [Docs](https://porchlightbots.com/x402/pricing), `GET https://porchlightbots.com/x402/verify_contractor_license`, 0.02 USDC on Base.
- [PostalForm](https://postalform.com) - Prints a document and sends it as a letter by post. [Docs](https://postalform.com/agents), `POST https://postalform.com/api/machine/orders`, 3.4 USDC on Base.
- [Quicknode RPC](https://www.quicknode.com) - JSON-RPC calls to many blockchains, paid per request or from a credit bundle. [Docs](https://www.quicknode.com/docs/build-with-ai/x402-payments), `POST https://x402.quicknode.com/base-mainnet`, 0.001 USDC on Base.
- [R7Lab GEO Audit](https://r7ai.xyz/geo) - Audits public URLs for AI search readiness, llms.txt, robots.txt crawler rules, Schema.org JSON-LD, and PQC TLS 1.3. [Docs](https://github.com/R7lab/r7lab-mcp-actors), `POST https://r7ai.xyz/mcp/v1/geo-audit`, 0.01 USDC on Base.
- [SLYD Compute](https://rent.slyd.ai) - Takes a screenshot of a public web page in Chromium, and runs browser and Python jobs. [Docs](https://rent.slyd.ai/llms.txt), `POST https://rent.slyd.ai/v1/jobs/website-screenshot`, 0.001 USDC on Base.
- [StableEmail](https://stableemail.dev) - Sends an email with one request, from a shared address or from your own subdomain. [Docs](https://stableemail.dev/llms.txt), `POST https://stableemail.dev/api/send`, 0.02 USDC on Base.
- [StableEnrich](https://stableenrich.dev) - Company, people and web data from several providers, such as Exa, Firecrawl and Google Maps. [Docs](https://stableenrich.dev/llms.txt), `POST https://stableenrich.dev/api/exa/search`, 0.01 USDC on Base.
- [StableTravel](https://stabletravel.dev) - Flight prices, award seats, live flight tracking and airport weather. [Docs](https://stabletravel.dev/llms.txt), `GET https://stabletravel.dev/api/flightaware/airports/KSFO/weather/observations`, 0.004 USDC on Base.
- [Strale](https://strale.io) - Checks business data, such as IBANs, EU VAT rates and US company records. [Docs](https://strale.io/docs), `GET https://api.strale.io/x402/v2/iban-validate`, 0.054 USDC on Base.
- [SunlitVerify](https://sunlitverify.com) - Evidence-native fact verification for AI agents: live official-source checks, pay-per-call, no API keys. [Docs](https://sunlitverify.com/llms.txt), `POST https://sunlitverify.com/v1/verify_general_fact`, 0.02 USDC on Base.
- [Telnyx Text to Speech](https://telnyx.com) - Turns up to 3,000 characters into an MP3, with more than 4,000 voices to choose from. [Docs](https://x402.telnyx.com), `POST https://x402.telnyx.com/v1/audio/speech`, 0.018 USDC on Base.
- [The Graph](https://thegraph.com) - GraphQL queries to a subgraph through the Graph Foundation gateway. [Docs](https://thegraph.com/docs/en/subgraphs/providers/graph-foundation/x402-payments/), `POST https://gateway.thegraph.com/api/x402/subgraphs/id/5zvR82QoaXYFyDEKLZ9t6v9adgnptxYpKpSbxtgVENFV`, 0.01 USDC on Base.
- [TheIToons Brand Brief](https://app.theitoons.com/developers/brand-brief) - Brand brief in one call: canonical domain, Google Maps presence, owned vs third-party mentions. [Docs](https://app.theitoons.com/developers/brand-brief.md), `POST https://app.theitoons.com/api/v1/brand-brief`, 0.05 USDC on Base.
- [UAE FineShield](https://fineshield.bizhacksdaily.com) - UAE e-invoicing readiness report for SMEs: ASP deadline, go-live date and published penalty exposure. [Docs](https://fineshield.bizhacksdaily.com/llms.txt), `POST https://fineshield.bizhacksdaily.com/api/x402/readiness-report`, 0.05 USDC on Base.
- [Wolfram Alpha by Sponge](https://paysponge.com) - Short answers to maths, science and data questions, served through the Sponge gateway. [Docs](https://products.wolframalpha.com/short-answers-api/documentation), `GET https://wolframalpha.x402.paysponge.com/v1/result`, 0.01 USDC on Base.
- [XRPC](https://xrpc.sh) - Zero-KYC multi-chain RPC, indexed explorers, and 24-tool MCP server. One payment buys prepaid credits (100k+). [Docs](https://xrpc.sh/skill.md), `POST https://xrpc.sh/pay/x402/verify`, 0.25 USDC on Base.
- [You.com Search](https://you.com) - Web and news search results with titles, links and snippets. [Docs](https://you.com/docs/administration/machine-payments/x402), `GET https://api.you.com/v1/search`, 0.005 USDC on Base.

## Facilitators

Services that verify and settle payments, so an API never talks to a network itself. Each one answered `GET /supported` with at least one x402 v2 payment kind.

- [Circle Facilitator Service](https://developers.circle.com/x402-facilitators) - Settles USDC on Arc, Base and Polygon. A Circle API key is needed except for the test trial. [Docs](https://developers.circle.com/facilitator-service), `https://api.circle.com/v1/facilitator/x402`, Polygon, Base, Base Sepolia, 3 other networks.
- [Kobaru](https://www.kobaru.io) - Public verify and settle endpoints for Solana, Base and SKALE, with no account. [Docs](https://docs.kobaru.io), `https://gateway.kobaru.io`, Base, Base Sepolia, Solana, Solana devnet, 2 other networks.
- [OpenFacilitator](https://www.openfacilitator.io) - Free and open source, for Base, Solana and Stacks, with no account. [Docs](https://www.openfacilitator.io/docs), `https://pay.openfacilitator.io`, Base, Base Sepolia, Solana, Solana devnet, 1 other network.
- [Polygon x402 Facilitator](https://docs.polygon.technology/payment-services/agentic-payments/x402/intro) - Verifies and settles USDC payments on Polygon mainnet, run by Polygon. [Docs](https://docs.polygon.technology/payment-services/agentic-payments/x402/reference), `https://x402.polygon.technology`, Polygon.
- [x402.org Facilitator](https://www.x402.org) - Public facilitator of the x402 project for development on test networks. [Docs](https://docs.x402.org/core-concepts/facilitator), `https://x402.org/facilitator`, Base Sepolia, Solana devnet, 5 other networks.

## SDKs

Libraries that ask for payments or make them.

- [A2A x402 Extension](https://github.com/google-agentic-commerce/a2a-x402) - Adds x402 payments to the Agent2Agent protocol, with a specification and a Python library. [Docs](https://github.com/google-agentic-commerce/a2a-x402/blob/main/spec/v0.2/spec.md), Apache-2.0.
- [mpp-rs](https://github.com/tempoxyz/mpp-rs) - Rust SDK for servers that charge with Tempo or Stripe, and for clients that pay the challenge. [Docs](https://mpp.dev/sdk/rust), Apache-2.0, MPP.
- [mppx](https://github.com/wevm/mppx) - TypeScript SDK for servers and clients, with a command line tool and a payments proxy. [Docs](https://mpp.dev/sdk/typescript), MIT, MPP.
- [Pay Kit](https://github.com/solana-foundation/pay-kit) - Stablecoin paywall for HTTP routes in nine languages, over x402 and MPP on Solana. [Docs](https://pay.sh/docs/sdk), MIT.
- [pympp](https://github.com/tempoxyz/pympp) - Python SDK for servers and clients, with FastAPI support and Tempo and Stripe payments. [Docs](https://mpp.dev/sdk/python), Apache-2.0, MPP.
- [x402 Python SDK](https://github.com/x402-foundation/x402/tree/main/python/x402) - Client, server and facilitator code, with support for FastAPI, Flask, HTTPX and Requests. [Docs](https://docs.x402.org/getting-started/quickstart-for-buyers), Apache-2.0.
- [x402 TypeScript SDK](https://github.com/x402-foundation/x402/tree/main/typescript) - Client, server and facilitator packages for Express, Fastify, Hono and Next.js. Go and Java SDKs are in the same repository. [Docs](https://docs.x402.org/getting-started/quickstart-for-sellers), Apache-2.0.
- [x402-rs](https://github.com/x402-rs/x402-rs) - Rust crates for Axum and Reqwest, and a facilitator server that you can run. [Docs](https://docs.rs/x402-axum), Apache-2.0.

## Tools

Programs built on the protocols.

- [Pay](https://github.com/solana-foundation/pay) - Command line tool and MCP server that pay x402 and MPP requests after you approve them. [Docs](https://pay.sh/docs), MIT.
- [x402-facilitator](https://github.com/second-state/x402-facilitator) - Facilitator server in Rust that you host yourself, forked from x402-rs. [Docs](https://docs.rs/x402-facilitator), Apache-2.0.

## For AI Agents

```
To find a paid API, read entries.json (fields: name, kind, protocol, endpoint, method, network, asset, price, health).
Use only entries with health = "ok". Stop if the live 402 differs from the entry.
```

## Guides

- [Which APIs accept x402 payments?](https://github.com/NHTanvir/awesome-x402/blob/develop/docs/apis-that-accept-x402.md) - One table with the call, price, network and state of every API here.
- [How do I make my API return a valid x402 402?](https://github.com/NHTanvir/awesome-x402/blob/develop/docs/return-a-valid-x402-402.md) - The header, its fields and a command to test it.
- [x402 or MPP?](https://github.com/NHTanvir/awesome-x402/blob/develop/docs/x402-or-mpp.md) - How the two protocols differ on the wire.
- [How are entries checked?](https://github.com/NHTanvir/awesome-x402/blob/develop/docs/how-entries-are-checked.md) - Every rule and every health state.
- [Compared with the xpaysh list](https://github.com/NHTanvir/awesome-x402/blob/develop/docs/vs-xpaysh.md) - What each list is good at.

## Limits

- A valid 402 proves that an endpoint asks for payment in the right format. We never pay, so we do not know what it delivers afterwards. Start with a small amount.
- The price is what the endpoint asked for the call shown, with an empty JSON body for `POST`. Many APIs change the price with the input.
- "Up to" means that the payment scheme is `upto`: the server may charge less than this ceiling.
- Prices are printed only for the tokens in `data/assets.toml`, whose decimals we read from the contracts.
- A facilitator is tested with `GET /supported` only. We do not test that it verifies or settles a payment.
- An entry named "X by Y" is served by Y. We did not check the agreement between the two companies.
- SDKs and tools are looked up on GitHub: license, archived or not, last push. Nothing is installed or run.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) and `AGENTS.md`, then open a pull request that adds one file under `entries/`. Entries by the maintainer are tagged "(maintainer)". No sponsors and no affiliate links.
