## ADDED Requirements

### Requirement: GPT-6.2 subscription cost estimates

The service SHALL provide offline Standard and Fast token prices for GPT-6.2 Astra and Sol. Standard short-context input, cached input, 30-minute cache write and output prices per million tokens SHALL be 8, 0.40, 10 and 40 USD for Astra and 2, 0.10, 2.50 and 10 USD for Sol. Above 272,000 input tokens the service SHALL double input, cached input and cache-write rates and multiply output rates by 1.5 for the entire request. Fast SHALL cost twice Standard. Ultrafast SHALL cost three times Standard before 2027-03-01 00:00 Pacific and six times Standard from that instant. Missing-cost repair SHALL select the rate using the stored request timestamp. The raw requested and reported tiers SHALL be preserved.

#### Scenario: Retained Astra request after a missing catalog entry
- **WHEN** a retained unpriced Astra subscription request has 1,000 input tokens including 500 cached tokens and 100 output tokens at the default tier
- **THEN** missing-cost repair sets its estimate to 0.0082 USD exactly once

#### Scenario: Ultrafast promotion expires
- **WHEN** two short-context Ultrafast Sol requests with one million output tokens occur immediately before and at the cutoff
- **THEN** their output estimates are 30 and 60 USD respectively even if repair runs later
