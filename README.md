# claude-leandata-skill

> A Claude Cowork skill that acts as a senior LeanData consultant — FlowBuilder routing, matching, tagging, audit logs, real-time vs CCIO batch processing, cert prep, and full flow design with all fallback edges. Built from 40+ official docs. Benchmarked at 100% vs 57.5% baseline.

---

## What It Does

The `leandata-assistant` skill gives Claude deep, authoritative knowledge of the LeanData Orchestration platform. Instead of guessing or hallucinating field names, it reads structured reference files built from 40+ official LeanData help articles — and fetches live documentation when anything needs verification.

Use it for:

- **Routing graph design** — full FlowBuilder flows with every node, every fallback edge, and every gotcha before you deploy
- **Debugging** — Audit Log pattern matching, IORN edge diagnosis, inactive user fallbacks, L2A → L2O ordering issues
- **Admin config** — real-time routing setup, Custom Settings, profile-level overrides, CCIO vs real-time behavior
- **Certification prep** — cert Q&A with exam traps explicitly called out, memory tricks, domain matching modes, save vs sync
- **Matching & tagging** — domain-only matching, fuzzy matching criteria, routing match limits, save vs save and sync

---

## Benchmark Results

Evaluated across 4 realistic test scenarios (debugging, flow design, cert prep, admin config):

| Configuration | Pass Rate | Assertions |
|---|---|---|
| **With Skill** | **100%** | 18 / 18 |
| Without Skill (baseline) | 57.5% | 10.3 / 18 |
| **Delta** | **+42.5%** | |

The sharpest gap was on admin config: the baseline hallucinated `LeanData__Excluded_Profiles__c` and `LeanData__Settings__c` — Salesforce fields that don't exist in LeanData. The skill gave the correct exact path and value to enter (`Salesforce Setup → Custom Settings → Real-Time Routing Setting → Manage → enter 0`).

---

## Install

**One-click install (Claude Cowork):**

1. Download [`leandata-assistant.skill`](./leandata-assistant.skill)
2. Drag it into Claude Cowork — a "Save skill" button will appear

That's it. The skill is immediately available in your Cowork session.

---

## Coverage

The skill is organized into four knowledge phases matching the LeanData platform:

### Phase 1 — Matching & Tagging
Lead-to-Account matching, fuzzy matching criteria (company name + email domain + website + phone + address), domain-only matching (Disabled / Fallback Only / Always Include), routing match limits (1,000 candidate cap), tiebreakers, filters, tagging preview, tagging logs, one-time tagging, save vs save and sync, list analyzer, lead segmentation, preserve manual updates

### Phase 2 — Routing Part 1
FlowBuilder interface, entry nodes (New / Updated / Campaign Member / Activity), decision nodes (True-False / Branch / Hold Until), match nodes (L2A / L2O / L2L / Duplicate Lead / Duplicate Contact / Related Activity / Campaign Member / Get Records), variables, routing scheduler, routing insights

### Phase 3 — Routing Part 2
Assignment nodes (Assign Record / Round Robin — Standard, Weighted, Capped / Route to Matched Account / Account Teams / Owner Mappings), IORN fallback edges, user schedules (working hours / vacations / holiday sets), deduplication (Merge Duplicate Lead / Contact — irreversible), Convert Lead, Create Account / Opportunity / Task, Update Record, Send Notification, Slack integration, Contact Router

### Phase 4 — Processing, Insights & Audit Logs
Real-time routing vs CCIO batch processing, Modified By behavior (triggering user vs Integration User), routing threshold, disabling per user / profile / org via Custom Settings, priority hierarchy (User > Profile > Org > default), routing insights, deployment history, audit logs (Record / Path / Outcome panels, `LeanData__Log__c`, 90-day retention, reprocessing)

---

## How It Works

The skill uses a structured reference system:

```
leandata-assistant/
├── SKILL.md                          ← Main instructions + in-context cheatsheet
└── references/
    ├── phase1-matching-tagging.md    ← Deep matching & tagging knowledge
    ├── phase2-routing-part1.md       ← Entry nodes, match nodes, variables
    ├── phase3-routing-part2.md       ← Assignment nodes, dedup, action nodes
    ├── phase4-processing-insights-logs.md  ← Real-time, CCIO, audit logs
    └── documentation-urls.md         ← 40+ official LeanData help article URLs
```

When you ask a question, the skill:
1. Identifies which phase(s) are relevant
2. Reads only those reference files (not all of them)
3. Fetches live documentation from the official LeanData help center if anything needs verification
4. Gives a complete, confident answer with all fallback edges, gotchas, and navigation paths

---

## What's Included in This Repo

```
claude-leandata-skill/
├── README.md
├── leandata-assistant/              ← Skill source (open to read or fork)
│   ├── SKILL.md
│   └── references/
│       ├── phase1-matching-tagging.md
│       ├── phase2-routing-part1.md
│       ├── phase3-routing-part2.md
│       ├── phase4-processing-insights-logs.md
│       └── documentation-urls.md
└── leandata-assistant.skill         ← Packaged file for 1-click Cowork install
```

---

## Recommended GitHub Topics

Add these when creating the repo for maximum discoverability:

`claude-skill` `leandata` `salesforce` `martech` `revops` `marketing-automation` `flowbuilder` `claude-ai` `ai-skill` `marketing-ops` `lead-routing` `revenue-operations`

---

## Built By

[Wajahat Mubashir](https://www.linkedin.com/in/wajahatwritescode/) — MarTech Engineer
Built while studying for the LeanData Orchestration certification. Benchmarked and validated using the Claude Cowork skill-creator eval loop.

Reference material sourced from the [LeanData Help Center](https://leandatahelp.zendesk.com/hc/en-us). This is an independent community tool and is not affiliated with LeanData.

---

## Contributing

Found a gap in the reference files or a new LeanData feature not covered? Open a PR against the relevant `references/phase*.md` file. The `documentation-urls.md` index is the best starting point for finding the right source article.
