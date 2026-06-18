# LeanData Phase 1 Study Notes (Matching & Tagging)

## 1. LeanData Overview
LeanData acts as a traffic controller between Leads, Contacts, Accounts, and Salesforce ownership/routing.

Typical flow:

Lead Created
→ Matching
→ Tagging
→ Routing
→ Sales Assignment

---

## 2. Matching

### What is Matching?
Matching is the process of finding the correct Salesforce Account for a Lead.

Example:

Lead:
- Company: Microsoft
- Email: sarah@microsoft.com

Account:
- Microsoft

Result:
- Lead matched to Microsoft Account

---

## 3. Tagging

### What is Tagging?
Tagging means copying information from the matched Account onto the Lead.

Example:

Account:
- Industry = Technology
- Country = USA
- Owner = John

After Tagging:

Lead:
- Industry = Technology
- Country = USA
- Account Owner = John

Memory Trick:
- Matching = Find the Account
- Tagging = Copy Account data to Lead

---

## 4. Trigger Tagging

### What is Trigger Tagging?
An event that causes LeanData to evaluate a Lead again.

Examples that trigger evaluation:
- New Lead created
- Company field changed
- Matching field changed
- Relevant Account field changed

Example:

Account Owner:
John → Mike

Trigger occurs.

Lead Account Owner:
John → Mike

---

## 5. Mapped Account Fields

### What are Mapped Account Fields?
Rules that tell LeanData which Account field should be copied into which Lead field.

Example:

Account Industry
→ Lead Matched Industry

Account Territory
→ Lead Matched Territory

Account Owner
→ Lead Matched Account Owner

Best practice:
Use dedicated "Matched Account" fields instead of overwriting existing Lead fields.

---

## 6. Filters vs Tie Breakers

### Filters

Purpose:
Remove Accounts that should not be considered.

Example:

Account Status = Active

Accounts:
- IBM USA (Active)
- IBM Canada (Active)
- IBM Archive (Inactive)

After Filter:
- IBM USA
- IBM Canada

### Tie Breakers

Purpose:
Choose the best Account among remaining matches.

Example:

Lead Country = Canada

Accounts:
- IBM USA
- IBM Canada

Tie Breaker:
Country Match

Winner:
IBM Canada

Memory Trick:

All Accounts
→ Filters
→ Candidate Accounts
→ Tie Breakers
→ Best Match

---

## 7. Tie Breakers and Priorities

Tie Breakers run from top to bottom.

Example Priority Order:

1. Country + State + Zip
2. Country + State
3. Country
4. Number of Child Accounts (MAX)
5. Number of Opportunities (MAX)
6. Number of Contacts (MAX)
7. Created Date (MIN)

The first successful tie breaker wins.

MAX = Highest value wins
MIN = Lowest/oldest value wins

---

## 8. One-Time Tagging

### What is One-Time Tagging?

A manual LeanData job that re-runs matching and tagging on existing Leads.

Common Uses:

- Just installed LeanData
- Added new mapped fields
- Updated filters
- Updated tie breakers
- Updated matching rules

Example:

50,000 existing Leads
→ Run One-Time Tagging
→ Leads get re-matched and re-tagged

Memory Trick:
Continuous Tagging = Automatic
One-Time Tagging = Manual batch reprocessing

---

## 9. List Analyzer

### What is List Analyzer?

A pre-import analysis tool.

It checks a CSV before importing into Salesforce.

It can identify:

- Duplicate Leads
- Duplicate Contacts
- Potential Account Matches
- Related Records

Important:

List Analyzer DOES NOT create Salesforce records.

Example:

Trade Show CSV
→ Upload to List Analyzer
→ Review duplicates/matches
→ Clean data
→ Import

---

## 10. Matching Examples

### Example 1

Lead:
- Company = Quigley
- Email = Gmail

Account:
- Quigley

Result:
YES

Reason:
Company name matches Account name.

---

### Example 2

Lead:
- Company = Kraft
- Email = jlangston@coleman.com

Account:
- Coleman

Result:
NO (for default Fuzzy Matching)

Reason:
Company name does not match Account name.

---

### Example 3

Lead:
- Company = Tesla Motors
- Email = jlangston@linkedin.com

Account:
- LinkedIn
- Domain = linkedin.com

Result:
YES, recognized as a potential match.

Reason:
Email domain matches Account domain.

---

## 11. Fuzzy Matching

### What is Default Fuzzy Matching?

Primarily evaluates similarity between:

Lead Company Name
and
Account Name

Example:

Microsoft ↔ Microsoft

Match

Example:

Kraft ↔ Coleman

No Match

### [GAP FILLED] Full Fuzzy Matching Criteria

Default Fuzzy Matching is not just Company Name vs Account Name. LeanData evaluates multiple signals:

```text
1. Company Name ↔ Account Name (primary signal)
2. Email Domain ↔ Account Website Domain
   (e.g., sarah@microsoft.com matches Account with Website = microsoft.com)
3. Website field on Lead ↔ Account Website
4. Phone number matching
5. Address matching (City, State, Country)
```

Fuzzy matching uses a scoring algorithm — it considers how many of these signals align and how closely.

Example:

```text
Lead:
  Company = Microsft (typo)
  Email = sarah@microsoft.com

Account:
  Name = Microsoft
  Website = microsoft.com

Result: Match
Reason: Email domain matches Account website even though company name has typo.
```

Memory trick:
```text
Fuzzy = "Close enough" — it looks at multiple signals, not just one.
Email domain is often the strongest secondary signal after company name.
```

---

## 12. Permission Set Question

For the LeanData Integration User:

Correct Answer:
LeanData Custom Objects Full Access

Why:
Provides access to LeanData custom objects needed for operation.

Incorrect Options:
- Modify All
- LeanData Dashboard Access
- LeanData Read Only with Routing Insights

---

## 13. Certification Question Notes

### Question:
Which scenario would NOT trigger LeanData to evaluate a Lead for Tagging?

Correct Answer:
Updating Tiebreaker Rules

Reason:
Changing configuration alone does not automatically re-evaluate existing Leads.

To apply new rules:
Run One-Time Tagging.

---

## 14. Quick Exam Memory Sheet

Matching
= Find Account

Tagging
= Copy Account Data

Mapped Account Fields
= What gets copied

Trigger Tagging
= What causes re-evaluation

Filter
= Remove bad candidates

Tie Breaker
= Choose winner

Priority
= Order of tie breakers

One-Time Tagging
= Manual reprocessing

List Analyzer
= Pre-import checker

Fuzzy Matching
= Company name similarity + email domain + website + phone + address

Integration User Permission Set
= LeanData Custom Objects Full Access

---

# ✅ GAP FILLS — Additional Topics Not in Original Notes

---

## 15. Tagging Preview

### What is Tagging Preview?

Tagging Preview is a testing tool that lets you see what would happen if LeanData ran Tagging on a specific Lead **without actually writing any changes** to that Lead.

```text
Purpose:
→ Test your Tagging configuration before applying it to real data
→ Confirm which Account would be matched and which fields would be copied
```

How it works:

```text
Step 1: Open a specific Lead in LeanData
Step 2: Run Tagging Preview
Step 3: LeanData simulates matching and tagging
Step 4: Preview shows:
  - Which Account would be matched
  - Which filters passed or failed
  - Which tiebreaker decided the winner
  - What field values would be copied to the Lead
Step 5: No changes are written to Salesforce
```

Why it matters:

```text
Before you push new Tagging configuration to your entire Lead database,
use Tagging Preview on representative Leads to validate the logic works correctly.
```

Memory trick:
```text
Tagging Preview = "What if?" mode — shows results without saving them.
```

---

## 16. Tagging Logs

### What are Tagging Logs?

Tagging Logs are the historical record of every Tagging event that occurred on a specific Lead.

```text
They are the Phase 1 equivalent of Routing Audit Logs.
```

What Tagging Logs show:

```text
- When LeanData evaluated the Lead for Tagging
- What triggered the evaluation (new Lead, field update, Account change)
- Which Account was matched
- Which fields were tagged/copied
- What the field values were before and after
```

Accessing Tagging Logs:

```text
From the LeanData Dashboard or from the Lead record itself.
Look for a "Tagging Log" or "Log" section in the LeanData context within SFDC.
```

Use case:

```text
A Lead has unexpected values in Matched Account fields.
Open Tagging Logs to see exactly when the tag happened and what Account set those values.
```

Memory trick:
```text
Tagging Logs = receipts for every time LeanData touched a Lead's Account fields.
```

---

## 17. Account Field Tagging Triggers

### What are Account Field Tagging Triggers?

Account Field Tagging Triggers define which **Account-level field changes** should cause LeanData to re-evaluate all Leads matched to that Account.

Default behavior:
```text
If an Account's Owner changes → LeanData re-tags matched Leads with the new Owner
```

Configurable triggers:

```text
You can specify other Account fields that, when changed, should trigger re-tagging.

Example:
  Account field: Territory__c
  → If Territory__c changes on an Account
  → All Leads matched to that Account are re-evaluated and re-tagged
```

Why it matters:

```text
Without this, your Leads would have stale Account data even after the Account is updated.
With this, Lead fields stay in sync with Account changes automatically.
```

Common use cases:

```text
- Account Owner changes (rep reassignment)
- Account Territory changes (territory realignment)
- Account Tier or Segment changes
- Account Status changes (Active → Inactive)
```

Certification note:
```text
Account Field Tagging Triggers are configured in the Tagging section of LeanData.
They are separate from Lead-based triggers (which fire when the Lead itself changes).
```

---

## 18. Lead Segmentation

### What is Lead Segmentation in LeanData?

Lead Segmentation lets you categorize Leads into groups based on field values. These segments can then be used downstream in routing logic.

```text
Simple definition:
Segmentation = Label a Lead before routing it, so the routing graph can act on the label.
```

Example:

```text
Lead:
  Annual Revenue = $10M
  Industry = Technology
  Country = United States

Segment assigned:
  Enterprise - US - Tech
```

In the routing graph:

```text
Decision Node:
  Segment = Enterprise → Enterprise AE Team
  Segment = Mid-Market → Mid-Market SDR Team
  Segment = SMB → SMB Queue
```

Why use Segmentation?

```text
Without Segmentation:
  The graph has to check 5 fields on every Lead to determine routing.

With Segmentation:
  The graph checks 1 field (Segment) and routes based on that.
  The segmentation logic is defined once and reused everywhere.
```

Memory trick:
```text
Segmentation = Pre-labeling Leads before they hit the routing graph.
Clean, reusable, maintainable.
```

---

## 19. Preserve Manual Updates

### What is Preserve Manual Updates?

Preserve Manual Updates is a LeanData setting that **prevents Tagging from overwriting a field that was manually edited by a user**.

The problem it solves:

```text
A rep manually sets Lead Territory = Canada (because they know this person)
Later, an Account changes triggers Tagging
Tagging overwrites Territory = West Coast (because that's what the Account says)
Rep's manual knowledge is lost
```

With Preserve Manual Updates enabled for that field:

```text
If the field was manually updated by a user → LeanData will NOT overwrite it during Tagging
LeanData will only tag that field if no manual update has been made
```

When it applies:

```text
Configured per mapped field.
You choose which fields should respect manual updates.
```

Certification note:
```text
Preserve Manual Updates exists to protect intentional human data entry from being
overwritten by automated tagging. It's a data quality control mechanism.
```

---

## 20. Domain Only Matching

### What is Domain Only Matching?

Domain Only Matching is a setting that controls how LeanData handles matching when the **email domain** of the Lead matches an Account's website domain.

There are three modes:

```text
Mode 1: Disabled
  → LeanData does NOT use email domain matching at all
  → Only fuzzy name matching and other signals are used

Mode 2: Fallback Only
  → LeanData uses email domain matching ONLY when fuzzy name matching finds no match
  → If fuzzy name matching finds a match, domain matching is ignored
  → Most common setting

Mode 3: Always Include
  → LeanData ALWAYS considers domain matching as a signal, even when name matching succeeds
  → Domain-matched Accounts are added to the candidate pool alongside name-matched Accounts
  → Tiebreakers then determine the winner
```

Example of when Fallback Only is useful:

```text
Lead:
  Company = Unknown Corp
  Email = sarah@microsoft.com

No fuzzy name match found for "Unknown Corp"
→ Fallback to domain: microsoft.com → Microsoft Account found
→ Lead matched to Microsoft
```

Example of why Always Include can cause problems:

```text
Lead:
  Company = Google Cloud
  Email = rep@gmail.com

Without Always Include:
  → Fuzzy matches "Google Cloud" to Google Account ✅

With Always Include:
  → Fuzzy matches Google + domain matches gmail.com
  → Both Google Account and some gmail-associated Account could enter candidate pool
  → Tiebreakers needed to resolve
```

Memory trick:
```text
Disabled = No domain matching ever
Fallback Only = Use domain only as a backup (recommended for most orgs)
Always Include = Always consider domain alongside name matching
```

---

## 21. Routing Match Limits

### What is the Routing Match Limit?

LeanData has a default limit of **1,000 candidate Accounts** when running matching.

```text
If your filters return more than 1,000 potential Account matches for a Lead,
LeanData will only evaluate the first 1,000 and pick the best from that set.

The remaining Accounts beyond 1,000 are ignored — even if they might be a better match.
```

Why this matters:

```text
In large Salesforce orgs with many Accounts for common company names
(e.g., "IBM" might return 2,000 Accounts across regions and subsidiaries),
the 1,000 cap could theoretically cause LeanData to miss the "true best" match
if it falls outside the first 1,000 results.
```

What to do:

```text
Use Filters to reduce the candidate pool below 1,000 before tiebreakers run.
Example: Filter for Account Status = Active, or Account Region = North America
This ensures LeanData evaluates the most relevant subset, not a random 1,000.
```

Certification note:
```text
The 1,000 limit is why well-configured Filters are critical in large orgs.
Good filters don't just narrow candidates — they protect you from hitting the cap.
```

---

## 22. Special Fields in L2A Matching

### What are Special Fields?

Special Fields are additional matching signals that LeanData can use beyond the default company name and email domain matching.

The most important Special Field is the **External ID**.

```text
External ID matching:
  If a Lead has a field containing an Account's External ID (or any unique identifier),
  LeanData can use that field to match directly to the correct Account —
  bypassing fuzzy name matching entirely.

Use case:
  Your marketing automation system (e.g., Marketo) stamps an Account ID on the Lead
  when the person fills out a form.
  LeanData reads that ID and directly matches to the correct Account with 100% accuracy.
```

Other Special Fields can include:

```text
- Phone number
- Website URL
- Custom fields unique to your org's data model
```

Why Special Fields matter:

```text
Fuzzy name matching can be wrong or ambiguous.
Special Fields give LeanData a precise, deterministic way to match — no guessing.

When available, Special Fields should be prioritized over fuzzy matching.
```

Memory trick:
```text
Special Fields = Exact-match shortcuts that skip fuzzy logic when you have reliable data.
```

---

## 23. Save vs Save and Sync

### What is the Difference?

In LeanData matching configuration, there are two save actions:

```text
Save:
  → Saves your configuration changes (filters, tiebreakers, mapped fields, etc.)
  → Does NOT re-evaluate or re-tag existing Leads
  → New Leads will use the new configuration going forward
  → Existing Leads are untouched

Save and Sync:
  → Saves your configuration changes AND
  → Triggers LeanData to re-evaluate ALL existing Leads against the new configuration
  → Equivalent to running One-Time Tagging immediately after saving
```

When to use each:

```text
Save:
  Use when you want your changes to take effect for new Leads only.
  Use when you plan to run One-Time Tagging manually at a later time.
  Use when you need to make more changes before re-syncing.

Save and Sync:
  Use when you want the new configuration to apply to your entire Lead database immediately.
  Use after major changes like new tiebreakers or added mapped fields.
```

Certification note:
```text
Save alone does not re-process existing records.
Save and Sync = Save + immediate One-Time Tagging in one step.

Common exam trap: "A new tiebreaker was added and Saved. Which existing Leads now use it?"
Answer: None — Save alone does not re-evaluate existing Leads.
```

Memory trick:
```text
Save = Future only
Save and Sync = Future + backfill existing records
```

---

## 24. Updated Quick Exam Memory Sheet

```text
Matching = Find Account

Tagging = Copy Account Data

Mapped Account Fields = What gets copied

Trigger Tagging = What causes re-evaluation

Filter = Remove bad candidates

Tie Breaker = Choose winner

Priority = Order of tie breakers

One-Time Tagging = Manual reprocessing

List Analyzer = Pre-import checker

Fuzzy Matching = Company name + email domain + website + phone + address signals

Integration User Permission Set = LeanData Custom Objects Full Access

Tagging Preview = Test matching/tagging without saving changes

Tagging Logs = History of tagging events for a Lead

Account Field Tagging Triggers = Account field changes that re-tag matched Leads

Lead Segmentation = Pre-label Leads before routing

Preserve Manual Updates = Prevent Tagging from overwriting manually-set field values

Domain Only Matching:
  Disabled = no domain matching
  Fallback Only = use domain only if no name match
  Always Include = always consider domain alongside name

Routing Match Limit = 1,000 candidates max (use Filters to stay under cap)

Special Fields = Exact-match signals (e.g., External ID) that bypass fuzzy matching

Save = Future only (new records)
Save and Sync = Future + re-evaluate all existing records (like running One-Time Tagging)
```
