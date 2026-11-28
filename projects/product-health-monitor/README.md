# Product Health Monitor

An English voice assistant for product managers and stakeholders. Its workflow has a greeter/router and three specialist branches: user feedback, support operations, and product metrics. The workflow prompt instructs specialists to answer from their assigned knowledge base, keep responses concise, avoid personal user data, and redirect out-of-scope questions.

## Package files

- `agent.json` — ElevenLabs agent export; creator name/email metadata has been redacted.
- `knowledge-base/user_feedback_knowledge_base.txt` — synthetic survey and review snapshot.
- `knowledge-base/support_ticket_analytics_knowledge_base.txt` — synthetic support volume, SLA, and account-risk snapshot.
- `knowledge-base/product_metrics_knowledge_base.txt` — synthetic usage, conversion, retention, and ARR snapshot.
- `tests/test-cases.csv` — prompts, expected answer anchors, and source document.

## Setup

1. Upload the three text files in `knowledge-base/` to the destination ElevenLabs workspace.
2. Import `agent.json` into a draft/test agent.
3. In the Feedback Analyst, Support Analyst, and Metrics Analyst workflow nodes, attach the matching file by name. The exported identifiers may refer to the source workspace and should be rebound after import.
4. Review the hard-coded global context in `agent.json`. Replace the customer count and ARR with approved current facts, and align them with the knowledge-base snapshot.
5. Run all cases in `tests/test-cases.csv`, including the unsupported-data case.

## Fixture snapshot

All fixture facts are synthetic and dated November 27, 2026. They exist only to test retrieval and answer grounding. They must not be represented as actual TaskFlow customer, revenue, support, or survey data.

## Known limitations

- The root prompt currently states 9,764 paying customers and $14.88M ARR directly. This context can influence an answer even if a knowledge-base attachment is missing; update it before real use.
- The prompt mentions specialist handoffs, while the actual graph routes by intent. Confirm unsupported and ambiguous intents in a draft agent.
- This package provides fixtures, not a live analytics integration or real-time data sync.
