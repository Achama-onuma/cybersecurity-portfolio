# Risk Assessment Methodology

## 1. Scope

This assessment considers a fictional digital payments company with a customer-facing web application, cloud-hosted services, employee identities, customer records, and third-party technology providers.

The exercise focuses on confidentiality, integrity, and availability risks. It does not assess a real organisation.

## 2. Risk model

Risk score = Likelihood × Impact.

### Likelihood scale

| Score | Description |
|---|---|
| 1 – Rare | Unlikely under the stated scenario |
| 2 – Unlikely | Could occur, but not expected frequently |
| 3 – Possible | Plausible and may occur |
| 4 – Likely | Expected to occur in relevant conditions |
| 5 – Almost certain | Expected to occur frequently or imminently |

### Impact scale

| Score | Description |
|---|---|
| 1 – Insignificant | Minimal operational or information impact |
| 2 – Minor | Limited disruption or small-scale impact |
| 3 – Moderate | Noticeable disruption, remediation, or customer impact |
| 4 – Major | Significant disruption, sensitive data exposure, or material loss |
| 5 – Severe | Critical service interruption, extensive exposure, or major business harm |

### Illustrative risk bands

- 1–4: Low
- 5–9: Moderate
- 10–16: High
- 17–25: Critical

These thresholds are chosen for this learning exercise only. A real organisation should define and approve its own risk appetite and scoring criteria.


### Residual risk assessment

Residual risk is the level of risk remaining after proposed controls have been implemented and their effectiveness has been assessed.

Residual likelihood and impact should be reassessed using the same 1–5 scales defined above.

Residual risk score = Residual Likelihood × Residual Impact.

The same illustrative risk bands apply:

- 1–4: Low
- 5–9: Moderate
- 10–16: High
- 17–25: Critical

Residual scores should not be assumed or reduced simply because a control has been proposed. They should be updated only when implementation and effectiveness are supported by appropriate evidence.

If controls have not yet been implemented or tested, residual risk should remain unassessed.


## 3. Treatment options

- **Mitigate:** Introduce or improve controls to reduce likelihood and/or impact.
- **Avoid:** Stop the activity creating the risk.
- **Transfer/share:** Allocate part of the financial or operational impact through an appropriate third-party arrangement; accountability may remain.
- **Accept:** Formally accept the residual risk through an authorised risk owner and review process.

## 4. Assumptions

The fictional organisation:
- Uses cloud-hosted infrastructure.
- Processes customer identity and transaction information.
- Relies on employee and administrator accounts.
- Integrates with external service providers.
- Has not supplied independent audit evidence or control test results.

The likelihood and impact scores are illustrative assumptions, not measured probabilities.

## 5. Governance and review

A real assessment should identify:
- Risk owner and accountable approver.
- Evidence supporting each rating.
- Existing controls and their operating effectiveness.
- Target completion dates and accountable action owners.
- Residual risk after treatment.
- Formal acceptance and review dates.

Review the register after material changes, significant incidents, supplier changes, or at a defined periodic interval.

## 6. Limitations

This is a sample register for learning. It is not legal advice, a formal audit, a full enterprise risk assessment, a Statement of Applicability, or evidence of ISO/IEC 27001 certification.

### Control implementation and effectiveness

Each proposed control should be tracked through the following stages:

1. Proposed – The control has been recommended but not implemented.
2. Implemented – The control has been deployed or put into operation.
3. Tested – Evidence has been collected to assess whether the control operates as intended.
4. Effective – Testing supports the conclusion that the control is operating effectively.
5. Needs improvement – Testing identifies weaknesses that require remediation.

Evidence may include access review records, MFA configuration reports, backup restoration results, vulnerability scan reports, security monitoring records, and documented approval records.

A control should not be classified as effective based on its existence alone. Its operation must be supported by appropriate evidence.
