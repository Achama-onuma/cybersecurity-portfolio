# SOC Investigation: Authentication Log Analysis Using Splunk

## 1. Project Overview

This project demonstrates a practical Security Operations Centre (SOC) investigation using Splunk Cloud Platform.

The investigation focuses on analysing authentication logs, identifying suspicious login patterns, investigating repeated authentication failures and assessing potential account compromise indicators.

The exercise uses a synthetic dataset containing 20 authentication events.

## 2. Scenario

A fictional fintech environment records unusual authentication activity involving multiple employee accounts.

The objective is to investigate the authentication records, identify unusual patterns, document evidence and recommend proportionate security response actions.

## 3. Dataset

**File:** `data/authentication_events.csv`

The dataset contains:

| Field | Description |
|---|---|
| timestamp | Time of authentication event |
| username | Account involved |
| src_ip | Source IP address |
| geo_label | Geographical label |
| event_result | Authentication outcome |
| reason | Authentication reason |
| host | Destination system |

All records are synthetic and intended for educational purposes.

## 4. Tools and Technologies

- Splunk Cloud Platform
- Search Processing Language (SPL)
- CSV authentication logs
- GitHub

## 5. Investigation Objectives

- Analyse successful and failed authentication events.
- Identify accounts experiencing repeated login failures.
- Investigate source IP addresses associated with suspicious activity.
- Review authentication timelines.
- Examine available MFA-related events.
- Distinguish observed facts from assumptions.
- Develop evidence-based investigation recommendations.

## 6. Investigation Workflow

### Step 1: Authentication Event Analysis

Used SPL to count successful and failed authentication events.

**Result:** 12 failed events and 8 successful events.

### Step 2: Failed Login Analysis

Grouped failed authentication attempts by username.

**Findings:**
- `admin.ops`: 5 failed attempts.
- `j.ade`: 4 failed attempts.
- `s.bello`: 3 failed attempts.

### Step 3: Source IP Investigation

Investigated source IP addresses associated with repeated failed authentication attempts.

The five failed attempts against `admin.ops` originated from the same source IP and targeted the same host.

### Step 4: Authentication Timeline Analysis

Reviewed chronological activity for `j.ade`.

Four failed login attempts were followed by a successful login from the same source IP.

### Step 5: MFA Review

Identified an MFA approval event associated with `j.ade`.

MFA approval alone does not establish that authentication was legitimate.

### Step 6: Security Assessment

Evaluated the evidence and identified accounts requiring further investigation.

## 7. Key Findings

| Account | Failed attempts | Observation |
|---|---:|---|
| `admin.ops` | 5 | Repeated failures from the same source IP against the same host |
| `j.ade` | 4 | Failed attempts followed by successful authentication and recorded MFA approval |
| `s.bello` | 3 | Repeated invalid-password failures |

These findings indicate suspicious authentication patterns but do not confirm account compromise.

## 8. Skills Demonstrated

- Splunk Cloud navigation and data ingestion.
- SPL query writing.
- Authentication log analysis.
- Source IP investigation.
- Event timeline analysis.
- MFA event review.
- Security alert triage.
- Incident documentation.
- Evidence-based recommendations.

## 9. Project Files

- [Authentication Dataset](data/authentication_events.csv)
- [SPL Queries](spl/queries.spl)
- [Incident Investigation Report](report/incident_report.md)

## 10. Investigation Limitations

This exercise uses synthetic authentication records.

The available evidence does not establish whether any account was compromised, whether the source IP addresses were malicious or whether the MFA approval was legitimate.

The example IP addresses are documentation-only addresses and must not be treated as real threat indicators.

## 11. Conclusion

This project provided practical experience investigating authentication anomalies using Splunk Cloud Platform.

It demonstrates how a SOC analyst can identify suspicious login patterns, investigate relevant evidence, assess potential risks and document findings before recommending response actions.

**Project classification:** Educational SOC lab using synthetic data.
