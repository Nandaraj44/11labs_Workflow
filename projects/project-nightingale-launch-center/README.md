# Project Nightingale Launch Center

An English voice assistant for stakeholders tracking a mobile app launch. The graph contains a greeter/router and three specialist branches: technical readiness, go-to-market/marketing, and executive briefing. Specialists are instructed to answer from attached knowledge-base documents and stay within their assigned domain.

## Package files

- `agent.json` — ElevenLabs agent export; creator name/email metadata has been redacted.
- `knowledge-base/KB_Launch_Plan.txt` — synthetic launch overview, milestones, decision gates, and goals.
- `knowledge-base/KB_Technical_Readiness.txt` — synthetic engineering, QA, deployment, and rollback details.
- `knowledge-base/KB_GTM_Marketing.txt` — synthetic campaign plan, approved messaging, and channel budget.
- `tests/test-cases.csv` — specialist routing, fact-grounding, privacy, and unsupported-question cases.

## Setup

1. Upload the three text files in `knowledge-base/` to the intended ElevenLabs workspace.
2. Import `agent.json` into a draft/test agent.
3. Rebind the Technical Readiness, GTM & Marketing, and Executive Briefing workflow node knowledge-base attachments to the uploaded files. Existing attachment IDs may point to a different workspace.
4. This is a historical scenario: the configured launch date is April 15, 2026. The fixtures describe an April 14, 2026 pre-launch snapshot. Update the prompt, launch date, dates, milestones, metrics, and source material before reusing for a future launch.
5. Run the test prompts and verify that technical, marketing, and executive questions route to the correct specialist.

## Scenario and data

Every included business metric, status, campaign, budget, and risk is synthetic and exists only for agent testing. No live launch data or integrations are included. The test facts must not be presented as actual Project Nightingale status.

## Known limitations

- The launch date in the source prompt is in the past as of November 2026. Do not use this package as a current status source.
- The prompt says specialists must use the knowledge base, but the test documents have to be uploaded and attached manually in the target workspace.
- The executive specialist is allowed to disclose budget when asked. Confirm the intended audience and that disclosure policy before production use.
- The workflow includes routing logic only; no Jira, deployment, marketing, or analytics source connector is present in this export.
