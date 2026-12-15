# Investigating 35 failed logins to a production admin account

**InfoSecLabs simulation · Alert #3758 · Medium severity · Splunk**

**Verdict · True positive**  
**Impact · No successful access confirmed in the supplied evidence**

I traced 35 failed `admin` logins to `10.0.70.204` and identified a containment risk. The response console listed the destination, `PROD-CAM-425`, as the IP to block. Applying that rule could disrupt the production asset while leaving the source free to attempt logins elsewhere. I recommended escalation to verify the source and assess account exposure.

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

## Recommended containment and recovery

| Priority | Action | How to verify |
|---|---|---|
| Confirm scope | Review authentication events around 03:47 UTC for successful sessions, retry intervals and other accounts targeted by the same source. | Record the first and last attempts and investigate any subsequent success. |
| Contain the source | Confirm which device held `10.0.70.204` at the time. If the activity was unauthorized, block the verified source at the appropriate network control. | Check firewall logs for denied attempts and confirm authorized users can still reach `PROD-CAM-425`. |
| Secure the account | Coordinate an `admin` credential reset with the asset owner, update dependent services and revoke suspicious sessions. | Verify authorized access and check for recurring failures from services using stale credentials. |

## Escalation and closure

I recommended Tier 3 review because the record left two questions open. Was the source authorized to access the asset? Did any attempt succeed? A successful session linked to the activity would warrant a review of subsequent administrative changes. If the owner identifies a scheduled service using expired credentials, verify that correcting its configuration stops the retries and reassess the verdict.

---

Source material includes the InfoSecLabs report for alert #3758 and simulation screenshots. All telemetry is simulated.
