# Task 6: Supplier Risk Review and Tabletop Exercise
## Step 1 — Meet the suppliers

The table below lists the ten suppliers, what service they provide, and the passenger/staff/business data recorded in `suppliers.csv`. The data column is copied from the source file; where it says `none`, the supplier is listed as having no company data.

| Supplier | What it does | Data it has | Records | Access | Can we work without it for a day? |
|---|---|---|---:|---|---|
| Sandesh SMS | Sends ticket messages | names, phone numbers, seats | 910,000 | API | partly |
| Payrekha | Takes card and UPI payments | payment references | 780,000 | API | no |
| CamVaani | CCTV storage for depots | video of staff and passengers | 0 | remote access to recorders | yes |
| RosterMitra | Driver rosters | names, licence numbers, leave reasons | 310 | login | partly |
| Ghar Helpdesk | Night support calls | names, phone numbers, complaints | 86,000 | login to Booking Console | yes |
| TyreSathi | Tyre service | bus numbers | 0 | none | yes |
| CloudKuteer | Hosting of the booking system | everything | 1,250,000 | full | no |
| PrintWala | Tickets and posters | none | 0 | none | yes |
| MailPatrika | Marketing mail | names, mail addresses | 240,000 | API | yes |
| AuditKosh | Yearly accounts audit | salary and finance files | 640 | files by mail | yes |

### Quick observations
- **CloudKuteer** hosts the booking system and has access to everything; it is marked as essential (we cannot work without it for a day).
- **Sandesh SMS** handles names, phone numbers and seat details for ticket messages.
- **Payrekha** handles payment references for card and UPI payments and is marked as essential.
- **Ghar Helpdesk** can access the Booking Console and handles names, phone numbers and complaints.
- **RosterMitra** holds driver names, licence numbers and leave reasons.
- **CamVaani** stores CCTV video of staff and passengers and has remote recorder access.
- **MailPatrika** handles names and email addresses for marketing messages.
- **AuditKosh** receives salary and finance files by email.
- **TyreSathi** receives bus numbers only and has no system access; **PrintWala** is listed as holding no company data.