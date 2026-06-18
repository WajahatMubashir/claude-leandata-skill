# LeanData Phase 2 Study Notes: Routing Deep Dive Part 1

## Purpose of Phase 2

Phase 1 focused on:

```text
Matching + Tagging
= Which Account does this Lead belong to?
```

Phase 2 focuses on:

```text
Routing
= Who should own this record and what should LeanData do with it?
```

LeanData Routing is built inside **FlowBuilder** using different types of nodes.

A basic routing flow looks like:

```text
Record enters LeanData
-> Entry Node starts the flow
-> Decision Nodes evaluate conditions
-> Match Nodes find related records
-> Action Nodes assign, merge, convert, update, notify, or create records
-> End of Flow
```

---

## 1. FlowBuilder

FlowBuilder is the visual canvas where LeanData routing logic is built.

It works like a flowchart:

```text
Start
-> Check conditions
-> Find related records
-> Take action
-> End
```

Each box or shape in the graph is called a **Node**.

### [GAP FILLED] FlowBuilder Interface — UI Details

When you open FlowBuilder, you are looking at a canvas with several UI components:

```text
Top Toolbar:
  - Graph name (editable)
  - Deploy button: publishes the current graph as the active version
  - Save button: saves draft without deploying
  - Undo/Redo
  - Zoom controls
  - Routing Insights button: view metrics for the deployed version of this graph

Left Node Palette:
  - All available node types organized by category
  - Drag nodes from the palette onto the canvas to add them

Canvas:
  - Where you build the graph
  - Nodes are connected by edges (arrows)
  - Drag nodes to reposition them
  - Click a node to configure it

Node Configuration Panel (right side):
  - Opens when you click a node
  - Where you set conditions, fields, users, and other node-specific settings
  - "Add Condition" adds filter rules to Decision Nodes

Edge Labels:
  - Edges are labeled with their condition (e.g., "True", "Match Found", "No Match")
  - Clicking an edge lets you rename it or add conditions

Graph Status:
  - Deployed = the active live version currently processing records
  - Draft = saved but not yet deployed (not affecting live records)
```

Memory trick:
```text
FlowBuilder = Google Slides meets if/then logic.
You drag, drop, and connect. The canvas is your whiteboard.
```

---

## 2. Node Types

LeanData Routing uses four major node categories:

```text
1. Entry Nodes
2. Decision Nodes
3. Match Nodes
4. Action Nodes
```

Memory trick:

```text
Entry Node = When should routing start?
Decision Node = Which path should the record take?
Match Node = What related record can LeanData find?
Action Node = What should LeanData do?
```

---

# 3. Entry Nodes

## What is an Entry Node?

An Entry Node is the starting point of a routing graph.

Simple definition:

```text
Entry Node = The door through which a record enters the routing graph.
```

---

## Common Entry Nodes

### New Lead Entry Node

Triggers when a brand-new Lead is created in Salesforce.

Example:

```text
Website form submitted
-> New Lead created in Salesforce
-> New Lead Entry Node fires
-> Routing starts
```

Common use cases:

```text
Demo request
Contact us form
Marketo-created Lead
Trade show import
Webinar registration import
```

---

### Updated Lead Entry Node

Triggers when an existing Lead is updated and meets the configured conditions.

Example:

```text
Existing Lead:
Status = Inquiry

Later:
Status changes to MQL

Updated Lead Entry Node fires
-> Routing starts
```

Common use cases:

```text
Lead becomes MQL
Lead score crosses threshold
Lifecycle stage changes
Lead status changes
Important field is updated
```

Important exam point:

```text
Updated Entry Nodes are for existing records.
New Entry Nodes are for newly created records.
```

### [GAP FILLED] Updated Entry Node — AND-Only Condition Logic

When you configure conditions on the Updated Entry Node (e.g., "Status changes to MQL"), **all conditions use AND logic only** — there is no OR option within the node itself.

```text
Example:
  Condition 1: Status = MQL
  Condition 2: Country = United States

This means: Lead must be Status=MQL AND Country=United States to trigger routing.
NOT: Status=MQL OR Country=United States.
```

If you need OR logic, the workaround is to use **multiple Updated Entry Nodes** — one per condition set — or use a Branch Node downstream.

```text
Incorrect assumption (common exam trap):
  "I can configure Status = MQL OR Lead Score > 100 in the Updated Entry Node"
  → NOT possible. Single Updated Entry Node only supports AND.

Correct approach:
  Updated Entry Node 1: Status = MQL
  Updated Entry Node 2: Lead Score > 100
  Both feed into the same downstream routing logic.
```

### [GAP FILLED] Updated Entry Node — API-Only Writes

If a record is updated **exclusively via API** by a non-human, non-trigger user (e.g., a backend integration writing a field silently), LeanData's Updated Entry Node may **not fire**.

```text
Why: LeanData uses Salesforce triggers to detect record updates.
     Some API-only updates bypass or do not fire the trigger LeanData listens to.

Practical implication:
  If your Marketo sync or data warehouse writes a field change via API and
  you expect that to trigger an Updated Lead Entry Node — test this first.
  It may not fire reliably depending on your Salesforce integration setup.

Debugging approach:
  If an Updated Entry Node isn't firing as expected:
  1. Check whether the update came from an API user (check the "Modified By" field)
  2. Check LeanData Audit Logs to see if the record was picked up at all
  3. Consider using Real-Time Routing or a different trigger mechanism
```

---

### New Campaign Member Entry Node

Triggers when a Lead or Contact is added to a Campaign in Salesforce.

Example:

```text
Lead added to Campaign:
Dreamforce 2025

Campaign Member Entry Node fires
-> Route to Event SDR Team
```

Certification question:

```text
You can initiate Lead Routing when a Lead is added to a specific Campaign in Salesforce.
Answer: True
```

### [GAP FILLED] Campaign Member Entry Node — Two-Layer Trigger Criteria

The Campaign Member Entry Node has two layers of criteria you can configure:

```text
Layer 1: Which Campaigns qualify?
  You can filter to specific Campaigns (by Campaign Name, Type, Status, etc.)
  Example: Only fire when Campaign Type = "Trade Show"

Layer 2: Which Campaign Members qualify?
  You can also filter on Campaign Member fields (e.g., Campaign Member Status)
  Example: Only fire when Campaign Member Status = "Attended" (not just "Registered")
```

This two-layer filtering is what makes Campaign Member Entry Nodes powerful:

```text
Without Layer 2:
  Every new Campaign Member (Registered, Attended, No Show, etc.) triggers routing

With Layer 2:
  Only Campaign Members with Status = "Attended" trigger routing
  → Avoids routing people who registered but never showed up
```

Practical example:

```text
Webinar Campaign
  Layer 1: Campaign Type = Webinar
  Layer 2: Campaign Member Status = Attended

Result: Only attendees get routed. Registrants who didn't attend do not trigger routing.
```

Memory trick:
```text
Two-layer = Which Campaign + Which behavior within that Campaign.
```

---

### New Activity Entry Node

Triggers when a new Activity is created for a record.

Activities can include:

```text
Task
Call
Meeting
Email activity
Logged activity
```

Example:

```text
New task created on Lead
-> New Activity Entry Node fires
-> Routing starts
```

Certification question:

```text
You can initiate Lead Routing when a New Activity is created for that Lead.
Answer: True
```

---

## New vs Updated Entry Node

| Entry Node | Starts When | Example |
|---|---|---|
| New Entry Node | Record is created | New demo request Lead |
| Updated Entry Node | Existing record changes | Lead becomes MQL |

Memory trick:

```text
New = Created
Updated = Changed
```

---

# 4. Decision Nodes

## What is a Decision Node?

A Decision Node asks a question and sends the record down a path based on the answer.

Simple definition:

```text
Decision Node = IF/THEN logic in LeanData.
```

---

## True/False Node

A True/False Node has two possible outcomes:

```text
True
False
```

Example:

```text
Question:
Is Country = United States?

True:
Route to US Team

False:
Route to International Team
```

Another example:

```text
Question:
Is Score greater than 100?

True:
Send to SDR

False:
End flow or send to nurture
```

---

## Branch Node

A Branch Node supports multiple paths.

Example:

```text
Country
- United States -> US SDR Team
- Canada -> Canada SDR Team
- United Kingdom -> UK SDR Team
- Default -> Global Queue
```

Branch Nodes are useful when there are more than two possible outcomes.

---

## Branch Node Evaluation Order

Branch Nodes evaluate edges from top to bottom.

The first matching edge wins.

Example:

```text
Edge 1: Score greater than 100
Edge 2: Lead Source equals Web
Edge 3: Country equals United States
Default: End of Flow
```

Lead:

```text
Score = 150
Lead Source = Web
Country = United States
```

This Lead matches all three conditions, but it follows:

```text
Edge 1
```

because Edge 1 is first.

Certification memory trick:

```text
Branch Node = First Match Wins
```

---

## Default Edge

The Default Edge is used when no other edge condition matches.

Example:

```text
Edge 1: Country = United States
Edge 2: Country = Canada
Default: International Queue
```

If Country = Germany:

```text
Default edge is followed.
```

---

## Hold Until Node

A Hold Until Node pauses a record until a condition or time is met.

Example:

```text
Wait until:
Lead Score > 50
```

or:

```text
Wait until:
Tomorrow at 9 AM
```

Simple definition:

```text
Hold Until = Pause routing until something becomes true.
```

---

# 5. Match Nodes

## What is a Match Node?

A Match Node searches Salesforce for a related record.

Simple definition:

```text
Match Node = Find a related record before deciding what to do.
```

Match Nodes are routing detectives.

A Lead enters the graph:

```text
Lead arrives
-> Match Node searches Salesforce
-> Related record found or not found
-> Routing continues
```

---

## Lead-to-Account Match Node (L2A)

### What it does

Finds the Account that a Lead belongs to.

Question it answers:

```text
Which Account does this Lead belong to?
```

Example:

```text
Lead:
sarah@microsoft.com

Matched Account:
Microsoft
```

Common routing pattern:

```text
New Lead
-> Lead-to-Account Match
-> Matched Account found?
-> Route to Matched Account Owner
```

Memory trick:

```text
L2A = Find the company Account.
```

---

## Lead-to-Opportunity Match Node (L2O)

### What it does

Finds an Opportunity related to the Lead.

Question it answers:

```text
Does this Lead belong to an existing Opportunity?
```

Example:

```text
Lead:
Sarah at Microsoft

Opportunity:
Microsoft Renewal Opportunity
Owner = Mike
```

Routing result:

```text
Route Lead to Opportunity Owner
```

Use case:

```text
If an open deal already exists, route the Lead to the person managing that deal.
```

Memory trick:

```text
L2O = Find the active deal.
```

### [GAP FILLED] L2O Requires L2A Upstream

L2O does **not** operate independently. It requires the Lead to already be matched to an Account first.

```text
Why: LeanData finds Opportunities by going through the matched Account.
     L2O looks for Opportunities on the Account that was matched by L2A.

Correct flow:
  New Lead Entry Node
  → L2A (Lead-to-Account Match)
  → L2O (Lead-to-Opportunity Match)   ← needs L2A to have run first
  → Route to Opportunity Owner

Incorrect assumption (common exam trap):
  "I can add an L2O node without L2A and it will find the Opportunity"
  → NOT true. Without L2A upstream, L2O has no Account context to search on.
```

Memory trick:
```text
L2O depends on L2A. Account first, then Opportunity.
Think of it like: find the company (L2A), then find the deal at that company (L2O).
```

---

## Lead-to-Lead Match Node (L2L / Related Lead)

### What it does

Finds other Leads related to the current Lead.

Question it answers:

```text
Are there other Leads related to this Lead?
```

Example:

```text
Current Lead:
Sarah at Microsoft

Related Leads:
John at Microsoft
Mike at Microsoft
```

Certification question:

```text
The Lead-to-Lead Match Node will:
Find related Leads.
```

Memory trick:

```text
L2L = Find similar or related Leads.
```

---

## Duplicate Lead Match Node

### What it does

Checks whether the current Lead is a duplicate of another Lead.

Question it answers:

```text
Does this Lead already exist as another Lead?
```

Example:

```text
New Lead:
john@google.com

Existing Lead:
john@google.com

Result:
Duplicate Lead found
```

Possible actions after this:

```text
Merge duplicate Lead
Route to duplicate Lead owner
Update Lead
End flow
```

Memory trick:

```text
Duplicate Lead Match = Lead-to-Lead duplicate check.
```

---

## Duplicate Contact Match Node

### What it does

Checks whether the Lead already exists as a Contact.

Question it answers:

```text
Does this Lead already exist as a Contact?
```

Example:

```text
Lead:
sarah@microsoft.com

Existing Contact:
sarah@microsoft.com

Result:
Duplicate Contact found
```

Possible actions after this:

```text
Convert Lead
Route to Contact Owner
Merge duplicate Contact
End flow
```

Memory trick:

```text
Duplicate Contact Match = Lead already exists as a Contact.
```

---

## Difference Between Duplicate Lead and Duplicate Contact

| Node | Checks Against |
|---|---|
| Duplicate Lead Match | Lead against other Leads |
| Duplicate Contact Match | Lead against Contacts |

Certification memory:

```text
Duplicate Lead = Lead already exists as Lead.
Duplicate Contact = Lead already exists as Contact.
```

---

## Related Activity Match Node

### What it does

Finds Activities related to the record.

Activities can include:

```text
Tasks
Calls
Emails
Meetings
Logged activities
```

Question it answers:

```text
Who recently worked this record?
```

Example:

```text
Lead has recent meeting activity owned by Mike
-> Route Lead to Mike
```

Memory trick:

```text
Related Activity Match = Find recent activity or activity owner.
```

---

## Campaign Member Based Routing

### What it does

Routes based on Campaign Member information.

Question it answers:

```text
Which Campaign brought this person in?
```

Example:

```text
Campaign = Webinar
-> Route to Inbound SDR Team

Campaign = Trade Show
-> Route to Event SDR Team
```

Certification point:

```text
Lead Routing can start when a Lead is added to a specific Campaign.
Answer: True
```

Memory trick:

```text
Campaign Routing = Route based on marketing campaign context.
```

---

## Get Records Node / Related Object Based Routing

### What it does

Finds records from standard or custom Salesforce objects related to the current record.

This is broader than classic Match Nodes.

It can retrieve records like:

```text
Cases
Subscriptions
Assets
Projects
Custom Objects
Related Accounts
Related Opportunities
```

Example:

```text
Lead belongs to a company with an active subscription
-> Get Subscription record
-> Route to Subscription Owner
```

Memory trick:

```text
Get Records = Find almost any related Salesforce object.
```

### [GAP FILLED] Get Records — Collection Mode and Math/String Functions

Get Records has two operating modes:

```text
Mode 1: Single Record Mode
  → Returns one record (the best match based on your criteria)
  → Works like other Match Nodes

Mode 2: Collection Mode
  → Returns multiple records as a collection
  → Lets you run aggregate functions across the collection
```

**Collection Mode aggregate functions:**

```text
Numeric functions:
  SUM(field)    → Total of all values in the collection
  AVG(field)    → Average value across all records
  MIN(field)    → Smallest value in the collection
  MAX(field)    → Largest value in the collection
  COUNT()       → Number of records in the collection

String/text functions:
  CONCAT(field) → Combine text values from multiple records
  REPEAT(field) → Repeat a value N times
```

Practical example:

```text
Scenario: Route Lead based on total ARR of the matched Account

Get Records: Opportunity (Collection Mode)
  → Stage = Closed Won
  → Account = Matched Account

Calculate: SUM(Amount) → store in Variable: Total ARR

Decision Node:
  Total ARR > $100,000 → Enterprise AE Team
  Total ARR > $10,000 → Mid-Market AE Team
  Default → SMB Queue
```

Memory trick:
```text
Collection Mode = Get multiple records + do math on them.
Single Mode = Get one record + use its fields.
```

---

## Match Node Cheat Sheet

| Match Node | Main Purpose |
|---|---|
| Lead-to-Account | Find matched Account |
| Lead-to-Opportunity | Find related Opportunity (requires L2A upstream) |
| Lead-to-Lead | Find related Leads |
| Duplicate Lead Match | Find duplicate Lead |
| Duplicate Contact Match | Find existing Contact |
| Related Activity Match | Find related Activity |
| Campaign Member Routing | Route based on Campaign |
| Get Records | Retrieve related standard/custom object records (single or collection) |

---

# 6. Action Nodes

## What is an Action Node?

Action Nodes actually do something.

Everything before an Action Node is usually evaluation:

```text
Check condition
Find match
Decide path
```

Action Nodes perform the work:

```text
Assign record
Merge record
Convert Lead
Create Task
Send notification
Update fields
Create records
```

Simple definition:

```text
Action Node = The node that takes action.
```

---

## Action Node Categories

### A. Route Record to a User

These nodes assign ownership.

Examples:

```text
Assign Record
Route to Territory
Round Robin
```

---

### Assign Record

Assigns a record directly to a specific user or queue.

Example:

```text
Lead
-> Assign to John Smith
```

---

### Route to Territory

Routes based on territory logic.

Example:

```text
United States -> US SDR Team
Canada -> Canada SDR Team
Germany -> EMEA SDR Team
```

---

### Round Robin

Distributes records fairly across a group of users.

Example:

```text
Lead 1 -> John
Lead 2 -> Sarah
Lead 3 -> Mike
Lead 4 -> John
```

Memory trick:

```text
Round Robin = Fair rotation.
```

---

### B. Route Record to a User from a Matched Record

These nodes use the owner of a matched record.

Examples:

```text
Route to Matched Account
Route to Matched Lead
Route to Matched Opportunity
Route to Duplicate Lead
Route to Duplicate Contact
Route to Matched Activity
Route to Matched Campaign Member
```

---

### Route to Matched Account

Most common enterprise routing pattern.

Example:

```text
Lead matches Microsoft Account
Microsoft Account Owner = Sarah
-> Lead assigned to Sarah
```

Memory trick:

```text
Route to Matched Account = Give Lead to Account Owner.
```

---

### Route to Matched Opportunity

Example:

```text
Lead matches open Opportunity
Opportunity Owner = Mike
-> Lead assigned to Mike
```

Use case:

```text
Do not send an active-deal Lead to a random SDR.
Send it to the existing Opportunity Owner.
```

---

### Route to Duplicate Contact

Example:

```text
Lead matches existing Contact
Contact Owner = Emma
-> Lead assigned to Emma
```

---

### C. Merge or Convert Record to a Matched Record

These nodes clean up duplicate records or convert Leads.

Examples:

```text
Merge Duplicate Lead
Merge Duplicate Contact
Convert Lead
```

---

### Merge Duplicate Lead

Merges a duplicate Lead into the matched duplicate Lead.

Example:

```text
New duplicate Lead found
-> Merge Duplicate Lead
```

---

### Merge Duplicate Contact

Merges duplicate Contact records.

Example:

```text
Duplicate Contact found
-> Merge Duplicate Contact
```

---

### Convert Lead

Converts a Lead into Salesforce Account/Contact/Opportunity structure.

Example:

```text
Qualified Lead
-> Convert Lead
-> Contact created or matched
```

---

### D. Create a New Record

These nodes create new Salesforce records.

Examples:

```text
Create Account
Create Task
Create Opportunity
```

---

### Create Account

Example:

```text
No matched Account found
-> Create new Account
```

---

### Create Task

Example:

```text
Lead assigned to SDR
-> Create follow-up task
```

---

### Create Opportunity

Example:

```text
Enterprise demo request
-> Create Opportunity
```

---

### E. Other Actions

Examples:

```text
Update Lead
Send Notification
Add Campaign Member
Set Variable
```

---

### Update Lead

Updates fields on the Lead.

Example:

```text
Set Lead Status = Routed
Set Routing Notes = Sent to SDR
```

---

### Send Notification

Sends a notification through supported channels.

Examples:

```text
Email notification
Slack notification
Microsoft Teams notification
```

---

### Add Campaign Member

Adds a Lead or Contact to a Salesforce Campaign.

Example:

```text
Lead submitted demo form
-> Add Campaign Member:
Demo Request Campaign
```

---

### Set Variable

Stores a temporary value during the routing flow.

Covered in detail in the Variables section.

---

### Partner Platform Actions / Integrations

LeanData can also take actions through integrations.

Examples shown in training material:

```text
Outreach: Add to Sequence
Slack: Send Notification
Salesloft: Add to Cadence
Microsoft Teams: Send Notification
Salesforce Sales Engagement: Add to Sales Cadence
Kronologic: Book Meeting with AI
Sendoso: Add Prospect to Touch
```

---

# 7. Variables in Routing

## What is a Variable?

A Variable is temporary data stored during a routing graph execution.

Simple definition:

```text
Variable = Temporary sticky note LeanData carries while routing a record.
```

Example:

```text
Lead enters graph
-> Set Territory Variable = Canada
-> Use Territory Variable later
-> Graph ends
-> Variable disappears
```

---

## Variables vs Salesforce Fields

| Type | Stored Permanently? | Visible Later in Salesforce? |
|---|---|---|
| Salesforce Field | Yes | Yes |
| Variable | No | No |

Memory trick:

```text
Salesforce Field = Database
Variable = Sticky note
```

---

## Why Use Variables?

Variables help reduce repeated logic.

Without Variables:

```text
Check Country
Check Country again
Check Country again
```

With Variables:

```text
Check Country once
-> Store Territory Variable
-> Use Territory Variable later
```

---

## Common Variable Use Cases

Variables can store:

```text
Territory
Segment
Region
Owner
Matched Account Owner
Matched Opportunity Owner
Campaign type
Routing decision
Temporary calculated value
```

---

## Set Variable Node

The Set Variable Node is the dedicated action used to store or update a variable.

Example:

```text
Set Variable:
Routing Segment = Enterprise
```

Certification question:

```text
Variables can only be stored using a Set Variable Node.
Answer: False
```

Reason:

```text
Set Variable is the dedicated variable action, but variables can also be populated or used through routing context and node outputs.
```

---

## [GAP FILLED] Variables — Deeper Coverage

### Variable Types

LeanData variables support multiple data types:

```text
Text:    Store string values (e.g., "Enterprise", "West Coast")
Number:  Store numeric values (e.g., 1, 100.5)
Boolean: Store True/False values
User:    Store a Salesforce User ID reference (for ownership assignment)
Record:  Store a reference to a matched Salesforce record
```

### Variable Scope and Lifecycle

```text
Created when: A Set Variable Node executes during routing
Exists during: The entire duration of that routing graph execution
Destroyed when: The routing execution ends (End of Flow)

Variables do NOT persist:
  - Between different records
  - Between different routing graph executions
  - Between different graph deployments
  - After the routing session ends
```

### Where Variables Can Be Used

Once set, a Variable can be referenced in:

```text
- Decision Node conditions: "If Variable = Enterprise, take this path"
- Action Nodes: "Assign to User stored in Variable"
- Update Record Nodes: "Set Lead field = Variable value"
- Notification Nodes: "Include Variable value in notification message"
```

### Variable vs Match Node Output

A common question: when should you use a Variable vs just using a Match Node output directly?

```text
Use a Variable when:
  → You need the value in multiple places downstream
  → You perform a calculation or condition check first
  → The value comes from aggregating Get Records (Collection Mode)

Use a Match Node output directly when:
  → You only need the matched record once, right after the Match Node
  → You're simply routing to the matched owner in the very next step
```

### Multiple Variables

You can set multiple Variables in a single routing graph:

```text
Variable 1: Segment = Enterprise
Variable 2: Region = West Coast
Variable 3: Matched Account Owner = Sarah
```

All three can be used independently downstream in the same graph execution.

Memory trick:
```text
Variable = A named box you can put a value in and pull it out later.
The box disappears when the routing ends.
```

---

# 8. Routing Scheduler / One-Time Routing

## What is Routing Scheduler?

Routing Scheduler lets you run records through a routing graph in bulk.

It is used for One-Time Routing or Scheduled Routing.

Simple definition:

```text
Routing Scheduler = Bulk executor for routing graphs.
```

---

## One-Time Routing

One-Time Routing manually sends selected existing records through a routing graph one time.

This is the routing equivalent of One-Time Tagging.

Phase 1:

```text
One-Time Tagging = Re-run matching and tagging
```

Phase 2:

```text
One-Time Routing = Re-run routing graph
```

---

## Common Use Cases for One-Time Routing

Use One-Time Routing when:

```text
Records existed before LeanData
Routing logic changed
Territory ownership changed
SDR teams changed
Backfill routing is needed
A special event list needs routing
Records need to be processed in bulk
```

---

## How One-Time Routing Works

Typical steps:

```text
Choose Routing Graph
-> Choose Entry Node / Entry Edge
-> Select records using CSV or SOQL
-> Run now or schedule
-> LeanData processes records through graph
```

---

## Entry Edge in Routing Scheduler

You do not have to use the New Lead Entry Node.

Certification question:

```text
When selecting an entry edge for your Routing Scheduler job for Lead Router, you must use the New Lead Entry Node.
Answer: False
```

Reason:

```text
You choose the Entry Node or Entry Edge that contains the logic you want to run.
```

Example:

```text
If the logic is under Updated Lead Entry Node,
choose Updated Lead.
```

---

## Can Routing Scheduler Merge Records?

Certification question:

```text
You can merge records using the Routing Scheduler tool.
Answer: True
```

Reason:

```text
Routing Scheduler runs the routing graph.
If the graph contains Merge Action Nodes, those actions can execute.
```

Example:

```text
Routing Scheduler
-> Duplicate Lead Match
-> Merge Duplicate Lead
```

---

## User Schedules in Scheduled Routing Jobs

Certification question:

```text
Will LeanData respect User Schedules in a Scheduled Routing Job?
Answer: No / False
```

Reason:

```text
Scheduled Routing Jobs are bulk processing jobs.
They execute the routing graph and do not respect user availability schedules in the same way live routing can.
```

Memory trick:

```text
Real-time routing may consider schedules.
Scheduled Routing ignores user schedules.
```

---

## [GAP FILLED] Routing Scheduler — Per-Job Action Overrides

When setting up a Routing Scheduler job, you can configure **per-job overrides** that change how certain actions behave for that specific job run.

The three main per-job overrides are:

```text
1. Disable Notifications
   → Prevents Send Notification nodes from firing during this job
   → Use case: Running a large backfill at night — don't alert reps for 10,000 records

2. Disable User Schedules
   → Overrides Out-of-Schedule behavior for this job run
   → Records will route even if reps are outside their working hours
   → Use case: A business-critical backfill job that must run now

3. Disable Merging
   → Prevents Merge nodes from executing during this job
   → Records pass through Merge nodes without actually merging
   → Use case: Testing routing logic without accidentally merging records
```

Why these matter:

```text
A routing graph built for live routing may have notifications and merging enabled.
Running that same graph as a bulk Scheduled Routing job without overrides could:
  - Spam 1,000 reps with assignment notifications
  - Merge thousands of records in bulk (hard to undo)
  - Route records outside business hours

Per-job overrides let you run the same graph safely in bulk mode.
```

Certification note:
```text
Per-job overrides do NOT change the routing graph permanently.
They only affect that one job run.
```

---

# 9. Routing Insights

## What is Routing Insights?

Routing Insights shows performance and debugging information for a routing graph.

Simple definition:

```text
Routing Insights = Analytics/debugging view for LeanData routing.
```

It can show:

```text
How many records passed each node
Which nodes succeeded
Which nodes failed
Where records got stuck
Where records ended
How many records are pending
```

---

## Routing Insights Colors

Common visual indicators:

```text
Green = Action Success
Red = Action Failure
Orange = Pending
Blue = End of Flow
Mixed Green/Red = Some successes and some failures
```

---

## Why Routing Insights Matters

It helps identify:

```text
Broken paths
Wrong conditions
Failed actions
Routing bottlenecks
Unexpected record behavior
Unused branches
```

Example:

```text
500 records entered graph
-> 450 went to Round Robin
-> 50 ended early
```

Routing Insights helps you find why those 50 ended early.

---

## [GAP FILLED] Routing Insights — Scheduled Routing Creates Separate Deployments

Every time a Scheduled Routing job runs, it appears as a **separate entry** in Deployment History.

```text
Example:
  You have a nightly Routing Scheduler job called "MQL Backfill"
  It runs Monday, Tuesday, and Wednesday nights

  In Deployment History, you will see:
  Row 1: MQL Backfill — Monday run — 245 records
  Row 2: MQL Backfill — Tuesday run — 189 records
  Row 3: MQL Backfill — Wednesday run — 312 records
```

Why this matters:

```text
You can review performance and outcomes per individual job run.
If Wednesday's run had more failures than Monday's, you can drill into just that run.
This makes Routing Insights useful for troubleshooting Scheduled Routing job quality.
```

Certification note:
```text
"If a Routing Scheduler job ran 5 times, how many rows appear in Deployment History?"
Answer: 5 — one per job run.
```

---

# 10. Important Phase 2 Certification Questions

## Question 1

You can initiate Lead Routing when a Lead is added to a specific Campaign in Salesforce.

Answer:

```text
True
```

---

## Question 2

Variables can only be stored using a Set Variable Node.

Answer:

```text
False
```

---

## Question 3

You can initiate Lead Routing when a New Activity is created for that Lead.

Answer:

```text
True
```

---

## Question 4

The Lead-to-Lead (L2L) Match Node will:

Answer:

```text
Find related Leads.
```

---

## Question 5

If a Lead matches multiple Branch Node edges, which edge will it follow?

Answer:

```text
The first matching edge from top to bottom.
```

Example:

```text
Edge 1: Score > 100
Edge 2: Lead Source = Web
Edge 3: Country = United States
```

Lead:

```text
Score = 150
Lead Source = Web
Country = United States
```

Result:

```text
Edge 1
```

---

## Question 6

When selecting an entry edge for Routing Scheduler, must you use the New Lead Entry Node?

Answer:

```text
False
```

---

## Question 7

Can you merge records using Routing Scheduler?

Answer:

```text
True
```

---

## Question 8

Will LeanData respect User Schedules in a Scheduled Routing Job?

Answer:

```text
No / False
```

---

## [GAP FILLED] Additional Cert Questions

## Question 9

Can you configure OR logic between two conditions in a single Updated Lead Entry Node?

Answer:

```text
No. Updated Entry Node conditions use AND logic only.
To achieve OR logic, use multiple Updated Entry Nodes or a Branch Node downstream.
```

---

## Question 10

Does the Lead-to-Opportunity (L2O) Match Node require a Lead-to-Account (L2A) Match Node to have run first?

Answer:

```text
Yes. L2O requires L2A upstream. L2O finds Opportunities through the matched Account.
Without L2A, L2O has no Account context to search on.
```

---

## Question 11

You run a Routing Scheduler job 4 times using the same graph. How many rows appear in Deployment History?

Answer:

```text
4 — one row per scheduled routing job run.
```

---

## Question 12

You want to run a bulk Routing Scheduler job but don't want reps to receive assignment notifications. What should you configure?

Answer:

```text
Enable the "Disable Notifications" per-job override in the Routing Scheduler job settings.
```

---

# 11. Core Routing Flow Examples

## Basic Inbound Lead Routing

```text
New Lead Entry Node
-> Lead-to-Account Match
-> Matched Account found?
   - Yes -> Route to Matched Account Owner
   - No -> Round Robin to SDR Team
-> Create Task
-> Send Notification
-> End of Flow
```

---

## MQL Re-Routing Flow

```text
Updated Lead Entry Node
Condition: Lead Status becomes MQL
-> Decision Node: Country = United States?
   - True -> US SDR Round Robin
   - False -> International SDR Round Robin
-> Update Lead Status = Routed
-> End of Flow
```

---

## Duplicate Lead Handling Flow

```text
New Lead Entry Node
-> Duplicate Lead Match
-> Duplicate found?
   - Yes -> Merge Duplicate Lead
   - No -> Continue routing
-> End
```

---

## Existing Customer / Account Owner Routing

```text
New Lead Entry Node
-> Lead-to-Account Match
-> Matched Account found?
   - Yes -> Route to Matched Account Owner
   - No -> Round Robin
-> Send Notification
-> End
```

---

## Campaign-Based Event Routing

```text
New Campaign Member Entry Node
Campaign = Trade Show
-> Decision Node: Campaign Type
   - Trade Show -> Event SDR Team
   - Webinar -> Webinar SDR Team
   - Default -> Inbound SDR Team
-> Create Follow-Up Task
-> End
```

---

## Activity-Based Routing

```text
New Activity Entry Node
-> Related Activity Match
-> Route to Matched Activity Owner
-> Send Notification
-> End
```

---

## [GAP FILLED] ARR-Based Routing with Get Records Collection Mode

```text
New Lead Entry Node
-> L2A (Lead-to-Account Match)
-> Get Records: Opportunities (Collection Mode)
   Filter: Stage = Closed Won, Account = Matched Account
   Calculate: SUM(Amount) → Variable: Total ARR
-> Decision Node:
   - Total ARR > $100,000 → Enterprise AE Assignment
   - Total ARR > $10,000 → Mid-Market AE Assignment
   - Default → SDR Round Robin
-> Send Notification
-> End of Flow
```

---

# 12. Beginner-Friendly Mental Model

Think of LeanData Routing as an airport.

```text
Entry Node = Passenger enters airport
Decision Node = Security asks questions
Match Node = System checks passport/history
Action Node = Passenger is sent to gate
Routing Insights = Airport control tower dashboard
Variables = Temporary boarding notes
Routing Scheduler = Bulk processing for many passengers
```

---

# 13. Phase 2 Quick Memory Sheet

```text
Routing = Decide ownership/action

FlowBuilder = Routing canvas (visual node editor, deploy vs save distinction)

Node = Step in the routing graph

Entry Node = Starts routing

New Entry Node = Record created

Updated Entry Node = Existing record changed
  → AND logic only (not OR)
  → API-only writes may not trigger reliably

Campaign Member Entry = Lead/Contact added to Campaign
  → Two-layer criteria: which Campaign + which Campaign Member status

New Activity Entry = New activity triggers routing

Decision Node = IF/THEN logic

True/False Node = Two paths

Branch Node = Multiple paths

Branch Node Rule = First Match Wins

Default Edge = Used when no conditions match

Hold Until = Pause until condition/time

Match Node = Find related record

L2A = Find Account

L2O = Find Opportunity (requires L2A upstream — needs matched Account first)

L2L = Find related Leads

Duplicate Lead Match = Find duplicate Lead

Duplicate Contact Match = Find existing Contact

Related Activity Match = Find activity/owner

Campaign Routing = Route based on Campaign

Get Records = Find related Salesforce/custom object records
  → Single Mode: one record
  → Collection Mode: multiple records with SUM/AVG/MIN/MAX/COUNT/CONCAT/REPEAT

Action Node = Do something

Assign Record = Assign to user/queue

Route to Territory = Assign by territory

Round Robin = Fair distribution

Route to Matched Account = Assign to Account Owner

Route to Matched Opportunity = Assign to Opportunity Owner

Merge Duplicate Lead = Clean duplicate Lead

Merge Duplicate Contact = Clean duplicate Contact

Convert Lead = Convert Lead to Contact/Account/Opportunity

Create Task = Make follow-up task

Create Account = Make new Account

Create Opportunity = Make new Opportunity

Update Lead = Change Lead fields

Send Notification = Alert user/team

Add Campaign Member = Add to Campaign

Set Variable = Store temporary value

Variable = Temporary sticky note (exists only during routing execution)
  → Types: Text, Number, Boolean, User, Record
  → Used in: Decision Nodes, Assign Nodes, Update Nodes, Notifications

Salesforce Field = Permanent storage

Routing Scheduler = Bulk routing tool
  → Per-job overrides: Disable Notifications, Disable User Schedules, Disable Merging

One-Time Routing = Run existing records through graph once

Scheduled Routing = Run records through graph on schedule
  → Each run = separate row in Deployment History
  → Does NOT respect User Schedules

Routing Insights = Debugging and analytics for routing graphs
  → Each scheduled job run shows as separate deployment
  → Bubble click → Audit Logs for those records
```

---

# 14. Phase 2 Summary

LeanData Routing is the system that decides what happens to a record after it enters Salesforce or after an important update occurs.

The most important concepts are:

```text
Entry Nodes start the process.
Decision Nodes choose paths.
Match Nodes find related records.
Action Nodes perform assignments or updates.
Variables store temporary values.
Routing Scheduler runs records through routing in bulk.
Routing Insights helps debug and monitor the graph.
```

If Phase 1 was about:

```text
Who does this Lead belong to?
```

Phase 2 is about:

```text
What should happen to this Lead now?
```

That is the core of LeanData Routing.
