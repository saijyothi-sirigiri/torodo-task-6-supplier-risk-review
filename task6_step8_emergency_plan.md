# Task 6: Supplier Risk Review and Tabletop Exercise

## Step 8 – One-page emergency plan: suspected supplier passenger-data leak

### Situation
A reporter or another source reports that passenger phone numbers may have been disclosed by a supplier. Treat this as a suspected incident until evidence confirms what happened. The Manager in Charge leads the response.

### First hour

| When | Action | Owner |
|---|---|---|
| 0–10 minutes | Activate the incident response team; open an incident log; record the report, time received, source and initial facts. | Manager in Charge |
| 0–15 minutes | Preserve relevant supplier contracts, emails, API/access logs, account records and system logs. Restrict access to evidence and record who handled it. | Security Lead |
| 10–20 minutes | Identify which suppliers and systems handle passenger names, phone numbers and booking data. Check for suspicious access and whether exposure may still be happening. | Security Lead |
| 15–30 minutes | If there is credible evidence of active misuse, apply proportionate containment (for example, disable a compromised credential or pause the affected integration) while preserving evidence and arranging a safe operational fallback. | Manager + Security Lead |
| 20–40 minutes | Establish what data may be involved, the likely time period, affected people, and what remains unknown. Do not guess or overstate. | Security Lead |
| 30–45 minutes | Prepare an internal update and a holding statement for passengers and media. Obtain legal/privacy review before formal notifications. | Customer Care + Press Spokesperson |
| 45–60 minutes | Manager reviews facts, containment, service impact, notification duties and next actions. Set the next update time and assign owners. | Manager in Charge |

### First day

1. Continue investigating the supplier and affected systems. Obtain relevant access logs, incident details and a written response from the supplier.
2. Confirm the categories of data involved, the likely number of affected passengers, the exposure period and whether the data was accessed or copied.
3. Review contracts and applicable legal/privacy requirements with qualified legal or privacy support. Decide who must be notified, by whom and when.
4. If notification is required and the facts are sufficiently established, send a clear notice through an approved channel. Explain what happened, what information may be involved, what the company has done, and how passengers can contact the company.
5. Keep customer care staff supplied with an approved FAQ and escalation route. Log passenger enquiries and complaints.
6. Provide management with a written situation report, including confirmed facts, uncertainties, business impact, containment, supplier cooperation and next steps.
7. Review whether access restrictions should remain, be adjusted or be safely lifted. Do not restore compromised access until the security owner approves it.
8. Preserve evidence and maintain a decision log for later review.

### Who calls whom

- **Manager in Charge:** calls the Security Lead, Customer Care Lead and Press Spokesperson; escalates to senior management and legal/privacy support.
- **Security Lead:** contacts the affected supplier's security/incident contact, internal IT or hosting owner, and relevant technical responders.
- **Customer Care Lead:** briefs customer care supervisors and frontline agents using the approved holding message and FAQ.
- **Press Spokesperson:** handles the reporter and media enquiries using only manager-approved, verified information.
- **Legal/privacy support:** advises the Manager on contractual and legal notification obligations, wording and timing.

Use the organisation's verified contact directory and out-of-hours escalation list. This plan does not invent names, phone numbers or statutory deadlines.

### Passenger holding message

“We are investigating a report that some passenger contact information may have been disclosed without authorisation. We have activated our incident response process and are working to establish what happened and whether any passengers are affected. We will provide verified information and guidance through our official channels. If you have concerns, please contact our customer care team.”

Only send this message after the Manager and legal/privacy support approve it and the appropriate notification decision is made.

### Media holding statement

“We are aware of a report concerning possible disclosure of passenger contact information. We are investigating urgently, have activated our incident response process and are working with the relevant parties to establish the facts. We will provide further information when it has been verified.”

### Rules for communication

- Do not confirm a breach, supplier fault, number of affected passengers or data types until verified.
- Do not speculate, blame a supplier prematurely, or promise that no harm occurred.
- Use one approved source of facts and keep customer care and media messages consistent.
- Record what was communicated, to whom, by whom and when.
- Do not ask passengers to share passwords, OTPs or other authentication secrets.

### Recovery and follow-up

After containment, confirm the cause, remove or rotate compromised credentials, verify secure access, monitor for recurrence and agree corrective actions with the supplier. Review the incident and update supplier controls, contracts, contact lists and staff training. Keep a record of lessons learned and action owners.

### Approval and review
**Plan owner:** Manager in Charge  
**Supporting owners:** Security Lead, Customer Care Lead, Press Spokesperson  
**Review trigger:** After an incident or exercise, and whenever supplier access or passenger-data flows change.
