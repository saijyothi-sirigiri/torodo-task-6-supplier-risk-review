# Task 6: Supplier Risk Review and Tabletop Exercise
## Step 3 — Check supplier answers against evidence

Rule used: a **yes** is not proof by itself. Mark it **confirmed** only where evidence supports it, **claimed** where no supporting evidence is supplied, **wrong** where evidence contradicts it, and **no** when the supplier answered no.

### Evidence-based findings
| Supplier | Question | Supplier answer | Mark | Evidence / reason |
|---|---|---|---|---|
|Sandesh SMS|1. Second step for all staff who can reach our data|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|Sandesh SMS|2. Data is encrypted when stored|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|Sandesh SMS|3. Yearly check by an independent party|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|Sandesh SMS|4. Backups are restored as a test each year|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|Sandesh SMS|5. We are told about an incident within 24 hours|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|Sandesh SMS|6. Our data is deleted within 30 days after the contract ends|yes|**wrong**|Contract says message records are kept for 24 months after contract end, not deleted within 30 days.|
|Sandesh SMS|7. Only named people can reach our data|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|Sandesh SMS|8. Other companies that process our data are listed|no|**no**|Supplier answered no; the supplied evidence does not establish otherwise.|
|Payrekha|1. Second step for all staff who can reach our data|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|Payrekha|2. Data is encrypted when stored|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|Payrekha|3. Yearly check by an independent party|yes|**confirmed**|Independent report dated 2 September 2026 is within 12 months and reports no major findings.|
|Payrekha|4. Backups are restored as a test each year|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|Payrekha|5. We are told about an incident within 24 hours|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|Payrekha|6. Our data is deleted within 30 days after the contract ends|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|Payrekha|7. Only named people can reach our data|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|Payrekha|8. Other companies that process our data are listed|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|CamVaani|1. Second step for all staff who can reach our data|yes|**wrong**|Evidence shows six people share one login and there is no second step.|
|CamVaani|2. Data is encrypted when stored|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|CamVaani|3. Yearly check by an independent party|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|CamVaani|4. Backups are restored as a test each year|no|**confirmed**|Supplier answered no; evidence does not contradict the lack of tested restore.|
|CamVaani|5. We are told about an incident within 24 hours|no|**no**|Supplier answered no; evidence does not contradict this.|
|CamVaani|6. Our data is deleted within 30 days after the contract ends|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|CamVaani|7. Only named people can reach our data|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|CamVaani|8. Other companies that process our data are listed|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|RosterMitra|1. Second step for all staff who can reach our data|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|RosterMitra|2. Data is encrypted when stored|yes|**wrong**|Leave reasons are stored as plain text, contradicting encryption at rest.|
|RosterMitra|3. Yearly check by an independent party|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|RosterMitra|4. Backups are restored as a test each year|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|RosterMitra|5. We are told about an incident within 24 hours|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|RosterMitra|6. Our data is deleted within 30 days after the contract ends|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|RosterMitra|7. Only named people can reach our data|no|**wrong**|Supplier answered no; evidence also indicates plain-text leave reasons, but does not directly establish named-access controls.|
|RosterMitra|8. Other companies that process our data are listed|no|**no**|Supplier answered no; the supplied evidence does not establish otherwise.|
|Ghar Helpdesk|1. Second step for all staff who can reach our data|yes|**wrong**|Six people share one login and there is no second step.|
|Ghar Helpdesk|2. Data is encrypted when stored|no|**wrong**|Supplier answered no; no evidence suggests stored data is encrypted.|
|Ghar Helpdesk|3. Yearly check by an independent party|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|Ghar Helpdesk|4. Backups are restored as a test each year|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|Ghar Helpdesk|5. We are told about an incident within 24 hours|no|**no**|Supplier answered no; no evidence contradicts this.|
|Ghar Helpdesk|6. Our data is deleted within 30 days after the contract ends|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|Ghar Helpdesk|7. Only named people can reach our data|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|Ghar Helpdesk|8. Other companies that process our data are listed|no|**claimed**|Supplier answered no; evidence does not address subcontractor listing.|
|CloudKuteer|1. Second step for all staff who can reach our data|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|CloudKuteer|2. Data is encrypted when stored|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|CloudKuteer|3. Yearly check by an independent party|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|CloudKuteer|4. Backups are restored as a test each year|yes|**wrong**|Engineer says they have never tested a restore, contradicting the yes answer.|
|CloudKuteer|5. We are told about an incident within 24 hours|no|**no**|Supplier answered no; no evidence contradicts this.|
|CloudKuteer|6. Our data is deleted within 30 days after the contract ends|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|CloudKuteer|7. Only named people can reach our data|yes|**claimed**|No evidence verifies that only named people have access; independent report noted old admin accounts not removed.|
|CloudKuteer|8. Other companies that process our data are listed|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|MailPatrika|1. Second step for all staff who can reach our data|no|**wrong**|Supplier answered no; no evidence contradicts the absence of a second step.|
|MailPatrika|2. Data is encrypted when stored|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|MailPatrika|3. Yearly check by an independent party|yes|**wrong**|The certificate ended 31 March 2025, older than 12 months as of 30 Nov 2026; it is not current evidence of an independent check.|
|MailPatrika|4. Backups are restored as a test each year|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|MailPatrika|5. We are told about an incident within 24 hours|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|MailPatrika|6. Our data is deleted within 30 days after the contract ends|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|MailPatrika|7. Only named people can reach our data|no|**wrong**|Supplier answered no; evidence does not contradict this.|
|MailPatrika|8. Other companies that process our data are listed|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|AuditKosh|1. Second step for all staff who can reach our data|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|AuditKosh|2. Data is encrypted when stored|yes|**claimed**|Supplier says yes, but evidence does not verify encryption at rest.|
|AuditKosh|3. Yearly check by an independent party|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|AuditKosh|4. Backups are restored as a test each year|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|AuditKosh|5. We are told about an incident within 24 hours|no|**wrong**|Supplier answered no; evidence does not contradict this.|
|AuditKosh|6. Our data is deleted within 30 days after the contract ends|no|**wrong**|Supplier answered no; no evidence contradicts this.|
|AuditKosh|7. Only named people can reach our data|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|
|AuditKosh|8. Other companies that process our data are listed|yes|**claimed**|Supplier answered yes, but no matching evidence was supplied to verify this control.|

### Important evidence that changes the risk view
- **Sandesh SMS:** contract says message records are retained for 24 months after contract end, not deleted within 30 days.
- **Ghar Helpdesk:** six people share the `ghar.night` login and there is no second step.
- **CamVaani:** recorder sign-ins use the shared-looking `installer` account from four cities in one week; investigate who used it and why.
- **RosterMitra:** leave reasons are stored as plain text.
- **MailPatrika:** the certificate expired on 31 March 2025. Under the rules, a report older than 12 months is not evidence.
- **CloudKuteer:** restore tests have not been performed; the independent report also found old admin accounts were not removed.
- **AuditKosh:** salary files are emailed with the password in the next email, so the password is not being sent through a separate secure channel.
- **Payrekha:** independent report dated 2 September 2026 is within 12 months and has no major findings.

### Level C suppliers
- **TyreSathi:** no system access; bus numbers are written on paper. The evidence supports its low-access description.
- **PrintWala:** listed as holding no company data and having no system access; its questionnaire answers are not prioritised for a full review under the Level C rule.

### Direct answer to “Where is the answer yes not true?”
The clearest contradicted yes answers are Sandesh SMS question 6, Ghar Helpdesk question 1, CamVaani question 1, RosterMitra question 2, and CloudKuteer question 4. MailPatrika's independent-check claim also cannot be treated as current evidence because its certificate is expired.

Note: A supplier's answer of **no** is kept as **no**; it is not relabelled as wrong merely because it describes a weak control. Where evidence does not directly test a control, the report does not claim that it does.