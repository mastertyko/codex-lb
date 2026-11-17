# Upstream Metadata Specification

## Purpose
The service SHALL maintain upstream pricing and Codex version metadata with offline fallbacks and repair retained missing request costs.

## Requirements

### Requirement: Automatic pricing metadata with offline fallbacks
The service SHALL refresh validated OpenAI text-token pricing from models.dev's public JSON, supplemented by compatible LiteLLM tier data at startup and periodically, without performing network I/O during cost calculation. It SHALL retain valid prices across partial updates and outages using a last-good persistent cache and a generated bundled snapshot before legacy code defaults. Invalid, negative, non-finite, incomplete, or non-OpenAI entries SHALL NOT replace valid prices. Exact models and their dated snapshots SHALL resolve before broad legacy aliases. Unlisted GPT-5 minor families SHALL remain unpriced until recognized instead of inheriting the generic GPT-5 price. A newer bundled snapshot SHALL take precedence over an older persistent snapshot for overlapping models. Explicit Priority/Flex and long-context rates SHALL be honored when present, including complete tier-specific long-context rates without standard long-context rates. Every long-context rate group SHALL require a positive threshold. Runtime and code-generation catalog reads SHALL enforce a 16 MiB response limit before JSON parsing.

#### Scenario: New model and outage
- **WHEN** a refresh discovers GPT-6 Astra and a later refresh fails
- **THEN** subsequent requests continue using the validated Astra prices, including after restart

### Requirement: Safe missing-cost repair
The service SHALL automatically fill only NULL costs for retained subscription request logs with sufficient token usage and recognized pricing. It SHALL skip external model-source logs and preserve non-NULL costs, including zero. Repairs SHALL execute in bounded transactions under the fold-state lock and mirror the exact cost deltas into lifetime account/key, hourly usage, quarter-hour demand, and report aggregates according to their existing filters, deduplication, dimensions, and watermark boundaries. A partial index SHALL support the bounded eligible-row scan, and PostgreSQL SHALL build that index concurrently with recovery of invalid interrupted builds. Repeated execution SHALL NOT double-count costs or rewrite request counts, token counts, or admission/limit counters. Unexpected refresh and backfill failures SHALL defer retries independently for five minutes while allowing the other operation to proceed.

#### Scenario: Folded history
- **WHEN** a retained Astra request with NULL cost has already been folded
- **THEN** its raw cost and each affected aggregate gain the same correction atomically
- **AND** pruned history and already priced rows remain unchanged

### Requirement: Automated Codex fallback metadata
The service SHALL persist successful stable Codex release resolutions across restarts, reject prereleases, accept stable release tags when display names are unavailable, and back off failed remote lookups while serving the last-good version or configured fallback. A repository command and daily workflow SHALL refresh the bundled stable version and pricing snapshot from public upstream data, with reviewable changes and failure on invalid source data. The daily workflow SHALL regenerate the settings reference and expose repository write credentials only to its publishing step. Previously resolved versions SHALL NOT be downgraded by stale remote data, and persisted versions below the configured fallback SHALL NOT override it.

#### Scenario: Offline restart
- **WHEN** GitHub and npm are unavailable after a successful version resolution and restart
- **THEN** the service uses the persisted stable version without repeated immediate retries

### Requirement: Immutable request pricing basis
New subscription request costs SHALL persist a versioned pricing basis containing the resolved model rate-card fingerprint and effective input, cached-input, cache-write and output unit prices used for that request. Request detail reads SHALL use the captured basis even after catalog changes. Existing rows without a basis SHALL remain supported without fabricated historical provenance, and provider-supplied totals SHALL remain authoritative.

#### Scenario: Catalog changes after a request
- **WHEN** the current catalog changes after a priced request is stored
- **THEN** its stored total, cost breakdown and captured unit prices SHALL remain unchanged

#### Scenario: Legacy or provider row
- **WHEN** no trustworthy captured pricing basis is available
- **THEN** the response SHALL not claim captured unit prices and SHALL preserve its stored total

### Requirement: GPT-6.2 subscription cost estimates

The service SHALL provide offline Standard and Fast token prices for GPT-6.2 Astra and Sol. Standard short-context input, cached input, 30-minute cache write and output prices per million tokens SHALL be 8, 0.40, 10 and 40 USD for Astra and 2, 0.10, 2.50 and 10 USD for Sol. Above 272,000 input tokens the service SHALL double input, cached input and cache-write rates and multiply output rates by 1.5 for the entire request. Fast SHALL cost twice Standard. Ultrafast SHALL cost three times Standard before 2027-03-01 00:00 Pacific and six times Standard from that instant. Missing-cost repair SHALL select the rate using the stored request timestamp. The raw requested and reported tiers SHALL be preserved.

#### Scenario: Retained Astra request after a missing catalog entry
- **WHEN** a retained unpriced Astra subscription request has 1,000 input tokens including 500 cached tokens and 100 output tokens at the default tier
- **THEN** missing-cost repair sets its estimate to 0.0082 USD exactly once

#### Scenario: Ultrafast promotion expires
- **WHEN** two short-context Ultrafast Sol requests with one million output tokens occur immediately before and at the cutoff
- **THEN** their output estimates are 30 and 60 USD respectively even if repair runs later
