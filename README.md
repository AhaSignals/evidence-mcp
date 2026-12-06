# AhaSignals Evidence MCP

Check a financial claim's source, cutoff and cash arithmetic. The server runs locally against bundled, fixed research snapshots. It makes no network requests, reads no account credentials and publishes nothing.

[Research page and installation](https://ahasignals.com/research/company-kpi-history/#agent-connection) · [Compute commitments source review](https://ahasignals.com/research/global-ai-disclosure-evidence/#compute-commitments) · [Citable complete example](examples/compute-cash.md)

## Run

Requires Node.js 22 or newer. Download the `.mcpb` file and `SHA256SUMS` from the [versioned GitHub Release](https://github.com/AhaSignals/evidence-mcp/releases/tag/v0.2.9). A compatible MCPB host can import the bundle. Host-specific installation and permissions still apply; directory listing does not install a server automatically.

Alternatively clone this repository and pin the release tag. No npm account or dependency installation is required:

```sh
git clone https://github.com/AhaSignals/evidence-mcp.git
cd evidence-mcp
git checkout v0.2.9
```

Then run:

```sh
node server.mjs coverage
node demo.mjs
node examples/scope-check.mjs
node examples/compute-cash.mjs
```

Configure a local MCP host with the absolute path to the unpacked server:

```json
{"mcpServers":{"ahasignals-evidence":{"command":"node","args":["/absolute/path/to/package/server.mjs"]}}}
```

The path is a placeholder. This configuration starts a stdio process, not an HTTP server. Hosts with a different configuration format should use the same command and argument. Read RESEARCH.md or the `check_operating_evidence` MCP prompt for the research sequence. No API key is needed for this server; the host's model usage is separate.

## Scope

- Global disclosure query: 41 selected companies at the packaged cutoff; prior cutoffs respect prospective enrollment. This is not a comprehensive market universe.
- Cash review: the separately frozen historical 12-company review. The larger global cohort does not expand this tool's scope.
- Compute commitments: a separate reviewed Anthropic counterparty case, 16 events, 27 cash inputs and five cash bridges. It does not add a 42nd cohort issuer.
- Operating evidence: CRM, ADBE, INTU and PYPL; nine annotations, five cash calculations and six dated product-terms observations. No complete management-promise outcome panel yet.

Use `get_coverage` for exact pins and clocks. Financial facts are admitted under capture/review rules; historical first-public availability may remain unknown. Missing records are not evidence of business deterioration. Only comparable observations of the same product and billing unit support a list-price change. No stock prices, market-response model, forecasts, validated factor, execution or independent financial assurance are included.

## Tools and replay

`get_coverage`, `query_disclosure_evidence`, `get_operating_changes`, `trace_claim`, `check_cash_bridge`, `review_claim`, `query_compute_commitments`, `check_compute_cash_bridge`, `replay_evidence`.

Replies include a packet hash and a resource URI. Read that resource to get full evidence, and save both its exact text and hash. The session retains eight packets; restarting loses that cache. Replay requires this original package. A hash verifies consistency, not private-source authenticity. Tool results may be sent to the host model provider under its own policy.

`node demo.mjs` exercises a real stdio handshake, lists tools, queries the CRM scope annotation, verifies the earlier cutoff returns no records, recomputes PYPL cash flow and replays a saved packet. This is a protocol integration test, not an independent investor adoption claim or a model-performance evaluation.

## Updates and citation

The server does not auto-download a newer snapshot. Install a newly reviewed package explicitly and retain the prior version for old-cutoff replay. Dataset changes and package updates are separate from source checking. Pin `pins.json`, the package version and the returned packet SHA-256 when citing a result.

Original code: MIT. Bundled original research annotations: CC BY 4.0 under their included licenses. Third-party source material retains its own rights; raw issuer documents are not included. Review is AI-assisted single-operator. AhaSignals is independent of named companies and compatible hosts; research only, not investment, legal, tax or accounting advice.

MCP namespace: `com.ahasignals/evidence`. Directory publication is checked separately from code publication.

## Reproduce a scope check

```sh
node examples/scope-check.mjs
```

The illustrative claim is that Agentforce ARR above USD 1.5 billion proves comparable organic growth. The reviewed FY2027 Q2 annotation says the scope includes AI offerings, Slackbot and Headless 360. A reviewed prior definition and common-scope reconciliation are missing. The result is **UNKNOWN**, with `comparableOrganicGrowth: null`; the script does not manufacture a prior-period amount or a valuation change. It also checks the earlier admission cutoff and replays the evidence packet.

The expected result is in [examples/scope-check.expected.json](examples/scope-check.expected.json). The source locator, document hash and review clocks allow readers to challenge the annotation against the issuer's original disclosure. This scripted example is not an evaluation of any model or evidence of external adoption.

## Local verification and packaging

```sh
npm test
python3 scripts/build_bundle.py
python3 scripts/verify_release.py
```

`npm test` runs local Node commands without installing dependencies. Packaging uses Python's standard library, fixed ZIP timestamps and an explicit file allowlist. The separate official MCPB CLI can validate `manifest.json`. For the optional official SDK interoperability test, install `@modelcontextprotocol/sdk` separately, set `MCP_SDK_ROOT` to its package directory and run `node sdk-smoke.mjs`.

Source code is MIT; evidence annotations retain their included CC BY 4.0 licenses. There are no scheduled workflows in this repository. New data requires source review and a new pinned release; directory registration does not imply live updates.

## Reproduce the complete compute case

[Read the case](examples/compute-cash.md), run `node examples/compute-cash.mjs`, and compare the [expected result](examples/compute-cash.expected.json). The script uses the actual MCP protocol, checks admission one microsecond before review, reads the full resource, reconciles four cash bridges and replays the saved packet. Individual commitments overlap; contract cash payments remain unknown. Cite the version, cutoff and packet hash using [CITATION.cff](CITATION.cff).

The [previous v0.1.1 release](https://github.com/AhaSignals/evidence-mcp/releases/tag/v0.1.1) remains available for its original 32-company snapshot and packets. Version 0.2.0 packages previously reviewed evidence; it does not create new financial observation dates.

Version 0.2.1 pins global disclosure reviews through November 18. The AAOI record identifies a $550 million gross offering limit. Actual November proceeds are unknown. Earlier packets can be replayed with [v0.2.0](https://github.com/AhaSignals/evidence-mcp/tree/v0.2.0).

Version 0.2.2 updates only the compute data pin to v1.1.0. The November prospectus distinguishes fixed purchases, conditional amounts and variable estimates. Use `cash-change-9m-2026` for the September nine-month reconciliation. The October cutoff and earlier versioned packages retain their evidence.

Version 0.2.3 includes operating evidence v0.1.1. Query INTU to follow two announced definitions into the first quarter and distinguish the subsequent sale agreement from quarter-end cash. October queries still return the original records.

Version 0.2.4 adds two linked comparisons of Salesforce US list prices per user per month. The November 20 and 21 observations enter together at the November 21 review cutoff. Contract prices and the effect on cash collections remain unknown.

Version 0.2.6 adds Marvell and Credo’s October-quarter filings. Marvell reported its quarterly operating cash directly. Credo’s quarter can be reconstructed from two cash-flow statements. Replay earlier packets with their original tagged version.

Version 0.2.7 links Salesforce’s original and revised July work-unit counts. The October quarter uses the revised July comparator. The separate cash check uses Salesforce’s consolidated quarterly cash flow statement.

Version 0.2.8 records the principal and estimated proceeds of Amazon’s December 4 convertible-note issuance. Cash collected from AI customers remains unknown.

Version 0.2.9 records the purchase minimums in Applied Optoelectronics’ supply agreement and the term and first-phase plans for Vistra’s Bryant Ranch power project. Customer payments under both agreements remain unknown.
