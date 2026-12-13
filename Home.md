# SelPop — Selection Action Bar Wiki

Welcome to the documentation Wiki for **SelPop**, a lightweight, user-scriptable Manifest V3 Chrome extension (built with **TypeScript**, **esbuild**, and **js-yaml**) that displays a fast, isolated Shadow DOM action bar whenever you highlight text on any webpage.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — inspired by Omapop, combining deterministic local decoders/converters with declarative CSP-safe transforms and optional BYOK LLM prompts.

> **Branch note:** The full extension implementation lives on the `main` branch of this repository (while `master` holds the initial `README.md`).

## Quick Navigation

- **[Setup and Build](Setup-and-Build)** — Prerequisites, `main` branch checkout, TypeScript/Vitest/esbuild commands, and loading unpacked in Chrome
- **[Architecture](Architecture)** — Content script Shadow DOM bar, local decoders/detectors, declarative pipeline engine, MV3 service worker, and Mermaid diagram
- **[Usage and FAQ](Usage-and-FAQ)** — Built-in pattern decoders, custom URL/pipeline/BYOK actions, YAML/JSON import-export, site muting, and permissions

- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — CSP-safe declarative pipelines without eval, smart local pattern detectors, and BYOK key isolation

## What Was Explored Here

- Smart pattern detection (`src/core/detectors.ts`, `decoders.ts`) for JWTs, Base64/Base64URL, URL encoding, Unix timestamps, timezones, units, JSON, and ticket IDs
- Building a **MV3 CSP-safe** declarative transform pipeline (`src/core/pipeline.ts`) with zero `eval`
- Isolating optional BYOK LLM calls (OpenAI, Anthropic, Ollama, OpenAI-compatible) in the background worker while keeping API keys stripped on config export