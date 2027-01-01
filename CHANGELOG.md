# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.9.0] - 2027-01-01

### Added

- `social-feeds` toolset (37 current and 4 legacy tools): eToro reinstated the feeds, posts, comments, reactions, polls and attachments endpoints withdrawn in Swagger v1.402.0. All 41 operations match the v1.400.0 definitions shipped in 1.0.x. Many of these tools publish, edit or delete content on the authenticated user's eToro account; none is a real-money mutation. Like every toolset, `social-feeds` stays disabled until listed explicitly, and its legacy tools (`getFeedsInstrumentByMarketId`, `getFeedsUserByUserId`, `postFeedsPost`, `postReactionsByPostIdComment`) also need `includeDeprecated`.

### Removed

- `sso-applications` toolset (5 tools: `getApplications`, `createApplications`, `updateApplicationsByClientId`, `deleteApplicationsByClientId`, `rotateApplicationsClientSecretByClientId`) and `sso-scopes` toolset (1 tool: `getScopes`): eToro dropped every `/api/v1/sso/...` endpoint from the Swagger UI document in 1.484.1-44aa365.
- eToro has not published a notice for the SSO removal or for the social feeds reinstatement (the newest Core API changelog entry is v1.393.0), and the core portal document still lists the SSO endpoints. Both changes were present upstream from 2026-12-30 until this release. Configurations that reference `sso-applications`, `sso-scopes` or any of the six operation IDs now fail validation with the offending name.

### Changed

- Catalog refreshed from eToro Swagger UI v1.484.0 to 1.484.1-44aa365: 188 tools across 24 toolsets (was 153 across 25). No read-only or real-money classification changed. The 147 remaining operations differ only in regenerated `x-request-id` example values and renamed component schemas with identical content.
- The catalog's publication-consistency warnings now list the six SSO operations as present only in the core portal document, and the social feeds operations as absent from both portal documents.

### Fixed

- The README toolset table lists `beta-examples`, which was missing since 1.8.0.

## [1.8.5] - 2026-12-25

### Changed

- Catalog refreshed from eToro Swagger UI v1.481.0 to v1.484.0: 153 tools across 25 toolsets (unchanged). No operations were added or removed upstream, no schema changed, and no read-only or real-money classification changed. The only upstream delta is regenerated `x-request-id` example values.

## [1.8.4] - 2026-12-23

### Changed

- Catalog refreshed from eToro Swagger UI v1.479.0 to v1.481.0: 153 tools across 25 toolsets (unchanged). No operations were added or removed upstream, no schema changed, and no read-only or real-money classification changed. The only upstream delta is regenerated `x-request-id` example values.

## [1.8.3] - 2026-12-21

### Changed

- Catalog refreshed from eToro Swagger UI v1.475.0 to v1.479.0: 153 tools across 25 toolsets (unchanged). No operations were added or removed upstream, no schema changed, and no read-only or real-money classification changed. The only upstream delta is regenerated `x-request-id` example values.

## [1.8.2] - 2026-12-20

### Changed

- Catalog refreshed from eToro Swagger UI v1.473.0 to v1.475.0: 153 tools across 25 toolsets (unchanged). No operations were added or removed upstream, no schema changed, and no read-only or real-money classification changed. The only upstream delta is regenerated `x-request-id` example values.

## [1.8.1] - 2026-12-18

### Changed

- Catalog refreshed from eToro Swagger UI v1.471.0 to v1.473.0: 153 tools across 25 toolsets (unchanged). No operations were added or removed upstream, and no read-only or real-money classification changed. `getTradingInfoPortfolio` and `getTradingInfoDemoPortfolio` response schemas reference `TradingDemoApi_Position` again, which has the same content as `TradingRealApi_Position`. The remaining upstream delta is regenerated `x-request-id` example values.

## [1.8.0] - 2026-12-17

### Added

- `beta-examples` toolset with two read-only tools, `getBetaExampleBar` (`GET /api/v1/beta-example/bar`) and `getBetaExampleFoo` (`GET /api/v1/beta-example/foo`). eToro describes both as dummy beta example routes returning the same authenticated user profile as `GET /api/v1/me`. They appear in Swagger UI but not in the core or deprecated portal documents, so the catalog reports them in its publication-consistency warning. Like every toolset, `beta-examples` stays disabled until listed explicitly.

### Changed

- Catalog refreshed from eToro Swagger UI v1.465.1 to v1.471.0: 153 tools across 25 toolsets (was 151 across 24). No operations were removed and no read-only or real-money classification changed. Other upstream differences are regenerated `x-request-id` example values.

## [1.7.6] - 2026-12-15

### Changed

- Catalog refreshed from eToro Swagger UI v1.461.0 to v1.465.1: 151 tools across 24 toolsets (unchanged). No operations were added or removed upstream, no request or response schema changed, and no read-only or real-money classification changed. The upstream delta is regenerated `x-request-id` example values.

## [1.7.5] - 2026-12-11

### Changed

- Catalog refreshed from eToro Swagger UI v1.459.0 to v1.461.0: 151 tools across 24 toolsets (unchanged). No operations were added or removed upstream, no request or response schema changed, and no read-only or real-money classification changed. The upstream delta is regenerated `x-request-id` example values.

## [1.7.4] - 2026-12-09

### Changed

- Catalog refreshed from eToro Swagger UI v1.457.0 to v1.459.0: 151 tools across 24 toolsets (unchanged). No operations were added or removed upstream, no request or response schema changed, and no read-only or real-money classification changed. The upstream delta is regenerated `x-request-id` example values.

## [1.7.3] - 2026-12-08

### Changed

- Catalog refreshed from eToro Swagger UI v1.456.0 to v1.457.0: 151 tools across 24 toolsets (unchanged). No operations were added or removed upstream, and no read-only or real-money classification changed. `getTradingInfoPortfolio` and `getTradingInfoDemoPortfolio` response schemas reference `TradingDemoApi_Position` again, which has the same content as `TradingRealApi_Position`. The remaining upstream delta is regenerated `x-request-id` example values.

## [1.7.2] - 2026-12-07

### Changed

- Catalog refreshed from eToro Swagger UI v1.443.0 to v1.456.0: 151 tools across 24 toolsets (unchanged). No operations were added or removed upstream, and no read-only or real-money classification changed. `getTradingInfoPortfolio` and `getTradingInfoDemoPortfolio` response schemas reference `TradingRealApi_Position` again, which has the same content as `TradingDemoApi_Position`. The remaining upstream delta is regenerated `x-request-id` example values.

## [1.7.1] - 2026-12-06

### Changed

- Catalog refreshed from eToro Swagger UI v1.441.0 to v1.443.0: 151 tools across 24 toolsets (unchanged). No operations were added or removed upstream, and no read-only or real-money classification changed. `getTradingInfoPortfolio` and `getTradingInfoDemoPortfolio` response schemas reference `TradingDemoApi_Position` again, which has the same content as `TradingRealApi_Position`. The remaining upstream delta is regenerated `x-request-id` example values and a documentation marker in the API description.

## [1.7.0] - 2026-12-05

### Removed

- `app-data` toolset (1 tool): eToro withdrew `GET /api/v1/keydata/{application}` (`getKeydataByApplication`) from the published API documents in Swagger v1.437.0.
- `data` toolset (7 tools): eToro withdrew `getPriceCandles`, `getPriceCandleCoverage`, `getClosedPositionEventsHistory`, `getStockbackPayments`, `getStockbackPromoStatus`, `listStrategyPrompts` and `getStrategyPrompt` (every `/api/v1/data/...` endpoint) in Swagger v1.441.0.
- eToro has not published a deprecation or withdrawal notice for either removal (the newest Core API changelog entry is v1.393.0). Both were absent from every upstream version for at least a day before this release. Configurations that reference `app-data`, `data` or any of the eight operation IDs now fail validation with the offending name.

### Changed

- Catalog refreshed from eToro Swagger UI v1.427.0 to v1.441.0: 151 tools across 24 toolsets.
- `getUserInfoPeopleSearch` (`GET /api/v1/user-info/people/search`) no longer accepts the `isTestAccount`, `optIn` and `blocked` filters. It adds `gainMin`, `riskScoreMin`, `riskScoreMax`, `copiersMin`, `copiersMax`, `winRatioMin`, `profitableMonthsPctMin` and `tradesMin`. Its response items no longer document 23 fields, among them `activeWeeks`, `aumTierV2`, `blocked`, `country`, `customerId`, `tags` and `verified`.
- The order execution tools (v1, v2 and v3 create and cancel, real and demo) document higher rate limits for eToro Club members (Silver and Gold 50, Platinum and Platinum+ 100, Diamond 200 requests per 60 seconds). The base 20 requests per 60 seconds shared quota is unchanged. The real-money ones among these tools remain real-money mutations; no read-only or real-money classification changed.
- `getMe` no longer marks `gender` and `dateOfBirth` as required: eToro omits them when the user has none on record.
- `getTradingInfoPortfolio` and `getTradingInfoDemoPortfolio` response schemas reference `TradingRealApi_Position` again, which has the same content as `TradingDemoApi_Position`. The remaining upstream delta is regenerated `x-request-id` example values.

## [1.6.0] - 2026-11-28

### Changed

- Catalog refreshed from eToro Swagger UI v1.417.0 to v1.427.0: 159 tools across 26 toolsets (unchanged). No operations were added or removed upstream.
- Copy-trading tools can now name the copied investor by `parentUsername`, on real and demo accounts alike. `registerCopyTrading` and `registerCopyTradingDemo` accept it as an alternative to `parentCID` (send one of the two when `mirrorID` is not sent). `checkCopyTradingEligibility` and `checkCopyTradingEligibilityDemo` accept it too and no longer require `parentCID`. `closeCopyTrading`, `closeCopyTradingDemo`, `closeCopyTradingViaPost` and `closeCopyTradingViaPostDemo` no longer require `mirrorID` and accept `parentCID` or `parentUsername` instead; send exactly one of the three.
- All eight copy-trading tools document a new `404` response for an unknown copy or investor, and their `400` validation descriptions were reworded; the register and eligibility descriptions now state that Smart Portfolios can be copied. `registerCopyTrading`, `closeCopyTrading` and `closeCopyTradingViaPost` remain real-money mutations.
- `getTradingInfoPortfolio` and `getTradingInfoDemoPortfolio` response schemas now reference `TradingDemoApi_Position` again, which has the same content as the previously referenced `TradingRealApi_Position`. Apart from that reference and the copy-trading changes above, the upstream delta is regenerated `x-request-id` example values across every operation — no parameter, description, or other schema changes.

## [1.5.0] - 2026-11-16

### Changed

- Catalog refreshed from eToro Swagger UI v1.415.0 to v1.417.0: 159 tools across 26 toolsets (unchanged). No operations were added or removed upstream.
- `registerCopyTrading` and `registerCopyTradingDemo` (`POST /api/v2/trading/copy`, `POST /api/v2/trading/copy/demo`) accept two new optional body fields: `mirrorID`, to add or remove funds on an existing copy by its id, and `mirrorSLPercentage`, an optional copy stop-loss (greater than 0 and less than 100). `parentCID` is no longer required; send it to start or edit a copy of an investor, or send `mirrorID` instead. `registerCopyTrading` remains a real-money mutation.
- `getTradingInfoPortfolio` and `getTradingInfoDemoPortfolio` response schemas now reference `TradingRealApi_Position`, which has the same content as the previously referenced `TradingDemoApi_Position`.

## [1.4.2] - 2026-11-12

### Changed

- Catalog refreshed from eToro Swagger UI v1.413.0 to v1.415.0: 159 tools across 26 toolsets (unchanged). No operations were added or removed upstream. The entire upstream delta is a version bump plus regenerated `x-request-id` example values across every operation — no parameter, schema, or description changes.

## [1.4.1] - 2026-11-06

### Changed

- Catalog refreshed from eToro Swagger UI v1.408.0 to v1.413.0: 159 tools across 26 toolsets (unchanged). No operations were added or removed upstream. The SSO applications API documentation now covers partner-reserved scopes — `GET /api/v1/sso/scopes` does not list them, and create/update reject them with `400` — and documents a retryable `409` collision response on application creation.

## [1.4.0] - 2026-11-03

### Added

- Two `data` tools: `listStrategyPrompts` (`GET /api/v1/data/strategy-prompts`) and `getStrategyPrompt` (`GET /api/v1/data/strategy-prompts/{id}`) — eToro's strategy-prompt catalog, added in Swagger v1.408.0.

### Changed

- Catalog refreshed from eToro Swagger UI v1.405.0 to v1.408.0: 159 tools across 26 toolsets. The API-portal documents now include `getClubs`, so the v1.3.0 publication warning is resolved and publication surfaces are consistent again.

## [1.3.0] - 2026-11-02

### Added

- `clubs` toolset (1 tool): eToro reinstated the Clubs endpoint `GET /api/v1/clubs` (`getClubs`) in Swagger v1.405.0, one version after withdrawing it in v1.404.0. Configurations referencing `clubs` or `getClubs` work again.

### Changed

- Catalog refreshed from eToro Swagger UI v1.404.0 to v1.405.0: 157 tools across 26 toolsets. At publication time `getClubs` is present in the Swagger UI document but absent from both API-portal documents; the release notes carry this as a publication warning.

## [1.2.0] - 2026-11-02

### Removed

- `clubs` toolset (1 tool): eToro withdrew the Clubs endpoint `GET /api/v1/clubs` (`getClubs`) from the published API documents in Swagger v1.404.0. Configurations that reference `clubs` or `getClubs` now fail validation with the offending name.

### Changed

- Catalog refreshed from eToro Swagger UI v1.402.0 to v1.404.0: 156 tools across 25 toolsets. Adds `getStockbackPayments` (stockback payment history under the `data` toolset) and picks up upstream parameter and schema metadata updates across existing operations.

## [1.1.0] - 2026-10-31

### Removed

- `social-feeds` toolset (37 current and 4 legacy tools): eToro withdrew all social feed endpoints—feeds, posts, reactions, and attachments—from the published API documents in Swagger v1.402.0, following their deprecation notice of 2026-06-17 and withdrawal notice of 2026-08-18. Configurations that reference `social-feeds` or any of its tools now fail validation with the offending name.

### Changed

- Catalog refreshed from eToro Swagger UI v1.400.0 to v1.402.0: 156 tools across 26 toolsets.

## [1.0.1] - 2026-10-26

### Added

- Official MCP Registry registration: a schema-validated `server.json` describing the npm package, stdio transport, credential and tool-selection environment variables, plus the matching `mcpName` field in `package.json` (registry name `io.github.n-kostadinov/etoro-trading-mcp`).

## [1.0.0] - 2026-10-25

### Added

- Initial local stdio MCP server for eToro's Swagger UI API, generated from source version v1.400.0.
- 197 fine-grained tools across 27 configurable toolsets, including all 19 legacy operations behind an explicit opt-in.
- Allowlist-only tool exposure: every toolset is disabled by default and tools are exposed only by listing toolsets (`enabledToolsets` / `ETORO_ENABLED_TOOLSETS` / `--enable-toolset`) or individual tools (`enabledTools` / `ETORO_ENABLED_TOOLS` / `--enable-tool`); enabling a toolset enables all of its tools. The documented demo-safe example (`market-data`, `trading-demo`) enables 28 tools — 11 market-data tools and 17 demo-trading tools — without touching real money.
- JSON file, environment, and CLI configuration with deterministic precedence and per-toolset/per-tool allowlists; unknown configuration keys fail validation with the offending property named.
- Mutual-exclusive API-key-pair and bearer-token authentication, automatic request IDs, and credential redaction.
- OpenAPI 3.0/JSON Schema mixed-dialect compilation with local `$defs`, nullable schemas, and the PNG/JPEG multipart upload.
- Shared rate-limit tracking, conservative read-only retries, bounded timeouts and response sizes, redirect rejection, and structured HTTP results.
- Generated tool/toolset references plus configuration, trading, security, and troubleshooting guides.
- Agent-oriented `INSTALL.md` and human-oriented `README.md`.
- Unit and MCP stdio integration suites covering all catalog operations without live eToro calls.
- Daily Swagger synchronization workflow that opens reviewable update branches and pull requests.
- Tag-driven npm provenance publication through a protected GitHub Environment and GitHub release automation.

### Security

- Real-money mutations require both tool selection and `ETORO_ALLOW_REAL_MONEY=true`.
- eToro portal passwords are never accepted.
- Credentials and request/response bodies are excluded from diagnostics.
