# Architecture

SelPop separates pure pattern detection, local decoding, and CSP-safe transform pipelines under `src/core/` from the Shadow DOM selection bar (`src/content/bar.ts`) and the MV3 service worker (`src/background/index.ts`).

## Selection & Action Flow

```mermaid
flowchart TD
    SEL["Text Selection on http(s):// Page"] --> CS["src/content/index.ts"]
    CS --> DET["src/core/detectors.ts + matcher.ts"]
    DET -->|Matched actions| BAR["src/content/bar.ts (Isolated Shadow DOM Bar)"]
    BAR -->|Decode / Convert| DEC["src/core/decoders.ts (JWT, Base64, Timestamps, Timezones, Units, JSON)"]
    BAR -->|Transform Pipeline| PIPE["src/core/pipeline.ts (CSP-Safe Steps, No eval)"]
    BAR -->|Open URL Template| TAB["New Tab / URL Action"]
    BAR -->|BYOK LLM Prompt| BG["src/background/index.ts (MV3 Service Worker)"]
    UI["Popup & Options (src/popup/, src/options/)"] <--> STORE["src/storage.ts + configCodec.ts (JSON / YAML)"]
```

## Directory Breakdown (`main` branch)

| Path | Responsibility |
| --- | --- |
| `manifest.json` (built via `scripts/build.mjs`) | MV3 manifest (`v1.0.0`, `storage`, `activeTab`, `http://*/*` & `https://*/*` content script) |
| `src/content/index.ts`, `bar.ts` | Selection listener, viewport positioning, theme-aware (`auto` / `light` / `dark`) Shadow DOM bar, and `Escape` / scroll / click-outside dismissal |
| `src/core/detectors.ts`, `matcher.ts`, `decoders.ts` | Smart pattern detection and local decoders for JWTs, Base64/Base64URL, URL strings, Unix timestamps, IANA timezones, units, JSON, and word/byte counts |
| `src/core/pipeline.ts`, `defaults.ts` | Built-in default actions and declarative CSP-safe transform pipelines (`trim`, `slugify`, `base64_decode`, `json_extract`, `regex_replace`, `template`, etc.) |
| `src/core/configCodec.ts` | JSON & YAML (`js-yaml`) configuration import/export with API keys stripped on export |
| `src/background/index.ts` | MV3 service worker handling BYOK LLM requests (OpenAI, Anthropic, Ollama, OpenAI-compatible) |
| `src/popup/`, `src/options/` | Site allowlist/blocklist popup and Options editor to create, reorder, toggle, and live-test custom actions |
| `src/storage.ts`, `types.ts` | `chrome.storage` wrapper and TypeScript schemas |
| `tests/` (`configCodec`, `decoders`, `detectors`, `matcher`, `pipeline`) | Vitest unit test suites |