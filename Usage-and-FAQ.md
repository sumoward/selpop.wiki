# Usage and FAQ

## Built-In Smart Actions

Highlight text on any webpage to trigger matching actions automatically:
- **JWT:** Decode header, payload, and `iat` / `nbf` / `exp` timestamps
- **Base64 / Base64URL & URL encoding:** Decode inline with one click
- **Unix Timestamps & Timezones:** Convert seconds/ms timestamps and phrases like `3:30 PM EST` or `14:00 UTC` across IANA timezones
- **Units:** Convert length, weight, temperature, data sizes, and speed
- **JSON & Text Stats:** Prettify JSON and count words, characters, lines, and bytes
- **Tickets & URLs:** Open ticket IDs (e.g. `PROJ-123`) in Jira/Linear or search with custom URL templates (`{{encoded}}`, `{{text}}`, `{{$1}}`)

## Custom Actions, Import/Export & Site Muting

- Open **Options** to add, edit, reorder, toggle, and live-test custom URL templates, declarative **Transform Pipelines**, or **BYOK LLM** prompts.
- Export and import configurations as **JSON or YAML** (API keys are automatically stripped on export).
- Use the toolbar popup or Options page to manage **site allowlists/blocklists** (e.g. `docs.google.com`, `*.figma.com`).

## Permissions & Privacy

- **Permissions:** `storage`, `activeTab`, and `http://*/*` / `https://*/*` so the selection bar can run on web pages you highlight text on.
- **Zero eval & local-first:** Declarative transforms execute without `eval`; local decoders run completely in-page; BYOK LLM prompts are sent from the background service worker only to the endpoint you configure.