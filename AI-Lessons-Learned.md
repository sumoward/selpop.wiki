# AI & Agent Lessons Learned (SelPop)

This page records what we learned about working with AI and autonomous coding agents while building **SelPop** (`sumoward/selpop`).

## How AI & Agents Interacted with MV3 CSP Constraints & Pattern Detectors

- **MV3 CSP bans `eval` — declarative pipelines are safer and cleaner:** Building `src/core/pipeline.ts` as a composable, CSP-safe transform engine instead of evaluating arbitrary user JS made user-scriptable actions both Manifest V3 compliant and easy to unit test.
- **Deterministic local decoders first, BYOK LLM second:** Implementing instant offline detectors/decoders (`detectors.ts`, `decoders.ts`) for JWTs, Base64/Base64URL, URL encoding, Unix timestamps, timezones, units, JSON, and ticket IDs kept common tasks zero-latency and zero-cost while reserving optional LLM calls for open-ended transforms.
- **Key isolation on export:** Keeping BYOK API keys confined to the MV3 background worker and stripping them automatically during YAML/JSON config export prevented accidental credential leaks.

## Verification Boundaries

- **Vitest core suite vs. live webpage selection quirks:** Pattern detection, decoding, and pipeline transforms run deterministically in Vitest, while Shadow DOM bar positioning near viewport edges and selection behavior inside complex editors require real Chrome testing.

## Practical Takeaways

- **Design around MV3 CSP from the start:** A small declarative step language is far easier for both users and agents to debug than dynamic code execution.
- **Strip secrets automatically on config export:** Treat shareable YAML/JSON configs as public by default.
- **Combine deterministic parsers with optional LLMs:** Use fast local code for structured formats (JWT, JSON, timestamps) and reserve LLM latency for genuinely fuzzy text tasks.
