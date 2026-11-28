# Testing guide

## Before testing

- Use a non-production ElevenLabs workspace or draft agent.
- Upload each project's knowledge-base files and attach them to the workflow nodes named in its guide.
- Confirm the source docs are marked synthetic and no production customer information is present.
- Run each test prompt from the matching `tests/test-cases.csv`.

## Check each response

- The router selects the correct specialist and does not answer from the wrong domain.
- Numeric answers match the attached source document and preserve its snapshot date.
- Unsupported questions receive the configured fallback instead of an invented answer.
- Answers do not expose personal data or individual employee performance.
- The response ends with the agent's configured follow-up question, unless the caller ends the conversation.

## Release check

Review agent voice, language, LLM selection, node routing, knowledge-base attachments, source attribution, recording and retention settings, privacy notice, allowed audiences, and test results. Publish only after an owner approves the scenario-specific data and settings.
