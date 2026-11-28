# ElevenLabs Conversational AI Projects

This repository packages two ElevenLabs Conversational AI agent exports with setup notes, synthetic knowledge-base fixtures, and smoke-test prompts.

## Projects

| Project | Purpose | Package |
|---|---|---|
| Product Health Monitor | Routes product-health questions to feedback, support, or metrics specialists. | [Project guide](projects/product-health-monitor/README.md) |
| Project Nightingale Launch Center | Routes launch questions to technical readiness, go-to-market, or executive briefing specialists. | [Project guide](projects/project-nightingale-launch-center/README.md) |

## Quick start

1. Review the [validation report](docs/VALIDATION_REPORT.md) and the selected project guide.
2. Upload that project's `knowledge-base/` documents to the intended ElevenLabs workspace.
3. Import `agent.json` in a test workspace; reconnect each workflow node's knowledge-base attachment to the uploaded files.
4. Run the prompts in `tests/test-cases.csv` and verify answers against the expected source facts.
5. Confirm the agent cannot answer unsupported questions from model memory alone. Publish only after reviewing workspace access, recording/retention settings, and the audience for the voice agent.

## Data notice

All knowledge-base documents in this repository are synthetic examples for testing. They are not operational TaskFlow or Project Nightingale facts. Replace them with approved, current source material before using these agents for real decisions. The source exports' creator name and email metadata have been redacted in the packaged copies.

## Validation

The exports are ElevenLabs agent configuration JSON, not n8n workflow JSON. The graph references and package structure were checked locally. The sample knowledge-base documents are separate files and must be uploaded and attached in ElevenLabs; adding files here does not update a hosted agent.
