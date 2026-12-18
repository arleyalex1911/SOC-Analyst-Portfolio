# Arley Alexandre · SOC Analyst Portfolio

I investigate simulated security alerts, trace activity across logs and document what a response team needs to know before taking action.

**[Read the case study](SOC-Investigations/01-Brute-Force-Investigation/)** · [Inspect the raw event](SOC-Investigations/01-Brute-Force-Investigation/event.json) · [Strategic threat intelligence portfolio](https://github.com/arleyalex1911/strategic-cti-portfolio)

## Featured investigation · 35 failed admin logins

*InfoSecLabs simulation · Splunk · Medium severity · True positive*

**Which IP should the team block?** The response console suggested blocking `10.0.70.198`. I checked the underlying event and found that address belonged to the targeted device, `PROD-CAM-425`. Blocking it could interrupt legitimate access while leaving the source free to target other systems.

![InfoSecLabs Splunk event showing 35 failed admin logins from 10.0.70.204 to 10.0.70.198](SOC-Investigations/01-Brute-Force-Investigation/splunk-alert-3758.png)

*The two fields that changed my recommendation were `src_ip` (10.0.70.204) and `dst_ip` (10.0.70.198).*

## How I reached my verdict

| Skill | Evidence and judgment |
| --- | --- |
| SIEM investigation | I searched by account and IP, then compared timestamps and hostnames. I excluded a later SSO failure involving a different account from the incident timeline. |
| Threat intelligence | I checked a third IP flagged for brute force. Its reputation warranted investigation, but the supplied logs provided no link to the 35 failures. |
| MITRE ATT&CK analysis | I assessed Brute Force (T1110) as a possible explanation. The event contains one timestamp for all 35 attempts, so the rate of attempts and any successful access remain unknown. |
| Incident response | I recommended escalation and documented how to validate the source, coordinate a credential reset and verify that legitimate access still works. |

**Open question for the next analyst** — Did the source run a scheduled service with stale credentials? I would compare individual login times with the service schedule and check for successful sessions before closing the case.

[Review the containment and recovery plan →](SOC-Investigations/01-Brute-Force-Investigation/#recommended-containment-and-recovery)
