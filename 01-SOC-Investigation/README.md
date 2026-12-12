# SOC Investigation: Suspicious Authentication Activity

## Scenario

A fictional fintech employee account appears to experience repeated failed authentication attempts followed by a successful login from an unfamiliar source address. Your task is to review the synthetic authentication records, identify suspicious patterns, document the evidence, and recommend proportionate response actions.

**Dataset:** `data/authentication_events.csv`  
**Queries:** `spl/queries.spl`  
**Report:** `report/incident_report.md`

## Learning objectives

- Parse and filter authentication events.
- Identify repeated failures and successful logins following failures.
- Establish a basic event timeline.
- Distinguish observed facts from hypotheses.
- Recommend containment, investigation, and recovery steps.

## Tools

- Splunk Enterprise or Splunk Free (where available)
- CSV dataset supplied in `data/`
- SPL queries supplied in `spl/queries.spl`

## Import into Splunk

1. Open Splunk and choose **Add Data**.
2. Select **Upload** and choose `data/authentication_events.csv`.
3. Set the source type to CSV (or configure field extraction if prompted).
4. Give the data a dedicated index, for example `portfolio_auth`.
5. Run the searches in `spl/queries.spl`, replacing the index name if you chose a different one.

If you do not have Splunk installed, review the dataset and queries as a written exercise. Do not claim that you executed searches in Splunk unless you actually did.

## Key investigation questions

1. Which accounts have the most failed logins?
2. Which source IPs generated repeated failures?
3. Did any account have a successful login after repeated failures?
4. What additional evidence would you request before declaring an account compromised?
5. What immediate actions would be proportionate?

## Evidence-handling note

The supplied records are synthetic. Preserve the original CSV unchanged and record any transformations separately. The IP addresses are documentation-only example addresses and do not identify real users.

## Suggested screenshots

After running the queries in your own Splunk lab, capture:
- Overall event count and event types.
- Failed logins grouped by source IP and username.
- The event timeline for the account highlighted in your report.

Only include screenshots from searches you actually ran.
