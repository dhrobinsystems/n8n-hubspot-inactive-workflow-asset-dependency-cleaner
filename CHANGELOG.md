# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.0] - 2026-12-01

### Added
- Initial n8n workflow (`workflow.json`) with scheduled and webhook triggers, config normalization, paginated HubSpot retrieval with retry and backoff, dependency mapping for forms, lists, and outbound webhooks, decommission checklist generation, safety gates (`DRY_RUN`, `SANDBOX_MODE`, `ALLOW_LIVE_ARCHIVE`), and optional Slack/webhook report publishing.
- Full engineering documentation in `README.md`, standalone risk notice in `DISCLAIMER.md`, MIT `LICENSE` for `2026 dhRobin Systems`, environment template `.env.example`, `.gitignore`, and sanitized sample output in `examples/sample-output.md`.