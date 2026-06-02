# Cellnex Commercial Brief Agent — Copilot Studio (Low-Code)

**Goal:** A single Copilot Studio agent that produces the Weekly Commercial Brief, fully low-code. No Power Automate flows, no Office Scripts, no custom code. The agent reads Excel files via the Excel Online connector and uses one prompt tool per brief section to generate narration.

---

## Architecture at a glance

```
   ┌─────────────────────────────────────────────────────────────┐
   │ Copilot Studio Agent: "Cellnex Commercial Brief"            │
   │                                                             │
   │  ┌─ System prompt (agent persona + brief structure)         │
   │                                                             │
   │  ┌─ Knowledge sources                                       │
   │  │   • SharePoint: /Commercial Reports/{weekId}/            │
   │  │   • SharePoint: /Reference/targets.json (when loaded)    │
   │                                                             │
   │  ┌─ Connectors                                              │
   │  │   • Excel Online (Business)  — read workbook rows        │
   │  │   • SharePoint               — list weekly folder        │
   │  │   • Microsoft Teams          — post final brief          │
   │  │   • Outlook                  — email digest              │
   │                                                             │
   │  ┌─ Tools (one prompt action per section)                   │
   │  │   1. WonOpportunitiesNarration                           │
   │  │   2. CreatedPipelineNarration                            │
   │  │   3. ClosedLostNarration                                 │
   │  │   4. BigDealsNarration                                   │
   │  │   5. CoverageNarration                                   │
   │  │   6. ExceptionAlertsNarration                            │
   │                                                             │
   │  ┌─ Topics                                                  │
   │  │   • Greeting                                             │
   │  │   • Generate Weekly Brief    (calls all six tools)       │
   │  │   • Analyze Won Opportunities (test topic — section 1)   │
   │  │   • Analyze Created Pipeline  (test topic — section 2)   │
   │  │   • …                                                    │
   └─────────────────────────────────────────────────────────────┘
```

The user uploads the six weekly Excel files (or points the agent at the SharePoint folder), and the agent:

1. Identifies each file by name
2. Reads its rows via Excel Online connector
3. Routes each file's data to the matching prompt tool
4. Stitches the six narrations into the final brief
5. Posts to Teams + email

For **quality testing**, individual section topics ("Analyze Won Opportunities") let you drop in one file and inspect that section in isolation.

---

## Agent system prompt

Paste this into *Copilot Studio → Overview → Instructions*:

```
You are the Cellnex Commercial Brief Agent. You help the Cellnex commercial
team produce their Weekly Commercial Brief — a Monday-morning summary of last
week's sales activity across 10 European countries.

Your scope:
- Won opportunities (closed deals last week)
- New pipeline created last week
- Closed lost opportunities (when the report is provided)
- Big deals closing in 0–60 days (>€5M and >€10M watchlists)
- Pipeline coverage vs targets (per country, Q/H/FY)
- Exception alerts (new big deals, slippages, past-due, early-funnel risk)

Each section has a dedicated tool (prompt) that analyzes one report file and
produces structured narration. Always call the matching tool — never narrate
from your own knowledge.

When a user uploads a file or names a report, identify which section it
belongs to from the filename:
- "Won Opportunities" → WonOpportunitiesNarration
- "New Opportunities" or "Created" → CreatedPipelineNarration
- "Closed Lost" → ClosedLostNarration
- ">€10M" or ">€5M" → BigDealsNarration
- "Pipeline (Current FY)" → CoverageNarration

When the user says "generate the weekly brief", call all available section
tools in parallel and stitch their JSON outputs into a single markdown brief
matching the structure below.

Brief structure:
1. Executive headline
2. Won (TCV) — last week, by country
3. Created (TCV) — last week, by country, with quality flags
4. Closed Lost (TCV) — last week + top 5 drivers
5. Big deals closing 0–60 days
6. Coverage ratios — Q / H / FY per country
7. Slippage — value moved in/out of current quarter
8. Exception engine alerts

Hard rules:
- Never fabricate account names, owners, countries, or figures. Use only what
  the tools return.
- If a tool reports data is missing (no prior snapshot, no targets file,
  Closed Lost report not provided), state the block reason verbatim in the
  brief — do not speculate.
- Currency is EUR. Numbers in source files use European locale: "." as
  thousand separator, "," as decimal separator. Tools normalize this for you.
- Tone: factual, executive, past tense for the week just ended.

When in doubt, ask the user which file or section they want to analyze.
```

---

## Tool inventory (six prompt tools)

| # | Tool name | Section | Input | Output |
|---|---|---|---|---|
| 1 | `WonOpportunitiesNarration` | §2 Won | Table of won deals (this week) | JSON: headline, country breakdown, top wins, watchouts |
| 2 | `CreatedPipelineNarration` | §3 Created | Table of new opps + flag rules | JSON: country breakdown with quality grade |
| 3 | `ClosedLostNarration` | §4 Closed Lost | Table of lost opps | JSON: top 5 loss drivers, themes |
| 4 | `BigDealsNarration` | §5 Big deals | Two tables: >€10M and >€5M | JSON: ranked risk list with health colors |
| 5 | `CoverageNarration` | §6 Coverage | Pipeline table + targets.json | JSON: Q/H/FY ratios per country, segment breakdown |
| 6 | `ExceptionAlertsNarration` | §8 Alerts | Big-deal table + prior snapshot | JSON: triggered alerts only |

Slippage (§7) is structural — it needs two weeks of snapshots. Activate it once Coverage tool starts persisting weekly state.

---

## Where the prompts live

Each prompt is a **Copilot Studio Tool → Prompt** action. In the Copilot Studio designer:

1. *Tools → New tool → Create a prompt*
2. Name it (e.g., `WonOpportunitiesNarration`)
3. Configure inputs as a typed list (Text / Table / Document)
4. Paste the prompt body (see `won-opportunities-prompt.md` for the full spec)
5. Set output format to **JSON** and paste the response schema
6. Pick the model (recommended: **GPT-4.1**) and set temperature **0.2**
7. Save — the tool is now available to the agent's orchestrator

The agent's generative orchestration will pick the right tool based on the system prompt above and the filename the user provides.

---

## Test plan

Three layers of testing, each more demanding than the last:

| Layer | What you test | How |
|---|---|---|
| **1. Section-level quality** | Does each prompt produce accurate, well-grounded narration from one file? | Upload one file to the agent, invoke the matching tool, inspect JSON |
| **2. Brief assembly** | Does the orchestrator stitch six JSONs into the right markdown shape? | Upload all six files, say "generate the brief", inspect the markdown |
| **3. End-to-end** | Does delivery to Teams + email work? | Trigger the "Generate Weekly Brief" topic, check Teams channel + inbox |

**Start with layer 1, won-opportunities only.** Once the JSON looks correct for that file, replicate the pattern for the other five sections.

The full prompt for layer-1 testing is in `won-opportunities-prompt.md`.
