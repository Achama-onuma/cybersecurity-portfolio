# SOC Incident Investigation Report

## Authentication Anomaly Investigation

**Analyst:** Glory Achama Onuma  
**Project:** SOC Investigation – Splunk  
**Environment:** Splunk Cloud Platform  
**Data source:** `authentication_events.csv`  
**Dataset type:** Synthetic authentication logs  
**Investigation status:** Completed for the available dataset; further validation required

---

## 1. Executive Summary

This investigation analysed 20 synthetic authentication events using Splunk Cloud Platform and Search Processing Language (SPL).

The analysis identified repeated failed login attempts involving three user accounts: `admin.ops`, `j.ade`, and `s.bello`.

The most notable findings were:

- `admin.ops` recorded five consecutive failed authentication attempts from one source IP address.
- `j.ade` recorded four failed attempts followed by a successful login from the same source IP. An MFA approval event was also recorded.
- `s.bello` recorded three failed authentication attempts with invalid_password reasons.

The findings indicate suspicious authentication patterns that warrant further investigation. However, the available dataset does not establish that any account was compromised.

## 2. Investigation Objectives

The objectives were to:

1. Identify failed and successful authentication events.
2. Determine which accounts experienced repeated login failures.
3. Identify the source IP addresses associated with suspicious activity.
4. Examine whether failed attempts were followed by successful authentication.
5. Review available MFA evidence.
6. Recommend appropriate investigation and response actions.

## 3. Tools and Technologies

- Splunk Cloud Platform
- Search Processing Language (SPL)
- CSV authentication event dataset
- GitHub for project documentation

## 4. Initial Findings

A total of 20 events were identified.

| Authentication result | Events |
|---|---:|
| Failed | 12 |
| Successful | 8 |
| Total | 20 |

Failed events represented 60% of the dataset, while successful events represented 40%.

These figures describe the supplied sample and should not be interpreted as the organisation's normal authentication failure rate.

## 5. Detailed Investigation Findings

### Finding 1: Repeated failures involving `admin.ops`

Five failed authentication attempts were identified for the `admin.ops` account.

Observations:

- Five failed attempts were recorded.
- All attempts originated from the same source IP.
- The same geographical label was associated with the attempts.
- The same destination host was involved: `admin-console-02`.
- The recorded failure reason was `invalid_password`.
- No successful login was observed for this account in the supplied dataset.

**Assessment:** The repeated attempts represent suspicious authentication activity. The account name suggests possible administrative significance, but its actual privileges were not verified.

**Recommended action:** Verify account privileges, investigate the source IP, confirm whether the activity was authorised, and review relevant authentication and endpoint logs.

### Finding 2: Failed attempts followed by successful authentication for `j.ade`

Four failed login attempts were followed by a successful login.

Observations:

- Four failed attempts were recorded.
- A successful login subsequently appeared.
- The successful login originated from the same source IP as the preceding failures.
- An MFA approval event was also recorded.

**Assessment:** This sequence warrants further investigation because repeated failures followed by successful authentication can indicate password guessing or another authentication-related threat.

However, the successful login and MFA approval do not independently prove that the account was compromised or that the login was legitimate.

**Recommended action:** Confirm the activity with the account owner, review MFA details, examine device and session information, and correlate the events with other available security logs.

### Finding 3: Repeated failures involving `s.bello`

Three failed authentication attempts were identified for `s.bello`.

Observations:

- Three failed attempts were recorded.
- The failure reason was `invalid_password`.
- No successful login was observed in the events reviewed.

**Assessment:** This is an authentication anomaly requiring contextual review. The available evidence is insufficient to establish malicious intent.

**Recommended action:** Check whether the account owner experienced password issues and review the source IP and surrounding authentication activity.

## 6. SPL Queries Used

### Query 1: Count authentication outcomes

```spl
index=main
| stats count by event_result
```

Purpose: Count successful and failed authentication events.

### Query 2: Count failed attempts by username

```spl
index=main event_result="failure"
| stats count as failed_attempts by username
| sort - failed_attempts
```

Purpose: Identify accounts with the highest number of failed authentication attempts.

### Query 3: Investigate failed attempts against an account

```spl
index=main username="admin.ops" event_result="failure"
| stats count by src_ip, reason
| sort - count
```

Purpose: Identify source IP addresses and failure reasons associated with the account.

### Query 4: Review account authentication timeline

```spl
index=main username="j.ade"
| sort 0 _time
| table _time username src_ip event_result reason host
```

Purpose: Review the sequence of authentication events chronologically.

### Query 5: Review MFA evidence

```spl
index=main username="j.ade"
| search reason="*MFA*"
| table timestamp username src_ip event_result reason host
```

Purpose: Identify MFA-related events in the available records.

### Query 6: Compare source IPs across accounts

```spl
index=main
| stats count by src_ip, username
| sort - count
```

Purpose: Determine whether source IP addresses were associated with multiple usernames.

## 7. Overall Risk Assessment

| Account | Observed activity | Investigation priority |
|---|---|---|
| `admin.ops` | Five failed attempts against the same host from one IP | High |
| `j.ade` | Four failures followed by success and recorded MFA approval | High |
| `s.bello` | Three failed attempts | Moderate |

These are provisional investigation priorities for this exercise, not formal incident severity ratings. The actual risk depends on account privileges, user confirmation, source reputation, device information and wider security telemetry.

## 8. Recommended Response Actions

1. Validate the activity with the relevant account owners.
2. Confirm whether `admin.ops` has privileged access.
3. Investigate the source IP addresses using approved internal security intelligence sources.
4. Review MFA logs and session activity for `j.ade`.
5. Check endpoint and VPN logs for related activity.
6. Escalate confirmed unauthorised activity according to the organisation's incident response procedures.
7. Consider containment measures only after appropriate validation and authorisation.

## 9. Investigation Limitations

This investigation used a synthetic dataset containing only 20 authentication events.

The available records did not establish:

- Whether any account was actually compromised.
- Whether the source IP addresses were malicious.
- Whether the MFA approval was legitimate.
- The actual privileges assigned to `admin.ops`.
- Whether additional endpoint, network or identity logs would change the assessment.

The IP addresses in this exercise are documentation-only example addresses and must not be treated as real threat indicators.

## 10. Conclusion

The investigation demonstrated how Splunk and SPL can be used to identify authentication anomalies, compare account activity, examine source IP addresses and review MFA-related events.

The most significant observations involved repeated failed authentication attempts against `admin.ops` and the sequence of failed attempts followed by successful authentication for `j.ade`.

The investigation highlights the importance of evidence-based triage. Suspicious activity should be investigated and validated before an incident is declared or disruptive response actions are taken.

---

**Project classification:** Educational SOC lab  
**Platform:** Splunk Cloud Platform  
**Analyst:** Glory Achama Onuma
