# Arley Alexandre · SOC Analyst Portfolio

I use simulated alerts to practice a part of security operations I find especially important. Before recommending containment, I want to know which system initiated the activity and what could go offline if the team acts on the alert.

## [35 failed admin logins · Which IP would you block?](SOC-Investigations/01-Brute-Force-Investigation/)

*InfoSecLabs simulation · Splunk · Authentication triage*

The response console suggested blocking a device that had just received 35 failed login attempts. I compared the proposed rule with the original event and found that the source and destination were different internal hosts. Blocking the destination could interrupt legitimate access to the very system the team wanted to protect.

[Read the investigation and compare the screenshots](SOC-Investigations/01-Brute-Force-Investigation/) · [Inspect the raw event](SOC-Investigations/01-Brute-Force-Investigation/event.json)

### Why I recommended escalation

Two questions remained open. Which device held the source IP at the time? Did any login succeed? The case study explains why I kept a separate password-spray alert out of the timeline and what evidence would make me reconsider the verdict.

## Related work

My [threat intelligence portfolio](https://github.com/arleyalex1911/strategic-cti-portfolio) looks at how to assess conflicting reports. My [healthcare capstone](https://github.com/arleyalex1911/zero-trust-healthcare-security) explores how network design can limit the impact of a compromised workstation.

*Independent lab work using simulated data. AI assisted with the investigation, drafting and editing.*
