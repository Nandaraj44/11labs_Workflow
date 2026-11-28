# Validation report

## Scope and method

Reviewed both source JSON exports, parsed them with PowerShell's JSON parser, inspected the conversational prompts and workflow graphs, and checked that each edge refers to an existing node. The repository contains ElevenLabs Conversational AI agent exports; it does not contain n8n workflow definitions.

## Results

| Export | JSON | Graph nodes | Graph edges | Referenced knowledge-base files |
|---|---:|---:|---:|---|
| Product Health Monitor | Valid | 6 | 11 | `user_feedback_knowledge_base.txt`, `support_ticket_analytics_knowledge_base.txt`, `product_metrics_knowledge_base.txt` |
| Project Nightingale Launch Center | Valid | 6 | 11 | `KB_Launch_Plan.txt`, `KB_Technical_Readiness.txt`, `KB_GTM_Marketing.txt` |

For both exports, all graph edge sources and targets resolve to workflow nodes, and the graph includes start/end nodes and four agent-routing nodes. Creator name and email fields have been redacted in the repository copies; the original local export copies were moved into their respective project packages and updated in place. No API credentials were found in the fields reviewed.

## Findings to resolve before real use

1. The exports reference knowledge-base documents that were not present in the supplied repository. Synthetic fixtures with matching filenames are included for import and test practice. Upload them to ElevenLabs and reconnect the node-level attachments; the repository files do not configure the hosted knowledge base.
2. The Product Health Monitor prompt has hard-coded headline values (9,764 paying customers and $14.88M ARR). Treat these as sample prompt context until replaced with approved live values. The synthetic fixture records those same values solely to keep the demo internally consistent.
3. Project Nightingale's configured launch date is April 15, 2026, which is historical as of the package date. The included scenario is intentionally a historical pre-launch test snapshot dated April 14, 2026. Update the prompt and source documents if this project is reused for a future launch.
4. Both agents rely on knowledge-grounded answers but use a language model. Test unsupported and out-of-scope questions explicitly, and verify the hosted agent's knowledge-base attachments and source attribution before publication.
5. The exports contain platform configuration, including voice IDs, agent IDs, widget/privacy settings, and routing logic. Review these settings and the intended audience before importing or publishing. No credentials are included in the package.

## Not performed

No hosted ElevenLabs agent was changed, imported, called, or published. Validation was static against the local exports and sample documentation.
