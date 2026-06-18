# LeanData Phase 3 Study Notes: Routing Deep Dive Part 2

## Purpose of Phase 3

```text
Phase 1 = Which Account does this Lead belong to?
           (Matching & Tagging)

Phase 2 = Which path should this record take?
           (Entry Nodes, Decision Nodes, Match Nodes)

Phase 3 = What specific actions should LeanData take?
           (Action Nodes — Assignment, Deduplication, Conversion, Creation, Notification)
```

Phase 3 is where things actually happen to the record.

A Lead has been matched, evaluated, and routed through decision logic.
Now LeanData does the work:

```text
Assign it to a rep
Put it in a Round Robin pool
Route it to the Account Owner
Check for duplicates
Merge them
Convert the Lead
Create a Task
Send a Slack message
```

---

## Action Node Categories

LeanData Action Nodes fall into five categories:

```text
Category A — Assignment Nodes
  Who gets the record?

Category B — Schedule & Availability
  Is the rep available right now?

Category C — Deduplication Nodes
  Does this record already exist?

Category D — Conversion & Creation Nodes
  Should something new be created?

Category E — Update & Notification Nodes
  What fields change? Who gets notified?
```

Plus a separate system: **Contact Router** — the parallel FlowBuilder for the Contact object.

---

# CATEGORY A — ASSIGNMENT NODES

---

## 1. Assign Record Node

### What it does

Assigns the routed record directly to a specific Salesforce user or queue.

Simple definition:

```text
Assign Record = Hard-assign to one specific person or queue.
```

### When to use it

```text
VIP lead from a named account → assign directly to Named Account AE
Escalation lead → assign directly to Sales Manager
Leads that don't match any logic → assign to a catch-all queue
```

### Configuration options

```text
- Target User (specific person)
- Target Queue (a Salesforce queue)
- Alternate Field Assignment (update a field instead of Owner)
- Routing Schedule (respect user availability or ignore)
- Email Notifications (notify new owner on success / failure)
```

### Fallback edges — CRITICAL

Every Assignment Node has fallback edges that control what happens when assignment fails:

```text
Invalid / Inactive User
→ The selected user is inactive at time of routing
→ Default: End of Flow
→ Best practice: redirect to a queue or manager

Out of User Schedule
→ The user's availability schedule says they are unavailable
→ Only appears when Respect User Schedule is ON
→ Default: End of Flow
→ Best practice: redirect to Round Robin or Hold Until

Record Already Assigned to Owner
→ The record is already owned by the target user
→ Default: Disabled (no action)
→ Use case: send to Send Notification instead of re-assigning

Next Node
→ After successful assignment, send record to another node
→ Example: Create Task after assignment
```

Memory trick:

```text
IORN = the four fallback edges
I = Invalid User
O = Out of Schedule
R = Record Already Assigned
N = Next Node
```

---

## 2. Round Robin Overview

### What it is

A system for distributing leads fairly across a group of reps.

Simple definition:

```text
Round Robin = A rotating queue that gives each rep an equal turn.
```

### How it works

```text
Pool = the group of users sharing the rotation

Rep 1 (John)
Rep 2 (Sarah)
Rep 3 (Mike)

Lead 1 → John
Lead 2 → Sarah
Lead 3 → Mike
Lead 4 → John (cycle repeats)
```

### Pool types

```text
Standard Round Robin
→ Equal rotation, one Lead per rep per turn

Weighted Round Robin
→ Some reps get more leads than others
→ Example: Senior rep gets 2x the leads of a junior rep
→ Weight = relative share of the rotation

Capped Round Robin
→ Reps have a daily or weekly Lead cap
→ When cap is reached, rep is temporarily skipped
→ Example: Each rep gets max 20 leads per day
```

### Pool Manager

```text
A Pool Manager is a designated admin for the Round Robin Pool.
They can:
- Add/remove reps from the pool
- Pause/resume individual reps
- Adjust weights
- View pool stats
```

### Pausing a rep

```text
Paused rep = temporarily removed from rotation
Leads skip the paused rep until they are resumed

Common reasons to pause:
- Rep is sick
- Rep is on PTO
- Rep is in training
```

Memory trick:

```text
Round Robin = Fair rotation
Weighted = Some reps get more
Capped = Stop after a limit
Paused = Temporarily skip a rep
```

---

## 3. Round Robin Node

### What it does

Routes the record to the next available rep in a configured Round Robin Pool.

### Configuration options

```text
- Select Pool (which Round Robin Pool to use)
- Routing Schedule (respect user schedules or ignore)
- Alternate Field Assignment (update a field instead of Owner)
- Email Notifications (notify on success or failure)
```

### Fallback edges

```text
Invalid / Inactive User (same as Assign Record Node)
Out of User Schedule (same as Assign Record Node)
Record Already Assigned to Owner (same as Assign Record Node)
Next Node (same as Assign Record Node)
No Available User
→ All reps in the pool are paused, capped, or out of schedule
→ Default: End of Flow
→ Best practice: redirect to a queue or a different pool
```

### Important behavior

```text
Round Robin respects pool order from the top down.
If a rep is skipped (paused, capped, out of schedule),
the Lead goes to the NEXT available rep in the pool.
The skipped rep's position is NOT lost — they will be next after the current rep.
```

Certification question:

```text
If all reps in a Round Robin Pool are unavailable,
what happens to the Lead?

Answer:
It follows the "No Available User" fallback edge.
If that edge is set to End of Flow, the Lead stops there.
```

---

## 4. Route to Matched Account

### What it does

Assigns the Lead to the owner of the previously matched Account.

Simple definition:

```text
Route to Matched Account = Give the Lead to whoever owns the Account.
```

### Why this is the most common enterprise routing pattern

```text
Enterprise companies manage named accounts.
Account AE = the person who owns the Account in Salesforce.
When a new Lead comes from that Account, it should go to the AE.

Example:
Lead: sarah@microsoft.com
Matched Account: Microsoft
Account Owner: John (AE)
→ Lead assigned to John
```

### Configuration options

```text
- Select Matched Account Variable (from the L2A Match Node)
- Routing Schedule
- Alternate Field Assignment
- Account Team fallback (if Account has no direct owner, try Account Team)
- Email Notifications
```

### Fallback edges

```text
Invalid / Inactive User
→ Account Owner is no longer active
→ Best practice: redirect to Account Team or Manager

Out of User Schedule
→ Account Owner is not available right now

Record Already Assigned to Owner

Next Node
```

Memory trick:

```text
Route to Matched Account = Lead follows the Account Owner.
No match? No route. Always pair with L2A node upstream.
```

---

## 5. Account Teams

### What it is

A feature that lets you route a Lead to a member of the Salesforce Account Team, based on their role, title, or profile.

### Why it exists

```text
Some Accounts have multiple reps assigned:
- Account Executive (AE)
- Customer Success Manager (CSM)
- Solutions Engineer (SE)
- Business Development Rep (BDR)

Account Teams = all of these people attached to one Account in Salesforce.
```

### Routing logic

```text
You define a priority order:
1. Route to the Account Team member with Role = AE
2. If no AE: Route to the member with Role = CSM
3. If neither: Route to the Account Owner directly
4. If no one: End of Flow or fallback
```

### Configuration options

```text
- Select Account Teams source (Matched Account Variable)
- Priority rules by:
  - Team Role
  - Title (contains / equals)
  - Profile Name
- Routing Schedule
- Alternate Field Assignment
- Email Notifications
```

### Fallback edges

```text
No Team Member Found (no Account Team member matches priority rules)
Invalid / Inactive User
Out of User Schedule
Record Already Assigned to Owner
Next Node
```

Memory trick:

```text
Account Teams = Pick the right person from a shared Account team.
Route to Matched Account = Go to the single Account Owner.
Account Teams = More nuanced, role-based.
```

---

## 6. Owner Mappings

### What it is

A lookup table that maps one rep to another.

Simple definition:

```text
Owner Mappings = "When this Lead is assigned to John (AE), also notify or assign to Sarah (SDR)."
```

### The most common use case

```text
AE owns the Account.
SDR should follow up on new Leads from that Account.

Owner Mapping:
John (AE) → Sarah (SDR)

Lead comes in from John's Account.
→ Lead-to-Account Match: John is Account Owner.
→ Owner Mapping lookup: John → Sarah.
→ Lead assigned to Sarah (SDR) to do outreach.
→ John (AE) stays as Account Owner.
```

### How it works

```text
Owner Mapping Table:
Column 1: From User (the Account Owner / AE)
Column 2: To User (the SDR / BDR to assign the Lead to)

Multiple entries = multiple AE → SDR pairs

You can have multiple rows:
John → Sarah
Mike → Emma
Anna → David
```

### Configuration

```text
- Owner Mapping is set up globally under Routing settings
- In the node: Select which Owner Mapping table to use
- Select what object the "From" user comes from:
  Example: Account Owner → Mapped SDR
```

### Fallback edges

```text
No Mapping Found (Lead's Account Owner is not in the table)
→ Best practice: redirect to Round Robin as fallback

Invalid / Inactive User
Out of User Schedule
Record Already Assigned to Owner
Next Node
```

Memory trick:

```text
Owner Mappings = AE → SDR lookup table.
The Account Owner is the KEY.
The mapped rep is the VALUE.
```

---

# CATEGORY B — SCHEDULE & AVAILABILITY

---

## 7. User Schedules Setup

### What it is

A configuration system that defines when each rep is available to receive Leads.

Simple definition:

```text
User Schedules = Availability calendar for each rep in LeanData.
```

### Three types of schedules

```text
1. Working Hours
   → When a rep normally works during the week
   → Example: Monday–Friday, 9 AM–6 PM Eastern

2. Vacations
   → A specific date range when a rep is unavailable
   → Example: December 23–January 2

3. Holiday Sets
   → A reusable list of holidays that can be applied to many reps
   → Example: US Federal Holidays 2025
   → Assigned to reps or pools in bulk
```

### How Working Hours are configured

```text
Per user, per day of week:
Monday: 9:00 AM – 6:00 PM
Tuesday: 9:00 AM – 6:00 PM
Wednesday: 9:00 AM – 6:00 PM
Thursday: 9:00 AM – 6:00 PM
Friday: 9:00 AM – 5:00 PM
Saturday: OFF
Sunday: OFF
```

### Schedule hierarchy

```text
If a Vacation overlaps a Working Hours day → Vacation wins (rep is off).
If a Holiday Set overlaps a Working Hours day → Holiday wins (rep is off).
```

### Where schedules are respected

```text
Schedules are respected on individual Action Nodes.
Each Assignment Node has a "Routing Schedule" toggle:
- Respect All Schedules
- Respect Working Hours Only
- Ignore All Schedules

Scheduled Routing Jobs do NOT respect User Schedules by default.
(This is the cert question from Phase 2 — worth remembering here too.)
```

Memory trick:

```text
3 schedule types:
W = Working Hours (the base)
V = Vacations (overrides Working Hours)
H = Holiday Sets (overrides Working Hours, reusable across teams)
```

---

## 8. Schedules / People Guide

### What it is

The admin page where you manage reps and their schedule assignments.

### Key things you can do here

```text
- View all reps and their current schedule status
- Assign Working Hours to individuals or groups
- Assign Holiday Sets to individuals or groups
- Add Vacation blocks per rep
- Pause / Resume reps in Round Robin Pools
- See who is currently available vs. unavailable
```

### Pool-level schedule behavior

```text
Round Robin Pool schedule:
If a rep is out of schedule → they are skipped in rotation.
Their position is preserved — they are NOT removed from the pool.
When they come back in schedule → they resume at their position.
```

### Cert question

```text
Will LeanData respect User Schedules in a Scheduled Routing Job?
Answer: No / False

Scheduled Routing Jobs process records in bulk.
They do not check individual user availability schedules.
(You can optionally enable schedule respect per job, but it is OFF by default.)
```

Memory trick:

```text
Real-time routing: Respects schedules (if configured on each node)
Scheduled Routing Job: Ignores schedules (unless you opt in)
```

---

# CATEGORY C — DEDUPLICATION NODES

---

## 9. Duplicate Match Node (Lead-to-Lead)

### What it does

Checks whether the routed Lead already exists as another Lead in Salesforce.

Simple definition:

```text
Duplicate Lead Match = Is this Lead a copy of an existing Lead?
```

### What triggers a duplicate match

```text
LeanData compares:
- Email address
- Name + Company combination
- Phone
- Domain
```

### Three exit edges

```text
Match → A duplicate Lead was found
No Match → No duplicate found
Multiple Matches Identified → More than one duplicate found
  (disabled by default; enable if you want a special path)
```

### What you typically do after a match

```text
Duplicate found:
→ Merge Duplicate Lead (clean up)
→ Route to Duplicate Lead Owner (keep consistency)
→ End Flow (do nothing, just check)
```

### Important distinction

```text
Duplicate Lead Match = Lead already exists as another LEAD
Duplicate Contact Match = Lead already exists as a CONTACT

These are two different nodes and two different checks.
```

Certification question:

```text
The Duplicate Lead Match Node checks the Lead against:
Answer: Other Leads in Salesforce (not Contacts)
```

---

## 10. Duplicate Contact Match Node

### What it does

Checks whether the routed Lead already exists as a Contact in Salesforce.

Simple definition:

```text
Duplicate Contact Match = Does this Lead already exist as a Contact?
```

### Why this matters

```text
B2B scenario:
- A person was previously a customer → they exist as a Contact.
- They submit a new form → a new Lead is created.
- LeanData finds the existing Contact.
- Now you can route to the Contact Owner instead of treating them as net new.
```

### Three exit edges (same as Duplicate Lead Match)

```text
Match → Existing Contact found
No Match → No existing Contact found
Multiple Matches Identified → More than one Contact found
```

### What you typically do after a match

```text
Existing Contact found:
→ Convert Lead (merge into the Contact)
→ Route to Contact Owner (same rep handles them)
→ Update fields on Lead
→ End Flow (just check, take no action)
```

Memory trick:

```text
Duplicate Lead Match → Lead vs. Lead
Duplicate Contact Match → Lead vs. Contact
```

---

## 11. Merge Duplicates

### What it does

Merges the routed Lead into the matched duplicate record (either another Lead or a Contact).

### Two merge types

```text
Merge Duplicate Lead
→ Merges new duplicate Lead INTO the existing (older) Lead
→ The existing Lead is kept as master
→ The new Lead is deleted

Merge Duplicate Contact
→ Merges Lead INTO the existing Contact
→ The Contact is kept
→ The Lead is deleted
```

### What happens during a merge

```text
Fields: Master record wins by default (configurable)
Activities: Activities from both records are combined on the master
Campaign History: Combined on the master
Open Tasks: Combined on the master
```

### Important merge behavior notes

```text
- The NEW Lead is typically the one being routed (the "losing" record)
- The EXISTING (older) record is typically the master (the "winning" record)
- LeanData follows Salesforce's native merge behavior
- Merging is NOT reversible — use with caution
- Best practice: Test merge flows on sandbox before production
```

### Merge node placement in a flow

```text
Typical flow:
New Lead Entry
→ Duplicate Lead Match Node
  → Match edge → Merge Duplicate Lead → End
  → No Match edge → Continue routing
```

### Cert question

```text
Can you merge records using the Routing Scheduler?
Answer: True

Routing Scheduler runs the routing graph.
If the graph has Merge nodes, those actions can execute.
```

Memory trick:

```text
Merge = The new record loses. The old record wins.
Activities combine. Fields: master record wins.
```

---

# CATEGORY D — CONVERSION & CREATION NODES

---

## 12. Convert Lead

### What it does

Converts a Salesforce Lead into an Account, Contact, and optionally an Opportunity.

Simple definition:

```text
Convert Lead = Upgrade Lead to real Salesforce objects.
```

### What gets created during conversion

```text
A Lead converts into:
1. Contact (required — always created or matched to existing)
2. Account (created new, or matched to existing Account)
3. Opportunity (optional — only created if configured)
```

### Conversion options in LeanData

```text
- Convert to existing Account (use the Matched Account from L2A node)
- Create a new Account (if no match found)
- Create an Opportunity on conversion (yes / no)
- Set Opportunity Name (static or dynamic using field values)
- Assign Owner of resulting Contact/Account/Opportunity
```

### The "matched account" connection

```text
If an L2A Match Node ran earlier in the graph:
→ Convert Lead can use that matched Account
→ The Lead converts and the Contact is attached to the matched Account
→ No duplicate Account is created

If no L2A match:
→ Convert Lead creates a brand new Account from the Lead's Company field
```

### What happens to the Lead after conversion

```text
The Lead record is marked as Converted = True in Salesforce.
It no longer appears in Lead views.
The Contact, Account, and Opportunity are the new records.
```

### Important gotchas

```text
- Cannot convert a Lead that is already marked as Converted
- Always run Duplicate Contact Match BEFORE Convert Lead
  to avoid creating duplicate Contacts
- Converting creates a new Contact even if the person exists —
  unless you explicitly point it to the existing Contact
```

Memory trick:

```text
Convert Lead = Lead → Contact + Account + (optional) Opportunity
The Lead disappears. Real objects appear.
```

---

## 13. Create Account

### What it does

Creates a new Account record in Salesforce from the Lead's data.

### When to use it

```text
Lead comes in with no matching Account:
→ L2A Match Node: No Match edge
→ Create Account node fires
→ New Account is created using Lead's Company, Industry, etc.
→ New Account ID is stored in a Variable for downstream use
```

### Configuration options

```text
- Account Name (from Lead Company field, or static)
- Account fields to populate (Industry, Website, Phone, etc.)
- Owner of the new Account
- Store result in Variable (for downstream routing)
```

### After creation

```text
New Account is available immediately as a Variable.
You can:
→ Route to Matched Account (the newly created one)
→ Convert Lead (using the new Account)
→ Create Opportunity on the new Account
```

Memory trick:

```text
Create Account = Make a net-new Account from scratch.
Use when L2A Match Node returns No Match.
```

---

## 14. Create Opportunity

### What it does

Creates a new Opportunity record in Salesforce, linked to an Account.

### When to use it

```text
Enterprise demo request from a net-new company:
→ New Account created
→ Create Opportunity fires
→ Opportunity linked to the new Account
→ AE receives both the Lead (now Contact) and the Opportunity
```

### Configuration options

```text
- Opportunity Name (static or dynamic — e.g., [Company] + [Date])
- Close Date (static or calculated)
- Stage (required by Salesforce)
- Owner (the assigned AE)
- Account (linked to the matched or created Account)
- Amount (optional)
- Store result in Variable
```

### Important requirement

```text
Create Opportunity requires a linked Account.
Either:
- Use the L2A Matched Account (already in a Variable)
- Use a Create Account node earlier in the flow
```

Memory trick:

```text
Create Opportunity = Open a deal in the CRM automatically.
Always needs an Account. Always needs a Stage and Close Date.
```

---

## 15. Create Task

### What it does

Creates a Salesforce Task record on the routed Lead, Contact, or related record.

Simple definition:

```text
Create Task = Generate a follow-up to-do for the assigned rep.
```

### When to use it

```text
After a Lead is assigned:
→ Create Task: "Follow up within 24 hours"
→ Task appears in rep's Salesforce task list
→ Rep sees it immediately after assignment
```

### Configuration options

```text
- Subject (the task title — e.g., "Follow up with Lead")
- Due Date (how many days after routing)
- Priority (Low / Normal / High)
- Status (Not Started / In Progress)
- Task Type (Call / Email / Follow-Up)
- Assigned To (the new Lead owner, or a specific user)
- Related To (the Lead, Contact, or Opportunity)
- Comments / Description
```

### Common automation pattern

```text
New Lead Entry
→ Lead-to-Account Match
→ Route to Matched Account (or Round Robin)
→ Create Task: "New Lead — call within 24 hours"
→ Send Notification
→ End
```

Memory trick:

```text
Create Task = Automatically generate a Salesforce to-do.
Always assign to the rep who just received the Lead.
```

---

# CATEGORY E — UPDATE & NOTIFICATION NODES

---

## 16. Update Record

### What it does

Updates one or more field values on the routed record (or a related record).

Simple definition:

```text
Update Record = Change field values on the Lead, Contact, Account, or Opportunity.
```

### Common use cases

```text
- Set Lead Status = "Routed"
- Set Routing Notes = "Sent to Enterprise SDR via Round Robin"
- Set Last Routed Date = today
- Set Assigned SDR = the rep who received the Lead
- Clear a field that was used as a routing trigger
```

### Configuration options

```text
- Target Object (Lead, Contact, or Matched Object)
- Field + Value pairs (can set multiple fields at once)
- Dynamic values (field tokens, current user, current date)
- Static values (hard-coded text, picklist values)
```

### Important gotchas

```text
- Update Record fires AFTER the record has been routed.
  If you need to update a field that TRIGGERS routing,
  be careful of creating loops.
- Formula fields cannot be directly updated.
- Changes made by Update Record nodes in a Routing Scheduler job
  are processed in a separate transaction —
  they will NOT be visible to subsequent nodes in the same graph run.
```

Memory trick:

```text
Update Record = Stamp fields after routing.
Use it to log routing history, status changes, and metadata.
```

---

## 17. Send Notification

### What it does

Sends an email (or other channel) notification when a routing event occurs.

Simple definition:

```text
Send Notification = Alert someone that something happened.
```

### Two notification modes

```text
1. Email Template
   → Use an existing Salesforce email template
   → Cannot edit the message inside LeanData
   → Use for formal, branded notifications

2. Compose Email
   → Build a custom email inside the node
   → Can insert field tokens from the routed record
   → Example: "Hi {!Owner.Name}, a new Lead has been assigned: {!Lead.Name}"
```

### Recipient types — ALL FIVE OPTIONS

```text
1. New Owner
   → The person the record was just assigned to

2. Previous Owner
   → The person who owned the record before routing

3. Email Addresses
   → Hard-coded email addresses (e.g., a team alias)

4. Matched Object
   → A user on a previously matched record
   → Example: the Opportunity Owner if L2O matched

5. Additional Recipients
   → A user field on the routed record or matched record
   → Example: "Notify the field on Lead called 'SDR Manager'"
```

### Dynamic field tokens in Compose Email

```text
You can insert:
- Fields from the routed record: {!Lead.FirstName}, {!Lead.Company}
- Fields from the Owner: {!Owner.Name}, {!Owner.Email}
- A link to the audit log: shows the full routing history
- Relative dates: "Routed on [date]" or "Follow up by [date + 2 days]"
```

### Success vs. Failure notifications

```text
Success Notification: Fires when owner assignment succeeds
Failure Notification: Fires when owner assignment fails
   → Use Failure Notifications to alert ops team of routing failures
   → Only supports Email Addresses (not New Owner, since no one was assigned)
```

Memory trick:

```text
5 recipient types: New Owner, Previous Owner, Email Addresses, Matched Object, Additional Recipients
2 message types: Email Template, Compose Email
2 notification types: Success, Failure
```

---

## 18. Slack FlowBuilder Integration

### What it does

Sends a Slack direct message or channel message when a routing event fires inside FlowBuilder.

Simple definition:

```text
Slack Integration = Route a Lead AND ping the rep on Slack at the same time.
```

### How it works

```text
LeanData connects to your Slack workspace via the LeanData-Slack integration.
When the Send Notification node fires with Slack as the channel:
→ A Slack DM is sent to the assigned rep
→ Or a message is posted to a Slack channel
```

### What you can include in a Slack message

```text
- Text with field tokens: "New Lead: {!Lead.FirstName} {!Lead.LastName} from {!Lead.Company}"
- Link to the Salesforce Lead record
- Routing context: which pool, which graph, which timestamp
```

### Recipient options for Slack

```text
- New Owner (the rep who just received the Lead — DM)
- Previous Owner
- A specific Slack channel (e.g., #new-leads-enterprise)
- Email → Slack user mapping (LeanData maps SFDC email to Slack user)
```

### Setup requirements

```text
1. LeanData-Slack app installed in your Slack workspace
2. LeanData admin authorizes the connection in LeanData settings
3. User email in Salesforce must match user email in Slack
   (This is how LeanData maps SFDC user → Slack user for DMs)
```

### Important gotcha

```text
If SFDC email ≠ Slack email for a rep:
→ LeanData cannot map the user
→ The Slack DM will fail silently or go to an error state
→ Make sure email addresses are consistent across systems
```

Memory trick:

```text
Slack Integration = Same Send Notification node, Slack channel selected.
SFDC email = Slack email is required for DM routing to work.
```

---

# SPECIAL SYSTEM — CONTACT ROUTER

---

## 19. Contact Router Guide

### What it is

A separate FlowBuilder system for routing the **Contact object**, running independently from Lead Router.

Simple definition:

```text
Contact Router = Lead Router, but for Contacts.
```

### Why it exists separately

```text
In Salesforce, Leads and Contacts are different objects.
Lead Router handles Leads.
Contact Router handles Contacts.

They have separate:
- FlowBuilder graphs
- Entry Nodes
- Routing Insights
- Audit Logs
```

### Contact Router Entry Nodes

```text
New Contact Entry Node
→ Fires when a new Contact is created in Salesforce

Updated Contact Entry Node
→ Fires when an existing Contact is updated and meets configured conditions

New Campaign Member Entry Node (Contact)
→ Fires when a Contact is added to a Campaign

New Activity Entry Node (Contact)
→ Fires when a new Activity is created for a Contact
```

### What's different about Contact routing vs. Lead routing

```text
Contacts are already linked to Accounts.
→ No Lead-to-Account Match needed (the relationship already exists)
→ The Related Activity Match Node defaults to checking the Account for activities
   (because Contact → Account relationship is already known)

Contacts cannot be "Converted"
→ Convert Lead is a Lead-only concept
→ Contacts already exist as SFDC real objects

Contacts can still be:
→ Assigned via Round Robin
→ Routed to Matched Account
→ Updated, notified, tasks created
```

### Contact Router use cases

```text
- New Contact created by integration → route to Customer Success
- Contact title changes to "VP" → re-route to AE team
- Contact added to Webinar Campaign → route to Post-Event SDR
- Contact's Account changes → re-evaluate ownership
```

### Contact Router Routing Insights

```text
Same as Lead Router:
Green = Success
Red = Failure
Orange = Pending
Blue = End of Flow

Contact Router has its own separate Insights view from Lead Router.
```

Memory trick:

```text
Contact Router = Everything Lead Router does, for Contacts.
No L2A needed (Account link already exists).
No Convert Lead (already a real object).
Separate graphs, separate Insights.
```

---

# 20. COMPLETE FLOW EXAMPLES

---

## Enterprise Named Account Routing

```text
New Lead Entry Node
→ Lead-to-Account Match (L2A)
  → Match edge:
    → Route to Matched Account
      → Success edge:
        → Create Task: "Follow up with named account contact"
        → Send Notification (New Owner, Compose Email)
        → Update Record: Lead Status = "Routed - Named Account"
        → End
      → Invalid/Inactive User edge:
        → Assign Record (Account Team or Manager Queue)
        → End
  → No Match edge:
    → Round Robin (Inbound SDR Pool)
      → Success edge:
        → Create Task: "New inbound — follow up in 24 hours"
        → Send Notification (Slack DM to New Owner)
        → Update Record: Lead Status = "Routed - SDR Pool"
        → End
      → No Available User edge:
        → Assign Record (Inbound Queue)
        → End
```

---

## Duplicate Deduplication Flow

```text
New Lead Entry Node
→ Duplicate Contact Match
  → Match edge:
    → Route to Duplicate Contact Owner
    → Update Record: Lead Status = "Duplicate - Existing Contact"
    → End
  → No Match edge:
    → Duplicate Lead Match
      → Match edge:
        → Merge Duplicate Lead (new Lead disappears)
        → End
      → No Match edge:
        → Continue to main routing flow
```

---

## MQL Re-Routing with SDR Handoff

```text
Updated Lead Entry Node
Condition: Lead Status changes to "MQL"
→ Lead-to-Account Match (L2A)
  → Match edge:
    → Lead-to-Opportunity Match (L2O)
      → Match edge:
        → Route to Matched Opportunity Owner (AE already has a deal)
        → Create Task: "New MQL — existing opportunity, connect today"
        → End
      → No Match edge:
        → Owner Mappings (AE → SDR lookup)
          → Match edge:
            → Assign Record (SDR from Owner Mapping)
            → Send Notification (Slack to SDR + Email to AE)
            → Update Record: Lead Status = "MQL - Routed to SDR"
            → End
          → No Mapping Found edge:
            → Round Robin (MQL SDR Pool)
            → End
  → No Match edge:
    → Round Robin (General MQL Pool)
    → Update Record: Lead Status = "MQL - No Account"
    → End
```

---

## Net-New Lead: Create Account and Opportunity

```text
New Lead Entry Node
→ Lead-to-Account Match (L2A)
  → No Match edge:
    → Create Account (from Lead Company data)
    → Create Opportunity (linked to new Account)
      Stage: "Qualification"
      Close Date: 90 days from today
    → Assign Record (Enterprise AE)
    → Create Task: "New enterprise lead — no existing account, build relationship"
    → Send Notification (New Owner + Slack Channel: #new-enterprise)
    → Update Record: Lead Status = "Routed - Net New Account Created"
    → End
```

---

## Campaign-Based Post-Event Routing

```text
New Campaign Member Entry Node
Campaign: Dreamforce 2025
Campaign Member Status = "Attended"
→ Account Teams
  → Match edge (Account Team AE found):
    → Assign Record (Account Team AE)
    → Create Task: "Dreamforce attendee — reach out this week"
    → Send Notification (Slack DM to AE)
    → End
  → No Team Member Found edge:
    → Round Robin (Event Follow-Up SDR Pool)
    → Create Task: "Dreamforce attendee — no existing account team"
    → End
```

---

# 21. PHASE 3 MENTAL MODEL

Think of LeanData Phase 3 like a **hospital triage system**.

```text
Phase 1 (Matching & Tagging)
= Check the patient's insurance / which department they belong to

Phase 2 (Routing Deep Dive Part 1)
= Triage: What condition is this? Which floor do they go to?

Phase 3 (Routing Deep Dive Part 2)
= The actual treatment:

Assign Record = Assign to a specific doctor (direct assignment)
Round Robin = Next available doctor on rotation
Route to Matched Account = Go to your primary care physician (who already knows you)
Account Teams = Go to the specialist team on your case
Owner Mappings = Your doctor assigns a nurse for follow-up
User Schedules = Is the doctor on shift right now?
Duplicate Match = Have we seen this patient before?
Merge Duplicates = Combine duplicate records into one file
Convert Lead = Formally admit the patient (they're now a real patient, not just a walk-in)
Create Account/Opportunity/Task = Open the official case file
Update Record = Update the patient chart
Send Notification = Page the doctor
Slack Integration = Text the doctor directly
Contact Router = The outpatient clinic (same system, different department)
```

---

# 22. PHASE 3 QUICK MEMORY SHEET

```text
ASSIGNMENT NODES

Assign Record
= Hard-assign to one specific user or queue

Round Robin
= Rotate fairly across a pool of reps

Weighted Round Robin
= Some reps get more leads than others (by weight)

Capped Round Robin
= Stop assigning to a rep after they hit their daily/weekly limit

Paused Rep
= Temporarily skip a rep without removing them from the pool

Route to Matched Account
= Give the Lead to the Account Owner
= Most common enterprise routing pattern
= Requires L2A match upstream

Account Teams
= Route to a specific role/title/profile on the Account's team
= More nuanced than Route to Matched Account

Owner Mappings
= Lookup table: Account Owner (AE) → Follow-up Rep (SDR)
= Lead goes to SDR, not the AE

FALLBACK EDGES (all assignment nodes share these)

Invalid / Inactive User
= The target user is inactive
= Default: End of Flow
= Best practice: redirect to queue

Out of User Schedule
= The user is unavailable right now (only if schedule is on)
= Default: End of Flow

Record Already Assigned to Owner
= The record is already owned by the target user
= Default: Disabled

Next Node
= After success, send to another node

No Available User (Round Robin only)
= All pool reps are unavailable
= Default: End of Flow

SCHEDULES

Working Hours = Normal weekly availability
Vacations = Specific date range off
Holiday Sets = Reusable list of holidays for teams
Schedules respected in real-time routing (if enabled per node)
Schedules NOT respected in Scheduled Routing Jobs (by default)

DEDUPLICATION

Duplicate Lead Match = Lead vs. other Leads
Duplicate Contact Match = Lead vs. Contacts
Merge Duplicate Lead = New Lead loses, old Lead wins
Merge Duplicate Contact = Lead loses, Contact wins
Activities + Campaign History: combined on master record
Merging is NOT reversible

CONVERSION & CREATION

Convert Lead = Lead → Contact + Account + (optional Opportunity)
Converted Lead disappears from Lead views
Always run Duplicate Contact Match BEFORE Convert Lead
Create Account = Build new Account from Lead data
Create Opportunity = Requires linked Account, Stage, Close Date
Create Task = Follow-up to-do for the rep
  Fields: Subject, Due Date, Priority, Status, Type, Assigned To

UPDATE & NOTIFICATION

Update Record = Stamp fields on the record after routing
  Common: Lead Status, Routing Notes, Last Routed Date
  Caution: Routing Scheduler updates run in separate transaction

Send Notification = Alert users via email or Slack
  5 recipient types:
    1. New Owner
    2. Previous Owner
    3. Email Addresses (hard-coded)
    4. Matched Object (user on a matched record)
    5. Additional Recipients (user field on record)
  2 message types: Email Template / Compose Email
  2 notification types: Success / Failure

Slack Integration = Same Send Notification node
  SFDC email must match Slack email for DMs to work
  Can also send to Slack channels

CONTACT ROUTER

Contact Router = Lead Router but for Contacts
Contact is already linked to Account → no L2A needed
No Convert Lead (Contact is already a real SFDC object)
Same node types: Entry, Decision, Match, Action
Separate graphs, separate Routing Insights, separate Audit Logs
```

---

# 23. IMPORTANT CERTIFICATION QUESTION BANK — PHASE 3

```text
Q: What is the most common enterprise routing pattern in LeanData?
A: Route to Matched Account (give the Lead to the Account Owner)

Q: What is the difference between Route to Matched Account and Account Teams?
A: Route to Matched Account routes to the single Account Owner.
   Account Teams routes to a specific role/title/profile on the Account Team.

Q: What is an Owner Mapping?
A: A lookup table that maps an Account Owner (AE) to a follow-up rep (SDR/BDR).

Q: What happens when a Round Robin rep is paused?
A: They are temporarily skipped. Their pool position is preserved. Leads go to the next available rep.

Q: What happens when all reps in a Round Robin Pool are unavailable?
A: The Lead follows the "No Available User" fallback edge (default: End of Flow).

Q: What are the three types of User Schedules?
A: Working Hours, Vacations, Holiday Sets.

Q: Will LeanData respect User Schedules in a Scheduled Routing Job?
A: No. Scheduled Routing Jobs do not respect User Schedules by default.

Q: What is the difference between Duplicate Lead Match and Duplicate Contact Match?
A: Duplicate Lead Match = Lead vs. Leads.
   Duplicate Contact Match = Lead vs. Contacts.

Q: Can you merge records using the Routing Scheduler?
A: True. If the graph contains Merge nodes, those actions can execute.

Q: Is merging reversible in LeanData?
A: No. Merging is not reversible.

Q: What does Convert Lead create?
A: Contact (required), Account (new or matched), Opportunity (optional).

Q: What must you always run before Convert Lead?
A: Duplicate Contact Match — to avoid creating duplicate Contacts.

Q: What is required to create an Opportunity in LeanData?
A: A linked Account, a Stage, and a Close Date.

Q: What are the five recipient types for Send Notification?
A: New Owner, Previous Owner, Email Addresses, Matched Object, Additional Recipients.

Q: What is required for Slack DMs to work in LeanData Slack Integration?
A: The Salesforce email address must match the Slack email address for each user.

Q: What is the difference between Contact Router and Lead Router?
A: Contact Router handles the Contact object. Lead Router handles the Lead object.
   They run separately with separate graphs and separate Routing Insights.

Q: Does Contact Router need a Lead-to-Account Match node?
A: No. Contacts are already linked to Accounts in Salesforce.

Q: What are the four fallback edges shared by all Assignment Nodes?
A: Invalid/Inactive User, Out of User Schedule, Record Already Assigned to Owner, Next Node.
```

---

*Phase 3 Study Notes | LeanData Certification Prep*
*Covers: Assign Record, Round Robin, Route to Matched Account, Account Teams, Owner Mappings, User Schedules, Merge Duplicates, Duplicate Match Nodes, Territory Management, Convert Lead, Update Record, Create Account, Create Opportunity, Create Task, Send Notification, Slack Integration, Contact Router*
