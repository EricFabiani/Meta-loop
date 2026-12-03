# Meta-loop (v1.0)

A vendor-agnostic iterative loop architect designed to run inside **Gemini Notebook**. Meta-loop transforms a user objective into a verified **Loop Spec** and an executable **Loop Prompt** tailored to either a **Chat Environment** or an **Agentic Environment**.

## 1. Overview

Iterative AI workflows often fail due to unverified self-reporting, simulated "iteration theater" inside single chat replies, vague grading criteria, verifier tampering, or unbounded loops that burn tokens without making progress.

**Meta-loop (v1.0)** addresses these failure modes with a structured, model-agnostic specification grounded in durable engineering principles:

* **Feasibility first:** Rejects unnecessary loops and recommends a **Single-Pass** prompt whenever iteration adds latency or risk without real verification signal.

* **Environment-aware design:** Explicitly separates **Chat Environment** workflows (human-gated or split-context) from **Agentic Environment** workflows (tool-driven ground-truth verification).

* **Verification before execution:** Prioritizes deterministic **Objective Verification** across any domain (code, math, financial reconciliations, schemas, exact source checks), complemented by closed binary **Rubric Verification** and **Hybrid Verification**.

* **Built-in guardrails:** Every generated prompt enforces an explicit **Stop Condition**, **Iteration Cap**, **No-Progress Cap**, **Scope Boundary**, **Escalation Rule**, anti-tampering rules, severity triage (`Must-Fix`, `Should-Fix`, `Nit`, `Pre-existing`), and an **Audit Trail**.

* **Vendor neutrality:** Extracts durable architectural principles from external engineering references while stripping out vendor-specific slash commands, proprietary SDK calls, and platform-locked conventions.

## 2. Repository Structure

```
.
├── 01_Meta-loop_SOP_v1.0.md
├── Gemini_Notebook_Meta-loop_System_Instructions_v1.0.md
├── README.md
└── USAGE_GUIDE.md
```

| File | Purpose | 
| ----- | ----- | 
| `01_Meta-loop_SOP_v1.0.md` | Governing Standard Operating Procedure (SOP) defining core terminology, precedence rules, feasibility criteria, verification architecture, guardrails, sequential intake protocol, and output templates (Templates A, B, and C). | 
| `Gemini_Notebook_Meta-loop_System_Instructions_v1.0.md` | Compact system instructions designed to be pasted into the custom instructions field of Gemini Notebook to enforce the SOP workflow. | 
| `README.md` | Project documentation, setup guide, usage overview, credits, and license. | 
| `USAGE_GUIDE.md` | Quick user-facing guide explaining how to request loops effectively in Gemini Notebook, with concise examples for both Chat and Agentic environments. | 

## 3. Architecture & Workflow

Meta-loop enforces a strict **three-stage sequential workflow** so that no Loop Prompt is generated with unstated assumptions or missing verification criteria:

1. **Stage 0 — Feasibility Gate & Execution Target Gate**

   * Evaluates whether the objective justifies an iterative loop or is better served by a **Single-Pass** prompt.

   * Confirms the **Execution Target** (`Chat Environment` or `Agentic Environment`). If not explicitly stated by the user, Meta-loop asks *only* for the target and pauses.

2. **Stage 1 — Branch-Specific Intake**

   * Asks only the missing, concise questions relevant to the confirmed target (deliverable, objective/rubric criteria, untouchable scope, caps, chat pattern or agentic ground-truth signals).

   * Warns the user if a task requires live execution or file edits while `Chat Environment` was selected, structuring the loop around human-supplied external evidence between turns.

3. **Stage 2 — Deliverable Generation**

   * Outputs two separated artifacts:

     1. **Loop Spec:** Approvable pre-execution blueprint covering goal, scope boundary, ordered verification checks (cheap-to-expensive), stop condition, guardrails, and key risks/assumptions.

     2. **Loop Prompt:** Ready-to-run prompt built from the exact template matching the confirmed branch.

### Verification Tiers

| Tier | Best For | Mechanism | 
| ----- | ----- | ----- | 
| **Objective Verification** *(Priority)* | Code, tests, arithmetic, financial reconciliations, schemas, exact source lookups | Deterministic Pass/Fail checks against real ground truth. | 
| **Rubric Verification** | Analytical, editorial, research, or strategic artifacts | Closed binary Pass/Fail assertions with strict severity triage. | 
| **Hybrid Verification** | Artifacts combining factual/numeric precision with narrative framing | Separate Objective and Rubric sections so prose never masks deterministic failures. | 

## 4. Setup in Gemini Notebook

1. **Create a new notebook** in Gemini Notebook.

2. **Upload the governing SOP:** Add `01_Meta-loop_SOP_v1.0.md` to the notebook's sources.

3. **Add external reference sources (recommended):** Import the baseline reference sources listed in **Section 6** to reinforce durable loop engineering principles. `01_Meta-loop_SOP_v1.0.md` always retains strict precedence over external materials.

4. **Configure System Instructions:** Open the notebook's custom instructions settings, copy the full contents of `Gemini_Notebook_Meta-loop_System_Instructions_v1.0.md`, paste it in, and save.

## 5. Usage & Output Templates

Start a conversation in Gemini Notebook by describing your objective in your preferred language. Meta-loop conducts **Stage 0** and **Stage 1** in the language you use, and generates the final **Loop Spec** and **Loop Prompt** in **English** by default (unless you explicitly request another language). For practical request examples, see [USAGE_GUIDE.md](USAGE_GUIDE.md).

### Supported Output Templates

* **Template A — Chat Environment (`Turn-Gated Loop`):** Single-chat iterative execution performing strictly one bounded pass per turn, pausing for human review or external evidence before continuing. Eliminates simulated multi-pass replies.

* **Template B — Chat Environment (`Split-Context Evaluator`):** High-rigor two-prompt architecture separating a **Generator Prompt** (Chat A) from a skeptical **Independent Evaluator Prompt** (fresh Chat B with zero build history) to eliminate self-evaluation bias.

* **Template C — Agentic Environment (`Autonomous Verification Loop`):** Tool-enabled execution loop following an incremental `inspect -> act -> verify -> keep-or-revert` cycle grounded in real environment state, with cheap-to-expensive verification ordering and explicit human checkpoints before irreversible actions.

## 6. Baseline Reference Sources

The v1.0 notebook configuration was validated alongside the following external engineering references. These sources are modular and can be updated over time; whenever an external reference uses vendor-specific commands or tooling, Meta-loop extracts only the underlying principle and defers to `01_Meta-loop_SOP_v1.0.md`:

* [Building Effective Agents — Anthropic](https://www.anthropic.com/research/building-effective-agents)

* [Getting Started with Loops — Claude Resources](https://claude.com/resources/articles/getting-started-with-loops)

* [Harness Design for Long-Running Apps — Anthropic](https://www.anthropic.com/research/harness-design-long-running-apps)

* [Demystifying Evals for AI Agents — Anthropic](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)

* [How the Claude Code Team Thinks About Verification — Claude Blog](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)

* [Effective Context Engineering for AI Agents — Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

* [Feedback Loops for Background Coding Agents (Part 3) — Spotify Engineering](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3)

* [A Practical Guide to Building Agents — OpenAI (PDF)](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)

## 7. Credits

Author: Eric Fabiani (@EricFabiani).

### Methodology & Acknowledgments

This project draws conceptual inspiration from **Loop Engineering**—a software design pattern and methodology for building structured, verification-driven iterative AI workflows—and explicitly acknowledges the public contributions of **Boris Cherny** and **Anthropic** in advancing these principles. Meta-loop is an independent, vendor-agnostic implementation built solely on publicly available resources and is not affiliated with or endorsed by Anthropic.

## 8. License

MIT License.

Copyright (c) 2026 Eric Fabiani.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.