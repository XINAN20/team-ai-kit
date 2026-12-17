# Agent Orchestration

## Subagents

There is no agent registry to populate. Do not look for agent definitions on disk: a subagent is spawned by a tool call, not looked up by name.

- **Native subagent tool** — a child on the current provider and model.
- **`delegate_task`** — a child on another provider, another model, another checkout, or when the user names a model.
- **`orchestrator_capabilities`** — call once per thread before the first `delegate_task`, to learn which providers can run child tasks at all.

A child starts with fresh context. It cannot see this conversation, so the brief must carry the goal, the relevant paths, the constraints, and the shape of the output you want back. A brief that assumes shared context produces a confident answer to the wrong question.

## Immediate Delegation

No user prompt needed:
1. Complex feature request — plan before editing
2. Code just written or modified — review it
3. Bug fix or new feature — write the failing test first
4. Architectural decision — record the reasoning, not just the outcome

## Parallel Task Execution

ALWAYS use parallel Task execution for independent operations:

```markdown
# GOOD: Parallel execution
Launch 3 agents in parallel:
1. Agent 1: Security analysis of auth module
2. Agent 2: Performance review of cache system
3. Agent 3: Type checking of utilities

# BAD: Sequential when unnecessary
First agent 1, then agent 2, then agent 3
```

## Delegation Completion Contract

Applies to every agent at every depth (parent, child, grandchild):

1. **Your final message IS the deliverable.** Never end your turn with "waiting for background agents" — a spawned task is not a completed task. Ending your turn while children are running orphans their results (completed children cannot notify a parent whose turn has ended).
2. **If you delegate, you own collection.** Wait for results, integrate them, then return. Fire-and-forget delegation is forbidden.
3. **Decompose only when the work cannot fit in one context.** Do not re-delegate a task already sized for a single agent — depth is an outcome, not a plan.

> Rationale: observed failure mode — research agents followed "Parallel Task Execution" above, spawned children, and returned "waiting" as their final answer. All children completed successfully but their results were orphaned. The parallel rule without a completion contract produces zombie tasks.

## Multi-Perspective Analysis

For complex problems, use split role sub-agents:
- Factual reviewer
- Senior engineer
- Security expert
- Consistency reviewer
- Redundancy checker
