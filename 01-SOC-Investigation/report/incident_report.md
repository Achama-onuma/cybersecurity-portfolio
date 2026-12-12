# Incident Investigation Report – Suspicious Authentication Activity

**Project type:** Synthetic SOC investigation  
**Environment:** Fictional fintech / simulated VPN and admin console logs  
**Investigation date:** 18 November 2026 (dataset timestamps in UTC)  
**Analyst:** Glory Onuma  
**Status:** Training exercise – no real incident

## 1. Executive summary

Review of the synthetic authentication dataset identified two patterns requiring investigation:

- `j.ade` recorded four failed password attempts from `198.51.100.24`, followed by a successful authentication and an MFA-approved event from the same source.
- `admin.ops` recorded five failed password attempts against `admin-console-02` from `192.0.2.90`, with no successful authentication in the supplied records.

These records warrant triage but do not prove compromise or malicious intent. The dataset lacks device identity, MFA challenge details, endpoint telemetry, user confirmation, and corroborating session activity.

## 2. Scope and method

The review covers 20 synthetic authentication events from a fictional VPN gateway and administrative console. Events are grouped by username, source IP, result, and time. SPL queries are supplied in `spl/queries.spl`.

If you have not executed the queries in Splunk, describe them as prepared queries, not completed Splunk searches.

## 3. Key observations

### Observation A – Account j.ade

- Four failed password attempts occurred between 08:01:12Z and 08:02:41Z.
- Successful authentication was recorded at 08:04:10Z.
- An MFA-approved event was recorded at 08:07:22Z.
- Subsequent session refresh and logout events were recorded.

**Assessment:** Repeated failures followed by a successful authentication may indicate user error, password spraying, or attempted account takeover. The supplied logs cannot distinguish these possibilities. The MFA event is recorded as approved, but does not establish how approval occurred or whether it was legitimate.

### Observation B – Account admin.ops

- Five failed password attempts occurred between 09:10:00Z and 09:11:31Z.
- All attempts targeted `admin-console-02`.
- No successful login for this account appears in the supplied dataset.

**Assessment:** Repeated failed attempts against an administrative account warrant review. The records do not establish whether the activity was malicious, automated, or an authorised user error.

## 4. Severity and confidence

**Suggested triage priority:** Medium, pending validation.

Repeated failures and a subsequent success for one account, together with repeated failures against an administrative account, justify prompt review. Severity should be revised using business context, asset criticality, identity telemetry, and corroborating evidence.

**Confidence:** High that the patterns appear in this synthetic dataset; low confidence about intent or compromise.

## 5. Recommended response

1. Validate events against identity provider and VPN logs.
2. Confirm with the account owner whether the login activity was expected.
3. Review MFA method, challenge details, device identity, session creation, and conditional-access results.
4. Check endpoint and email telemetry for suspicious activity around the same period.
5. For `admin.ops`, verify whether the source address and attempts correspond to approved administrative activity.
6. If compromise is corroborated, follow the organisation's incident-response process: revoke active sessions, reset credentials, review MFA factors, and preserve evidence.
7. Consider rate limiting, account lockout, or adaptive authentication controls while accounting for denial-of-service risks from lockout abuse.

## 6. Additional evidence required

- Identity provider sign-in records and MFA audit events.
- Device identifiers, user agent, and endpoint detection alerts.
- VPN session details and geolocation source/accuracy.
- User confirmation and approved access schedule.
- Relevant email, DNS, firewall, and application audit logs.
- Authentication policy and account privilege information.

## 7. Limitations

This is a small, deliberately constructed dataset. IP addresses use documentation-only ranges. Location labels are synthetic and should not be treated as reliable geolocation. There is no evidence of a real attack, real account, or real organisation.

## 8. Conclusion

The exercise demonstrates a structured approach to reviewing authentication events, identifying patterns that merit triage, documenting uncertainty, and recommending evidence-led next steps. It does not establish that either account was compromised.
