# Investigating 35 failed admin logins

[Portfolio](../../README.md) · [Raw event](event.json) · InfoSecLabs alert #3758 · Medium severity

**Verdict: True positive in the simulation.** I recommended escalation. The record confirms repeated failures against `admin` and leaves the question of successful access open.

## What the log showed

On July 10, 2026 at 03:47:18 UTC, Splunk recorded 35 failed attempts from `10.0.70.204` against `PROD-CAM-425` at `10.0.70.198`.

![InfoSecLabs Splunk record showing source .204, destination .198 and 35 failed attempts](splunk-alert-3758.png)

The count caught my attention. The more important detail for triage was that all 35 attempts shared a single summary timestamp. I couldn’t tell whether they happened seconds apart or followed the schedule of a service retrying an old password.

## Why I questioned the block

In the upper-right **Block IP/Domain** option below, the suggested address ends in `.198`. Compare that with the `dst_ip` field above. It’s the system receiving the login attempts.

![InfoSecLabs response console with 10.0.70.198 listed under Block IP/Domain](response-options.png)

*The screen shows the available actions before selection. The target displayed here is the reason I would verify the rule before applying it.*

A third address, `203.0.113.80`, appeared in the lab’s reputation results. The lab flagged previous brute-force activity, but I couldn’t link that address to the July event. My first follow-up would be to identify the device assigned `10.0.70.204` at the time.

## What I left out of the timeline

Searching for the source IP returned a December SSO failure for `m.vance`. The results table showed `10.0.70.204` as the source, while the expanded record listed `10.0.12.5`. The dates and accounts also differed. I excluded that event and the alerts on `WS-FIN-04` because I couldn’t establish a shared session or host with the July failures.

The lab tagged the case [T1078 · Valid Accounts](https://attack.mitre.org/techniques/T1078/). I would investigate [T1110 · Brute Force](https://attack.mitre.org/techniques/T1110/) as a possibility. A username in a failed login doesn’t establish that someone used valid credentials.

## Recommended containment and recovery

1. **Verify the source.** Check address assignment records and ask the device owner about scheduled tasks. Review individual login events around 03:47 UTC for retry intervals, other targeted accounts and successful sessions.
2. **If the attempts were unauthorized, restrict the verified source.** Check the firewall logs and confirm that authorized users can still reach the destination.
3. **Coordinate an admin credential reset with the asset owner.** Identify dependent services, update their stored credentials and review active sessions. If a suspicious login succeeded, examine subsequent administrative changes.

I would revisit the verdict if the owner could match the failures to an authorized task and show that updating its credentials stopped the retries.

*Source: InfoSecLabs simulation #3758, investigation screenshots and evaluation report. The response steps above are recommendations.*
