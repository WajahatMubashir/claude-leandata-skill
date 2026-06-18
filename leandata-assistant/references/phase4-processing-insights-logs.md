# LeanData Phase 4 Study Notes: Processing, Insights & Audit Logs

## Purpose of Phase 4

Phases 1–3 covered how LeanData decides what to do with a record. Phase 4 covers:

```text
How does LeanData actually process records?
How do you see what happened and why?
How do you debug when something goes wrong?
```

Three tools answer these questions:

```text
1. Real-Time Routing vs CCIO Batch Processing → HOW records get processed
2. Routing Insights & Deployment History     → WHERE records went in the graph
3. Routing Audit Logs                        → WHAT happened to each individual record
```

---

# 1. Real-Time Routing vs CCIO Batch Processing

## The Core Question

When a record enters LeanData, it needs to be processed — matched, tagged, routed. There are two ways LeanData can do this:

```text
Option A: Real-Time Routing
= Process instantly, inside the Salesforce trigger, right when the record is saved

Option B: CCIO Batch Processing
= Queue the record, process it in the next background batch job
```

---

## What Is CCIO Batch Processing?

CCIO stands for **Continuous Clean Incremental Operation**.

Think of it as a background job that runs constantly, picking up queued records and processing them through LeanData.

```text
Record created or updated
→ LeanData creates a CCIO (queue item)
→ Next batch job picks it up
→ Record is processed
→ Done (minutes later, not instantly)
```

**This is the default.** If Real-Time Routing is not enabled, all records go through CCIO.

Memory trick:
```text
CCIO = The postal service. Records are picked up and delivered in batches.
Real-Time = Hand delivery. Record is routed the moment it arrives.
```

---

## What Is Real-Time Routing?

Real-Time Routing processes records **inside the Salesforce trigger** — meaning the record is matched, tagged, and routed at the exact moment it is saved.

```text
Record saved in Salesforce
→ LeanData fires in-trigger
→ Record processed instantly
→ Owner assigned before the page even finishes loading
```

Key point: If Real-Time Routing **can't** process the record in-trigger (e.g., too many other processes running), it automatically falls back to CCIO batch. You don't need to configure anything special for the fallback — it happens automatically.

---

## Benefits of Real-Time Routing

```text
1. Speed to Lead: Reps get assigned records instantly — no lag
2. Existing graphs work as-is: No changes to FlowBuilder needed
3. Scales the batch queue: Fewer records need batching = faster overall processing
4. Audit Logs and Routing Insights both work for real-time routed records
```

---

## Modified By: Who Owns the Change?

This is a common exam gotcha:

```text
Real-Time Routing:
→ Record is "Modified By" the USER who triggered the save action
(e.g., the Marketo sync user, a rep who edited the Lead, an API user)

CCIO Batch Processing:
→ Record is "Modified By" the LeanData Integration User
```

Why it matters: If you are auditing Salesforce records and wondering who changed a field, the answer differs depending on which processing mode ran.

---

## Which Records Are Eligible for Real-Time Routing?

| Scenario | Real-Time Eligible? |
|---|---|
| Single record inserted | Yes |
| Single record updated | Yes |
| Bulk insert (above threshold) | No → falls back to CCIO |
| Bulk update (above threshold) | No → falls back to CCIO |
| Record hits a Create Node (Account/Opp/Task) | No → falls back to CCIO |
| Record hits a Convert Lead Node | No → falls back to CCIO |
| Record hits a Duplicate Merging Node | No → falls back to CCIO |
| Record causes an error | No → falls back to CCIO |
| Recursive routing (LeanData change triggers routing again) | No → falls back to CCIO |

Memory trick:
```text
If it creates, converts, merges, errors, or comes in bulk → CCIO.
Everything else → eligible for Real-Time (but not guaranteed).
```

---

## Which LeanData Features Support Real-Time Routing?

```text
✅ Tagging
✅ All Match Nodes (across all objects)
✅ All Assign/Route Nodes (Round Robin, Territory, Account Owner, etc.)
✅ Custom Objects via Any Object Routing
```

Note: Eligible doesn't mean guaranteed. Other Apex processes running in-trigger may prevent real-time processing.

---

## Enabling Real-Time Routing

Real-Time Routing is **off by default**.

```text
Path: LeanData Dashboard → Admin → Settings → Advanced
      → Real-Time Routing & Tagging → Edit Settings
```

Settings you configure:

```text
Object: Which objects should trigger Real-Time Routing
        (all purchased Router Objects + trigger objects like Campaign Member)

Trigger Types:
  - New Records: fire on insert
  - Updated Records: fire on update (when Update Entry Node conditions are met)

Routing Threshold: How many records can be processed at once in Real-Time
  - Default: 5
  - Higher = higher risk of Apex CPU timeout
  - Lower this value if you see timeout errors
```

---

## Disabling Real-Time Routing Per User, Profile, or Org

Sometimes you want Real-Time Routing enabled for most users but disabled for specific ones (e.g., a data import user that does bulk updates).

The priority hierarchy is:

```text
Most specific wins:
User-Level > Profile-Level > Org-Level > Default (enabled if no setting exists)
```

Example table from LeanData docs:

| User | User Setting | Profile Setting | Org Setting | Result |
|---|---|---|---|---|
| User A | Enabled | Disabled | Disabled | Enabled (user wins) |
| User B | None | Disabled | Enabled | Disabled (profile wins) |
| User C | None | None | Disabled | Disabled (org wins) |
| User D | None | None | None | Enabled (default) |

**How to disable for a specific User or Profile:**

```text
Path: Salesforce Setup → Custom Settings
      → Real-Time Routing Setting → Manage
      → Click New (individual/profile level)
      → Enter "0" for each object trigger you want to disable
      → Save
```

Note: The New button at the top of the page is for Org-level settings. Use the lower section for User/Profile-level settings.

---

## How to Identify Real-Time Routing in Audit Logs

If a record was processed via Real-Time Routing, the Audit Log for that record will display a **special icon** next to the entry, indicating instant processing.

---

## API Usage Impact

Real-Time Routing has **no impact** on your Salesforce API usage.

---

## Partner Integrations with Real-Time Routing

LeanData will execute routing actions instantly for real-time records, but any downstream actions that require an API call (e.g., adding to Outreach sequence, Salesloft cadence) are still subject to the time those integrations take to respond.

---

## Cert Quick Reference: Real-Time Routing

```text
Q: Is Real-Time Routing enabled by default?
A: No. Disabled by default.

Q: What happens if Real-Time can't process a record in-trigger?
A: Automatically falls back to CCIO batch. No config needed.

Q: Who is "Modified By" for a real-time routed record?
A: The User who triggered the save action (NOT the LeanData Integration User).

Q: Who is "Modified By" for a CCIO batch processed record?
A: The LeanData Integration User.

Q: Can bulk inserts use Real-Time Routing?
A: No. Falls back to CCIO.

Q: Can Convert Lead records use Real-Time Routing?
A: No. Falls back to CCIO.

Q: Can Create Account/Opportunity/Task records use Real-Time Routing?
A: No. Falls back to CCIO.

Q: What is the default Routing Threshold?
A: 5. Lower it if you see Apex CPU timeouts.

Q: If User D has no settings at any level, is Real-Time enabled for them?
A: Yes. No setting = enabled by default.
```

---

# 2. Routing Insights & Deployment History

## What These Tools Are

These two tools answer different but related questions:

```text
Deployment History:
"Give me a list of all versions of my routing graph that have been deployed,
 and tell me how many records each version processed."

Routing Insights:
"Show me the actual graph from one of those deployments, with a visual
 breakdown of how many records went through each node."
```

They work together. Deployment History is the list. Routing Insights is the drill-down.

Memory trick:
```text
Deployment History = Library catalog of all graph versions
Routing Insights = Opening one book and reading it
```

---

## Definitions

```text
Deployment:
= One saved/published version of a routing graph. Every time you deploy a
  new graph, a new deployment is created.

Deployment History:
= The chronological list of all deployments for a given Router object,
  with record processing metrics per deployment.

Routing Insights:
= The non-editable visual view of a specific deployment's FlowBuilder graph,
  with metric bubbles showing record counts at each node.
```

---

## Accessing Deployment History and Routing Insights

```text
Path: LeanData Dashboard → Routing → [Object, e.g. Lead]
      → Routing Insights & Deployment History
```

This is available for Lead Router and all other Router objects.

---

## Deployment History Page

When the page loads, you see a table of all deployments — past and current.

**Columns in the Deployment table:**

```text
FlowBuilder Graph: Graph name + who deployed it
Pending:           Records currently queued but not yet processed
New:               Records processed through the New Entry Node
New CM:            Records processed through the New Campaign Member Entry Node
                   (Lead/Contact Router only)
Updated CM:        Records processed through Updated Campaign Member Entry Node
                   (Lead/Contact Router only)
Updated:           Records processed through the Updated Entry Node
Total:             Total records processed by this deployment
```

**Filtering options:**

```text
1. Business Units: Filter by BU if multi-graph routing is enabled
2. Job Type: Filter by live deployed graph OR scheduled routing job
3. Hide Graphs with No Records: Removes deployments that never processed anything
4. Sort: Click column headers to sort by any column
```

**Important exam point — Scheduled Routing in Deployment History:**

```text
Every time a Scheduled Routing job runs, it creates a SEPARATE entry in
Deployment History. So if you run a Routing Scheduler job 10 times,
you will see 10 separate rows in Deployment History for that job.
```

---

## Routing Insights Page

Click any row in Deployment History to open Routing Insights for that deployment.

You see the routing graph **exactly as it existed during that deployment** — it's read-only (non-editable).

**What you can see:**

```text
The historical graph layout (nodes, edges, conditions)
Record count bubbles on each node and each edge
```

**Legend — bubble colors:**

```text
Green (Action Success):   Node or action completed successfully
Red (Action Failure):     Node or action failed
Mixed (Success/Failure):  Some records succeeded, some failed at this node
Orange (Pending):         Records still being processed
Blue (End of Flow):       Records that reached an end terminal
```

**Filter options on the Routing Insights page:**

```text
1. Trigger Picklist:
   Filter by entry point — see only records that came through New, Updated,
   Campaign Member, etc. — or "All" to see all entry points combined.

2. Date Range:
   Filter the record counts by a time window during the deployment period.
   Useful for comparing "first week after deployment" vs "this week."
```

**Clicking numbers in bubbles:**

The numbers inside each bubble are clickable. Clicking them takes you to the **Audit Logs** page filtered to that specific set of records.

```text
Routing Insights bubble count clicked
→ Redirects to Audit Logs
→ Pre-filtered to show exactly which records hit that node
```

---

## Summary: Deployment History vs Routing Insights

```text
Deployment History:
- List view, not a graph
- Shows every deployed version with total record counts
- Lets you filter and compare deployments
- Shows scheduled routing jobs as separate entries

Routing Insights:
- Graph view of a specific deployment
- Shows record counts per node and per edge
- Filterable by entry node and date range
- Clickable numbers → goes to Audit Logs
```

---

## Cert Quick Reference: Routing Insights & Deployment History

```text
Q: Where do you find Deployment History?
A: Routing → [Object] → Routing Insights & Deployment History

Q: What does the Deployment History page show?
A: A chronological list of routing graph deployments with record counts.

Q: What does Routing Insights show?
A: The non-editable graph from a deployment with metric bubbles per node.

Q: If you run a Routing Scheduler job 5 times, how many rows appear in Deployment History?
A: 5 — one per job run.

Q: What happens when you click a bubble number in Routing Insights?
A: You are taken to Audit Logs filtered to those specific records.

Q: Can you edit a graph from the Routing Insights view?
A: No. It is a read-only historical view.

Q: What does the "Trigger Picklist" do in Routing Insights?
A: Filters the view to show only records that entered through a specific entry node.
```

---

# 3. Routing Audit Logs

## What Audit Logs Are

Audit Logs answer the most granular question in LeanData:

```text
"What exactly happened to this one specific record when it went through routing?"
```

Each Audit Log entry shows:

```text
- Which path through the graph the record took, node by node
- What LeanData decided at each step and why
- What the final outcome was (who it was assigned to, what actions fired)
- When it was processed and how it was triggered
```

Think of it as a receipt — every routing event leaves a record.

---

## Accessing Audit Logs

```text
Path: LeanData App → Routing → [Object] → Audit Logs
```

Same navigation works for Lead, Contact, Account, Opportunity, Case, or Any Object Routing.

---

## Default Behavior When Audit Logs Page Loads

```text
Default view: Logs from the past two weeks
Default retention: 90 days (configurable in Admin Settings)
```

**Searching logs:**

```text
Search bar: Find by Record ID, Name, or Company
Required: You must specify a Date/Time Range to search
          Default range = last 2 weeks
          If you need older logs, expand the date range first
```

**Filtering logs:**

```text
By record attributes:
  - New Owner (who the record was assigned to)
  - Previous Owner (who owned it before)
  - Round Robin Pool
  - Territory Segment
  - Business Unit (if Multi-graph enabled)

By routing characteristics:
  - Routing Type: Continuous, Live, Scheduled
  - Triggers: New, Update, Campaign Member, Hold Until
  - Deployment: Which graph version processed this record
  - Outcome: Round Robin, Converted, Error, etc.
```

---

## The Three Panels

Each individual Audit Log entry has three side-by-side panels:

### Panel 1: Record Panel

Shows the record as it existed at the time LeanData processed it.

```text
Contents:
- Record fields at time of processing (not current values)
- Link icon: copies a URL to this specific audit log (for sharing with teammates)
- Routing Deployment: which graph version processed this record (with hyperlink)
- Processed At: exact date/time LeanData picked up this record
- More Info button: shows additional fields from the record at time of processing
```

---

### Panel 2: Path Panel

The middle panel — shows every node the record touched, in order.

```text
Structure per node:
1. Trigger Node and Type:
   - First entry always shows entry point + edge
   - Also shows if record was processed via Real-Time Routing
   - Can also show Hold Until Node if resuming from a hold

2. Node Type and Name:
   - The category (Decision, Match, Action) and the name you gave it in FlowBuilder

3. Matched Record (for Match Nodes only):
   - Shows which record was selected as the match
   - ">" dropdown: expand to see all candidates LeanData considered
   - More Info: see which filters and tiebreakers were used to select the match

4. Resulting Edge:
   - Which path (edge) the record followed out of this node
   (e.g., "True", "False", "Match Found", "No Match", "End of Flow")

5. Path End:
   - Final terminal edge — usually "End of Flow"
   - If the record is in a Hold Until, it may show a hold state instead
```

Memory trick:
```text
Path Panel = the step-by-step GPS log of where the record went.
```

---

### Panel 3: Outcome Panel

Summarizes what happened at the end of processing.

```text
1. Triggering Action:
   What caused this record to enter LeanData?
   (Insert, Update, Scheduled Job, One-Time Routing, etc.)

2. Action Outcomes:
   Summary of all actions that fired during processing
   (e.g., owner assigned, task created, notification sent)

3. Ownership:
   - New Owner: who the record was assigned to
   - Previous Owner: who owned it before LeanData ran

4. Matched Record:
   Which record LeanData matched this record to (if applicable)
```

---

## Collapsing and Expanding Logs

```text
Upper-right dropdown: "Expanded / Collapsed"
Expanded = full detail view for all logs
Collapsed = summary view showing just main details per log
```

---

## Linking to Audit Logs

Three ways to link to Audit Logs:

```text
1. Specific log link:
   Click the link icon on the log entry → copies URL for that exact log

2. All logs for a specific record:
   Use URL format: [your-org-domain]/apex/leandata__audit_logs?id=[RecordId]
   Replace "lead" with the object name for other objects

3. Formula field on records:
   Build a Salesforce formula that appends the record ID to the Audit Log URL
   → Creates a clickable "View Routing Log" link directly on the Lead/Contact record
```

---

## Reprocessing Records from Audit Logs

Available on LeanData version 1.622 or higher.

**When to use it:**

```text
You see in Audit Logs that a record was routed incorrectly
→ Fix the graph or the data
→ Reprocess the record through the active graph
```

**How to reprocess:**

```text
Step 1: Click "Reprocess Logs" button (upper right of Audit Logs page)
Step 2: Selection mode activates — checkboxes appear on each log
Step 3: Select the specific logs you want to reprocess
Step 4: Optional: click "Show Selected Only" to review your selection
Step 5: Click "Reprocess Logs" button on the green banner
```

LeanData will reprocess these records using their **original entry edge** on the **currently active graph**.

**Important: Two processing modes for reprocessing:**

```text
User has LeanData Custom Objects Full Access permission set:
→ Reprocessed in Real-Time
→ That user becomes the User of Record (Modified By)

User does NOT have LeanData Custom Objects Full Access:
→ Reprocessed via async batch
→ LeanData Integration User becomes User of Record
```

---

## Why Would a Log Be Ineligible for Reprocessing?

Ineligible logs cannot be selected when in reprocessing mode.

```text
Reasons a log is ineligible:
- Record was not routed through a live (deployed) graph
- The original entry edge no longer exists in the current graph
- The record was converted (Lead → Contact)
- The log is a child log of a Hold Until Node or Integration Node
- Business Units mismatch: record went through a BU, but BUs are now off (or vice versa)
- The record has been deleted or merged
- The record is already selected in a different log being processed
- The record is already in the process of being reprocessed
```

---

## Reporting on Audit Logs

### Download CSV

```text
- Click the Download button on the Audit Logs page
- Downloads a CSV of all logs matching your current filters
- Each row = one log
- Columns include: record info, timestamp, previous owner, new owner,
                   matched records, action nodes encountered, error details
- Logs are only kept for 90 days by default
```

### Salesforce Native Reporting

Audit Logs are stored in a Salesforce custom object:

```text
API Name: LeanData__Log__c
```

You can build native Salesforce reports on this object, include any log fields you want, and subscribe to those reports like any other Salesforce report.

```text
Use case:
- Weekly report of routing errors sent to Ops team
- Monthly report of all Round Robin assignments
- Real-time alert when routing outcomes include "Error"
```

### Deleting Logs

```text
Option A: Delete individual records from the LeanData__Log__c object in Salesforce
Option B: Auto-deletion after retention period (default: 90 days)
```

---

## Audit Log Storage Settings

```text
Default retention: 90 days
To change:
  Path: LeanData App → Admin → Settings → Reporting tab
        → Audit Logs, Meeting Logs & Round Robin History section
        → Change Retention (number of days)
        → Click Save Changes

Warning: Increasing retention = more Salesforce storage used
```

---

## Cert Quick Reference: Routing Audit Logs

```text
Q: What do Audit Logs show?
A: The exact path each record took through the routing graph, node by node,
   plus triggering action and final outcome.

Q: How far back do Audit Logs go by default?
A: 90 days. Default view shows last 2 weeks.

Q: What are the 3 panels in an Audit Log?
A: Record Panel, Path Panel, Outcome Panel.

Q: What is the "Resulting Edge" in the Path Panel?
A: The path (edge) the record followed out of each node.

Q: What is the API name of the Salesforce object storing Audit Logs?
A: LeanData__Log__c

Q: Can you build Salesforce reports on Audit Logs?
A: Yes. Create reports on the LeanData__Log__c custom object.

Q: Who becomes "User of Record" when reprocessing with LeanData Custom Objects
   Full Access permission?
A: The user who clicked Reprocess Logs.

Q: Who becomes "User of Record" when reprocessing WITHOUT that permission?
A: The LeanData Integration User.

Q: Can a converted Lead record be reprocessed from Audit Logs?
A: No. Converted records are ineligible.

Q: What happens when you click a bubble number in Routing Insights?
A: You are redirected to Audit Logs filtered to those records.

Q: How do you change Audit Log retention beyond 90 days?
A: Admin → Settings → Reporting → Audit Logs section → change Retention value.
```

---

# Phase 4 Flow Examples

## Example 1: Diagnosing a Routing Error

```text
Scenario:
A rep complains their Lead was never assigned to them.

Step 1: Audit Logs
→ Search by Lead Name or ID
→ Find the log for that record
→ Read Path Panel: which node failed?
→ Read Outcome Panel: what was the final result?

Step 2: Routing Insights
→ Open the Routing Insights view for the deployment that processed this record
→ Look for red bubbles (failures) near the node identified in Audit Logs
→ Click the bubble count → opens Audit Logs filtered to all records that failed there

Step 3: Fix
→ If it was a condition problem → adjust Decision Node
→ If it was a user assignment problem → check Round Robin pool or user status
→ Reprocess the record from Audit Logs once fix is in place
```

---

## Example 2: Troubleshooting "Modified By" Confusion

```text
Scenario:
SFDC admin notices Leads are "Modified By" different users at different times.

Explanation:
→ Leads processed via Real-Time Routing: Modified By = the user who saved the record
→ Leads processed via CCIO batch: Modified By = LeanData Integration User

Diagnosis:
→ Check Audit Log Path Panel: Trigger Node will show "Real-Time Processing" icon if real-time
→ No icon = batch processed

Fix (if needed):
→ If specific users shouldn't trigger Real-Time Routing → disable in SFDC Custom Settings
   for that User or Profile level
```

---

## Example 3: Reviewing Scheduled Routing Job Performance

```text
Scenario:
You ran a Routing Scheduler job last night. Did it work?

Step 1: Deployment History
→ Routing → Lead → Routing Insights & Deployment History
→ Filter by Scheduled Routing job type
→ Find your job in the list
→ Check Total records processed, check Pending (should be 0 if complete)

Step 2: Routing Insights
→ Click the job row
→ Review the graph: any red bubbles? any large Pending counts?
→ Click red bubble numbers → goes to Audit Logs for those records

Step 3: Audit Logs
→ Review failed records one by one
→ Check Path Panel for which node failed and why
→ Reprocess eligible records if needed
```

---

# Phase 4 Quick Memory Sheet

```text
CCIO = Continuous Clean Incremental Operation
     = Default batch processing mode
     = Modified By = LeanData Integration User

Real-Time Routing = Instantaneous in-trigger processing
                  = NOT enabled by default
                  = Modified By = User who triggered the save
                  = Falls back to CCIO automatically if needed

Real-Time always falls back for:
  Bulk inserts/updates, Create nodes, Convert Lead, Merging, Errors, Recursive routing

Routing Threshold = How many records processed per Real-Time trigger (default: 5)

Priority: User-level > Profile-level > Org-level > Default (enabled)

Deployment History = List of all deployed graph versions + record counts
Routing Insights = Non-editable graph view with per-node metric bubbles
  - Trigger Picklist: filter by entry node
  - Date Range: filter by time window
  - Bubble click → goes to Audit Logs

Audit Log panels:
  Record Panel = record at time of processing
  Path Panel = step-by-step node traversal
  Outcome Panel = final result summary

Audit Log Salesforce object: LeanData__Log__c
Retention default: 90 days
Search requires: Date/Time Range

Reprocessing uses original entry edge on ACTIVE graph
Reprocess with Full Access = Real-Time, user becomes Modified By
Reprocess without Full Access = Batch, Integration User becomes Modified By
```

---

# Phase 4 Certification Practice Bank

**Q1: What does CCIO stand for?**
A: Continuous Clean Incremental Operation — LeanData's background batch processing queue.

**Q2: Is Real-Time Routing enabled by default?**
A: No. You must enable it in Admin > Settings > Advanced > Real-Time Routing & Tagging.

**Q3: A Lead is bulk-imported via CSV. Will Real-Time Routing process it?**
A: No. Bulk inserts fall back to CCIO batch processing.

**Q4: A rep saves a Lead record manually in Salesforce. Real-Time Routing is enabled. Who is "Modified By" after LeanData routes the Lead?**
A: The rep who saved the record — not the LeanData Integration User.

**Q5: A Lead hits a Create Opportunity node in the routing graph. Will Real-Time process this?**
A: No. Create nodes always fall back to CCIO.

**Q6: What happens if Real-Time Routing can't process a record in-trigger?**
A: It falls back to CCIO batch processing automatically. No manual intervention needed.

**Q7: Where do you set the Routing Threshold, and what does it control?**
A: Admin > Settings > Advanced > Real-Time Routing. Controls how many records are processed simultaneously in Real-Time. Default is 5.

**Q8: User A has Enabled at User level, Disabled at Profile level. Which applies?**
A: Enabled. User-level wins (most granular).

**Q9: User D has no settings at any level. Is Real-Time enabled for them?**
A: Yes. No setting = enabled by default.

**Q10: What is Deployment History?**
A: A chronological list of all routing graph deployments with record count metrics per deployment.

**Q11: You ran a Routing Scheduler job 3 times last week. How many rows appear in Deployment History?**
A: 3 — one row per scheduled routing job run.

**Q12: What does clicking a bubble number in Routing Insights do?**
A: Redirects to Audit Logs, pre-filtered to show the specific records that hit that node.

**Q13: What are the three panels in an Audit Log entry?**
A: Record Panel (record at processing time), Path Panel (node-by-node path), Outcome Panel (final result).

**Q14: What is the Salesforce API name for the Audit Log object?**
A: LeanData__Log__c

**Q15: Can you build native Salesforce reports on Audit Log data?**
A: Yes. Create reports on the LeanData__Log__c custom object and subscribe to them like any other SFDC report.

**Q16: How long are Audit Logs retained by default?**
A: 90 days. Configurable at Admin > Settings > Reporting.

**Q17: You want to reprocess a record from Audit Logs. You have the LeanData Custom Objects Full Access permission set. What happens?**
A: The record is reprocessed in Real-Time. You become the User of Record (Modified By).

**Q18: Can you reprocess a converted Lead from Audit Logs?**
A: No. Converted records are ineligible for reprocessing.

**Q19: Which entry edge does LeanData use when reprocessing a record from Audit Logs?**
A: The original entry edge the record first used — on the currently active graph.

**Q20: A log is ineligible for reprocessing because the original edge no longer exists. What does this mean?**
A: The routing graph was changed after the record was processed, and the entry point the record originally used was removed. The record can't be reprocessed until the graph has a matching entry edge.
