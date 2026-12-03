# Meta-loop (v1.0) — Quick Usage Guide

You don't need to write a perfect prompt on your first message: just state what you want to achieve and **Meta-loop** will ask only for the missing pieces. If you want to move faster and save turns, use this short reference.

---

## 1. What to include when requesting a loop

To build a reliable loop, Meta-loop needs five core details (you can provide them upfront or let it ask you):

1. **Exact deliverable:** The concrete output or end state you expect (e.g., a corrected report, an optimized file, an audited table).
2. **Execution Target:** State upfront whether you will run the loop in a **`Chat Environment`** (a standard chat window) or an **`Agentic Environment`** (an agent with terminal, tools, or file access). *If omitted, Meta-loop will pause and ask only for this first.*
3. **Verification Criteria (how to know it's right):**
   * **Objective checks (priority):** Calculations, tests, commands, source data, or schemas that must match with zero ambiguity.
   * **Rubric checks:** Clear binary *Pass / Fail* rules (e.g., "max 200 words", "zero unsupported claims").
4. **Scope Boundary (what is untouchable):** Base figures, sections, files, or contracts the loop is strictly prohibited from changing.
5. **Stop Condition & Iteration Cap:** When the loop should finish (e.g., "0 Must-Fix findings") and the maximum passes allowed (or simply confirm the defaults).

---

## 2. What changes by environment

| If you use `Chat Environment` | If you use `Agentic Environment` |
| :--- | :--- |
| Choose between a **single chat** step-by-step (*Turn-Gated Loop*) or **two clean chats** to prevent bias (*Split-Context Evaluator*: Chat A generates, fresh Chat B audits). | Specify the exact **commands, tests, or scripts** the agent can run to verify real outcomes. |
| Clarify whether you will paste source data, tables, or console logs between turns. | Specify which irreversible actions require **human approval** (e.g., `git push`, deployments, or deletions). |

---

## 3. Example 1 — `Chat Environment` (Business / Analysis)

*Starting with a brief request (without naming the environment upfront).*

**Your first message to Gemini Notebook:**
> I want a loop to review a client proposal before sending it out: I need to verify that every price and subtotal matches our rate card and that the scope leaves no ambiguous deliverables.

**What Meta-loop responds (Stage 0):**
> It asks *only* whether you will run this loop in a **`Chat Environment`** or an **`Agentic Environment`**.

**Your reply:**
> Chat Environment.

**What Meta-loop asks (Stage 1):**
> It asks 4–5 concise questions: exact deliverable, scope rubric rules, untouchable elements, whether you prefer *Turn-Gated* or *Split-Context*, and whether you will paste the rate card alongside the draft.

**Your reply:**
> 1. Deliverable: corrected proposal + short inconsistency list.
> 2. Criteria: prices and totals must match the rate card to the cent; scope must list measurable deliverables with no vague wording ("as needed", "etc."); intro summary <= 150 words.
> 3. Untouchable: do not change base unit prices from the rate card or add services not present in the draft.
> 4. Pattern: Split-Context Evaluator, max 3 passes, stop at 0 Must-Fix findings. Yes, I'll paste the rate card and draft on turn 1.

**What Meta-loop outputs (Final Deliverable):**
1. **Loop Spec:** A quick blueprint summarizing objective, boundaries, ordered checks (cheap-to-expensive), caps, and assumptions so you can sanity-check it in 30 seconds.
2. **Loop Prompt:** Two ready-to-paste prompts:
   * **Part 1 (Chat A — Generator):** Where you paste your rate card and draft to produce the corrected proposal.
   * **Part 2 (Chat B — Independent Evaluator):** Paste into a fresh chat along with your rate card and Chat A's output to audit it without self-bias until it returns `PASS` (or `ESCALATE` if data is missing).

---

## 4. Example 2 — `Agentic Environment` (Code / Testing)

*Naming the environment upfront to jump straight into intake questions.*

**Your first message to Gemini Notebook:**
> I need a loop for Agentic Environment to fix a discount calculation bug in `src/billing.py` until all tests pass with zero regressions.

**What Meta-loop asks (Stage 1 — skips the Stage 0 pause):**
> Because you already specified `Agentic Environment`, it asks directly for your verification commands, untouchable files, iteration cap, and any irreversible actions requiring a human checkpoint.

**Your reply:**
> 1. Deliverable: fixed `src/billing.py`.
> 2. Verification: `ruff check src/billing.py` with zero errors and `pytest tests/test_billing.py` passing 100%.
> 3. Untouchable: do not modify anything in `tests/` or change public function signatures.
> 4. Cap: 6 iterations, single run on a local branch. Human checkpoint before any commit or push.

**What Meta-loop outputs (Final Deliverable):**
1. **Loop Spec:** Execution blueprint listing allowed scope, locked files, check order (`ruff` first for speed, `pytest` second), and exit guardrails.
2. **Loop Prompt:** A single ready-to-paste prompt enforcing an incremental `inspect -> targeted edit -> verify -> keep-or-revert` cycle, anti-tampering protection on tests, hard caps, and a final **Audit Trail**.

---

## 5. Three quick tips

* **Language:** Write in whatever language you prefer. Meta-loop conducts intake in your language and generates the final **Loop Spec** and **Loop Prompt** in English by default; if you want the final output in another language, just ask (e.g., *"output in Spanish"*).
* **If it recommends *Single-Pass*:** That's intentional. It means your task is straightforward and faster to solve with one well-structured prompt—you can accept the single-pass prompt or tell it to build a loop anyway.
* **Don't overthink Turn 1:** If you're in a hurry, write two lines stating your goal and target environment. The guided workflow handles the rest with you.