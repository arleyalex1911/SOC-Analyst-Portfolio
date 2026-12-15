# Investigating 35 failed logins to a production admin account

**InfoSecLabs simulation · Alert #3758 · Medium severity · Splunk**

I investigated 35 failed attempts to sign in as `admin` on `PROD-CAM-425`. The lab accepted my **True Positive** verdict. The record shows repeated failures and leaves one important question open. Did anyone gain access?

## Reconstructing the event

| Evidence | Finding |
|---|---|
| Recorded time | July 10, 2026 at 03:47:18 UTC |
| Source | `10.0.70.204` |
| Destination | `10.0.70.198` · `PROD-CAM-425` |
| Account and outcome | `admin` · 35 failures |
| Additional indicator in the lab report | `203.0.113.80` |

The [authentication record](event.json) gives one timestamp for 35 failures. I could count the attempts, but I couldn't calculate their frequency or rule out a service retrying an outdated password.

## Which IP should be blocked?

I compared the raw event, the lab's reputation result and the response screen. Each pointed to a different address.

- The authentication log identified `10.0.70.204` as the source. I would check which device held that address at the event time and whether it ran an authorized task.
- The lab flagged `203.0.113.80` for previous brute-force reports. I found no record linking that address to the July login failures.
- The blocking option displayed `10.0.70.198`, the destination. Blocking it could disrupt the asset receiving the attempts.

I also reviewed a December SSO failure for `m.vance` and endpoint alerts on `WS-FIN-04`. I excluded them from the July incident timeline because I couldn't establish a shared account, host or session.

## ATT&CK assessment

The lab assigned [T1078 — Valid Accounts](https://attack.mitre.org/techniques/T1078/). The supplied event doesn't establish that anyone obtained or abused valid credentials. I treated [T1110 — Brute Force](https://attack.mitre.org/techniques/T1110/) as a hypothesis based on the repeated failures against one account. Individual event times and subsequent login outcomes would help test it.

## Response review

I recommended escalation. The lab awarded **70/100**, with full credit for the verdict (40/40) and critical artifacts (30/30). I missed both expected response actions (0/30), blocking the offending IP and resetting the admin credentials. The report doesn't specify which address the grader intended to block.

### Revised response plan

1. Review authentication logs around the alert for successful logins, other targeted accounts and the timing of retries.
2. Verify source ownership and the firewall target. If the attempts are unauthorized, restrict the verified source and confirm that the failures stop.
3. Coordinate an admin credential reset with the asset owner, update dependent services and review active sessions.
4. Confirm legitimate access still works and document any evidence of successful unauthorized access for escalation.

## What I learned

I focused on whether the login succeeded and left the containment decision unresolved. In future investigations, I would document the proposed action, its exact target and the evidence needed to proceed, even while the question of compromise remains open.

---

Based on the InfoSecLabs evaluation report generated December 14, 2026, and the investigation screenshots. All telemetry is simulated. The revised actions are recommendations.
