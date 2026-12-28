# Task 6: Supplier Risk Review and Tabletop Exercise

## Step 2 — Make three supplier groups

I applied the grouping rules in `review_rules.md`:
- **Level A:** full access, more than 500,000 records, or the company cannot work for a day without the supplier.
- **Level B:** any other supplier that has personal data or access to a company system.
- **Level C:** the remaining suppliers. A short reason is enough.

| Supplier | Level | Reason |
|---|---|---|
| Sandesh SMS | **A** | Holds 910,000 records, above the 500,000-record threshold. It handles names, phone numbers and seat details. |
| Payrekha | **A** | Holds 780,000 records, above the threshold, and the company cannot work a day without its payment service. |
| CamVaani | **B** | Stores video of staff and passengers and has remote access to depot recorders. It has no record count shown and the company can work without it for a day, so it does not meet the Level A triggers. |
| RosterMitra | **B** | Holds driver names, licence numbers and leave reasons, and has a login. It has only 310 records and the company can partly work without it for a day. |
| Ghar Helpdesk | **B** | Handles names, phone numbers and complaints, and has a login to the Booking Console. It has 86,000 records and the company can work without it for a day. |
| TyreSathi | **C** | Receives bus numbers only, has no system access, and the company can work without it for a day. |
| CloudKuteer | **A** | Has full access, holds 1,250,000 records, and the company cannot work a day without the booking-system host. It meets all three Level A triggers. |
| PrintWala | **C** | Is listed as holding no company data and has no system access; the company can work without it for a day. |
| MailPatrika | **B** | Handles names and email addresses through an API. It has 240,000 records and the company can work without it for a day. |
| AuditKosh | **B** | Receives salary and finance files by email, which contain personal and sensitive business information. It has 640 records and the company can work without it for a day. |

### Review scope
- **Level A — full review:** Sandesh SMS, Payrekha and CloudKuteer.
- **Level B — review:** CamVaani, RosterMitra, Ghar Helpdesk, MailPatrika and AuditKosh.
- **Level C — one-line record:** TyreSathi and PrintWala.

The grouping is based on the supplier data and the exact thresholds in `review_rules.md`. The supplier's level is a prioritisation category, not a conclusion that the supplier has suffered a breach.
