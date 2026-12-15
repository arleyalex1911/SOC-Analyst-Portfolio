# SOC Analyst Portfolio

**Arley Alexandre**

I use simulated security alerts to practice tracing events across logs, evaluating competing explanations and choosing a response. Each case separates what the evidence shows from what I would investigate next.

## Investigations

### [01 · Investigating 35 failed admin logins](SOC-Investigations/01-Brute-Force-Investigation/)

Which IP should a responder block when the authentication log, reputation feed and response console point to three different addresses? I traced the source and destination in a simulated Splunk event and reviewed the containment decisions against the InfoSecLabs playbook.

[Read the investigation](SOC-Investigations/01-Brute-Force-Investigation/) · [Inspect the raw event](SOC-Investigations/01-Brute-Force-Investigation/event.json)
