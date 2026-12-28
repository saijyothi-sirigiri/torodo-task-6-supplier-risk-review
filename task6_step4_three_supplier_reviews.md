# Task 6: Supplier Risk Review and Tabletop Exercise

## Step 4 — Review the three highest-risk suppliers

I selected **CloudKuteer, Sandesh SMS and CamVaani** for a focused review. They are linked to major business continuity, passenger-data and depot-network risks. The risk figures are quantified in Step 5; this is the qualitative supplier review.

### 1. CloudKuteer — booking system host (Level A)

**Two good things**
1. It has answered yes to encryption at rest, independent review, named access and deletion within 30 days.
2. It has an independent report dated 14 May 2026, which is within the 12-month evidence window.

**Two problems**
1. Its engineer says restore tests have never been performed, contradicting the yes answer about yearly restore testing. A backup that has not been restored in a test may not be usable during an outage.
2. The independent report found old administrator accounts were not removed. This creates a risk of unnecessary or unauthorised access. The supplier also answered no to notifying us of an incident within 24 hours.

**One question**
- When will you remove or disable every old administrator account, provide the updated named-admin list, and complete a witnessed restore test with results?

### 2. Sandesh SMS — passenger ticket messages (Level A)

**Two good things**
1. It answered yes to second-step sign-in for staff who can access our data.
2. It answered yes to encryption at rest, an independent yearly check, restore testing, 24-hour incident notice and named access. These are supplier claims pending evidence.

**Two problems**
1. The contract says message records are retained for 24 months after the contract ends, which contradicts the answer that data is deleted within 30 days.
2. The contract allows other companies to be used where useful, but does not require them to be listed. The supplier answered no to listing those companies. The contract also allows incident notice normally within seven working days, which is weaker than a 24-hour commitment.

**One question**
- Will you sign a contract change requiring deletion within 30 days, a complete list and approval of subcontractors, and notification of a security incident within 24 hours?

### 3. CamVaani — CCTV recorder service (Level B)

**Two good things**
1. It answered yes to second-step sign-in and encryption at rest.
2. It answered yes to yearly independent checks, deletion within 30 days, named access and listing other processors. These are claims until supporting evidence is checked.

**Two problems**
1. The evidence shows the recorder account `installer` was used to sign in from four different cities in one week. This shared or generic account makes it difficult to identify the person responsible and may indicate remote access is not sufficiently controlled.
2. It answered no to annual backup-restore testing and 24-hour incident notification.

**One question**
- Who used the `installer` account from those four cities, why was remote access needed, and can you replace it with named accounts and access only when approved?

### Why these three?
- CloudKuteer is essential to the booking system and its untested restore creates a serious outage concern.
- Sandesh SMS handles a large volume of passenger message records and its retention/contract terms do not match the claimed deletion control.
- CamVaani has remote recorder access and evidence of the `installer` account being used from multiple cities, creating a possible route into the depot network.

**Review note:** A supplier's “yes” is treated as a claim unless current, relevant evidence supports it. The issues above should be tracked with an owner, due date and proof of closure before the supplier's risk is considered reduced.
