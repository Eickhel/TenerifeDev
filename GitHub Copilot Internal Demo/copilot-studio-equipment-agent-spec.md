# Spec: Equipment Request — Copilot Studio Agent

> **Spec-driven build file.** Hand this file to GitHub Copilot (Copilot Chat / agent mode) to scaffold the agent's topics, trigger phrases, variables, and the Power Fx used inside topic nodes. The spec describes **what** the agent must do and the **acceptance criteria** — not the click-by-click "how".

---

## 1. Overview

| Field | Value |
|-------|-------|
| **Component** | Microsoft Copilot Studio agent |
| **Agent name** | Equipment Request Assistant |
| **Purpose** | Conversational self-service for the equipment-request process — answer FAQs and check request status without opening the canvas app. |
| **Primary user** | Any employee (requester) |
| **Data backend** | Microsoft Dataverse — the **same** `Equipment Request` table the canvas app writes to |
| **Channels** | Microsoft Teams (primary), demo website (secondary) |

**Demo goal:** Show GitHub Copilot drafting topic trigger phrases, conversation flows, and node-level Power Fx from a written spec — and demonstrate the agent returning a live record the canvas app just created.

---

## 2. Shared data model

The agent reads (and optionally writes) the table defined in the canvas-app spec. Do not rename it.

**Table:** `Equipment Request` (`cr_equipmentrequest`) — see canvas-app spec for the full column list. The agent primarily uses: `Request ID`, `Requester`, `Equipment Type`, `Urgency`, `Status`, `Approver Comments`.

---

## 3. Topics (conversation design)

| # | Topic | Type | Purpose |
|---|-------|------|---------|
| T1 | Greeting | System / custom | Welcome + capability summary + suggested prompts |
| T2 | How do I request equipment? | Knowledge / FAQ | Explain process + eligible equipment |
| T3 | Check my request status | Action | Look up a request in Dataverse and return Status + Approver Comments |
| T4 | Submit a request *(stretch)* | Action | Conversationally collect fields and write a Dataverse row |
| T5 | Talk to IT (escalation) | Fallback | Capture the question and hand off to a human |

---

## 4. Topic detail & requirements

### T1 — Greeting
- **Trigger:** conversation start / "hi", "hello", "what can you do".
- **Behavior:** Greets the user, lists what it can help with, offers suggested-prompt chips: *"Check my request status"*, *"How do I request equipment?"*, *"Talk to IT"*.

### T2 — How do I request equipment? (FAQ / generative answers)
- **Trigger phrases:** "how do I request a laptop", "request equipment", "what can I order", "equipment policy".
- **Knowledge source:** a short FAQ document or SharePoint page on the equipment policy.
- **Behavior:** Generative answer scoped to the knowledge source; lists eligible equipment and the steps.

### T3 — Check my request status (Dataverse read)
- **Trigger phrases:** "check my request", "status of my request", "where is my laptop request", "REQ-0001 status".
- **Slots/variables:**
  - `RequestId` (text) — ask for it if not provided in the utterance.
- **Behavior:**
  1. Capture `RequestId`.
  2. Query the `Equipment Request` table for the matching record.
  3. If found → return `Status` and, if present, `Approver Comments`.
  4. If not found → graceful fallback message + offer to escalate (T5).
- **This is the key demo moment:** submit a request in the canvas app, then ask the agent for that REQ ID and watch it return the live row.

### T4 — Submit a request *(stretch goal)*
- **Trigger phrases:** "submit a request", "I need a monitor", "order equipment".
- **Slots/variables:** `EquipmentType` (closed list), `Justification` (text), `Urgency` (closed list).
- **Behavior:** Collect all three, write a Dataverse row with `Status = "Submitted"` and `Date Requested = Today()`, then confirm with the new `Request ID`.

### T5 — Talk to IT (escalation / fallback)
- **Trigger:** explicit "talk to IT" / unrecognized intent fallback.
- **Behavior:** Capture the user's question into a variable, then hand off to a human agent (or log it / send an email for the demo) and confirm.

---

## 5. Variables & entities

- `RequestId` — text, carried across turns in T3.
- `EquipmentType` — closed list entity: Laptop, Monitor, Keyboard, Mouse, Headset, Docking Station.
- `Urgency` — closed list entity: Low, Medium, High.
- At least one variable (`RequestId`) must persist across multiple turns.

---

## 6. Prompts for GitHub Copilot (use during the demo)

- *"Write 6 natural-language trigger phrases for a topic that checks the status of an equipment request."*
- *"Draft a conversation flow that asks for a Request ID, looks it up in Dataverse, and returns the status, with a fallback when no record is found."*
- *"Generate the Power Fx for a topic node that formats a status response including approver comments only when they exist."*
- *"Write a friendly greeting message with three suggested prompts for an equipment-request agent."*
- *"Author a short FAQ knowledge article on the equipment-request policy and eligible items."*

---

## 7. Acceptance criteria

- [ ] Agent recognizes intent and routes to the correct topic (T1–T5).
- [ ] T2 returns answers grounded in the FAQ knowledge source.
- [ ] T3 returns **live** Dataverse data — the same record created by the canvas app.
- [ ] T3 handles "no match" gracefully and offers escalation.
- [ ] `RequestId` persists across turns within T3.
- [ ] T5 captures the question and performs a handoff (or logs/emails it).
- [ ] Agent is published to a test channel (Teams or demo site) and answers live.
- [ ] Greeting shows suggested-prompt starters.

---

## 8. Demo polish (non-functional)

- Clear conversation starters / suggested prompts on launch.
- Friendly, concise tone consistent with the canvas app's branding.
- Generative answers scoped strictly to the knowledge source (no open-web answers).

---

## 9. The connecting thread

Both components share the **same Dataverse `Equipment Request` table**. On stage:
1. Submit a request in the **canvas app** → a new `REQ-####` row is created.
2. Ask the **agent**: *"What's the status of REQ-0001?"* → it returns the row you just created.

That single shared data source is what makes the two GitHub-Copilot-generated components feel like one integrated solution.

---

## 10. Out of scope (for this demo)

- Approval routing / Power Automate.
- Multi-language support.
- Authentication beyond the channel's default sign-in.

> Mention these as "next steps" on stage.
