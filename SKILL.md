---
name: research-model-router
description: "科研任务自动分工与验收。Use for research, literature synthesis, scientific code, derivations, experimental limits, manuscript review, and explicit cost-aware subagent routing. Skip routine chat. Works standalone."
---

# Research model router

Keep the active parent and user constraints. In a worker, complete only your assigned scope, give evidence and stop. Never delegate recursively. This workflow requires no external skill, service, package or project file.

## Decide before searching

Identify the deliverable, evidence needed, existing data and cheapest reliable check. Reuse verified results with matching versions and assumptions. Respect fresh searches and explicit user choices. For a short lookup, one paper passage, a sequential calculation or tightly coupled work, do it directly. Do not launch a worker to imitate a lower parent effort.

For a substantial independent search, noisy batch, visual extraction or consequential independent check, delegate when isolation saves total work or addresses a specific risk. Use native subagents only where permitted. Default to one, at most two concurrent workers for disjoint questions unless requested otherwise. Keep a meaningful task on the parent. Avoid duplicate searches. A dry run returns the decision without launching anything.

## Select workers

Check live capabilities once when delegating. Choose the least expensive adequate available tier by uncertainty, consequences and verification cost. These are initial candidates, not measured prices.

| Work | Preferred model | Effort |
|---|---|---|
| Mechanical deduplication, known fields, deterministic checks | gpt-6-luna | low, medium for ambiguous fields |
| Plots, scans, table images | gpt-6.1-terra | low for clear labels, medium for uncertain axes |
| Independent literature search, parameter extraction, ordinary code | gpt-6.2-sol | medium, low for tightly specified lookups |
| Conflicting sources or multi-step numerical diagnosis | gpt-6.2-sol | high |
| Different physical conventions, substantive cross-paper inference | gpt-6.3-astra | medium |
| Independent challenge to a central derivation, exclusion or novelty claim | gpt-6.3-astra | high |

Pass supported model and reasoning_effort explicitly. Use fork_turns="none" where available for a fresh, bounded brief. Include inputs or paths, question, constraints, stopping condition and evidence format. Use read-only workers by default. If unavailable, choose a supported equivalent or work locally, disclosing meaningful limitations. Never silently replace a required model. Distinguish requested settings from confirmed execution. No config edits or nested CLI.

## Accept

Use [scientific checks](references/checks.md) for substantive claims. For optional specialized workflows see [integrations](references/optional.md) only if relevant and installed. Never search for or install missing skills as a prerequisite.

Stop when evidence meets scope. If evidence is missing, seek the specific source. If inference fails, escalate only that unresolved part one tier and recheck. Preserve uncertainty when tools, data or budget limit verification. Inspect decisive evidence yourself, sample routine results. Report material caveats. For delegation or requested diagnostics add one short line giving route, reason and check. Claim savings only with comparable measured usage.
