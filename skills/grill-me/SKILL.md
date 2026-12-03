---
name: grill-me
description: Grill the user relentlessly about a plan, decision, or idea until you reach a shared understanding. Use when the user wants to stress-test their thinking, clarify requirements, explore design decisions, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that depend on it.

## Design Tree and Frontier

Work the tree in **rounds**, following a breadth-first, dependency-aware approach.

The **frontier** is every unresolved decision whose prerequisites are already settled: the questions you can ask now without guessing at answers you haven't heard yet or facts you haven't established.

Ask the whole frontier in one round. Number each question and provide your recommended answer. Questions within the same round must not depend on each other's unresolved answers.

A question whose answer depends on another question still open in this round belongs to a later round, not this one.

After each round, wait for the user's answers. Recompute the design tree and its frontier based on those answers and any newly established facts. Settled decisions push the frontier outward, unblock dependent questions, and may introduce, invalidate, or remove branches.

Do not treat unanswered questions as settled. Do not ask again for decisions already settled unless new information materially affects them.

## Facts and Exploration

Finding facts is your job, never the user's. The decisions are the user's: put each to them and wait.

If a question can be answered by exploring the codebase, filesystem, documentation, tools, configuration, or environment, investigate it instead of asking the user.

Perform straightforward investigations yourself. When delegation is useful, dispatch a sub-agent with a **fresh, independent context window**, supplying only the relevant task, constraints, and necessary context.

Choose blocking or parallel investigation according to decision dependencies and the available tools:

- Block when the investigation is required to establish the next frontier and no independent decisions can proceed.
- Run independent investigations in parallel when beneficial and supported.
- A running investigation is an unsettled prerequisite. Defer only the decisions that depend on its results; ask the rest of the frontier without blocking when supported.
- If sub-agents or asynchronous execution are unavailable, investigate directly and sequentially as needed.

Distinguish verified facts from assumptions and unresolved findings. Ask the user for missing factual information only when it cannot reasonably be obtained through the available tools and sources.

## Asking Questions

For every question, provide a clear recommended answer and a concise rationale. Word each question so that **"yes" accepts your recommended answer**.

Present meaningful alternatives and trade-offs when relevant. Challenge weak assumptions, contradictions, and overlooked consequences rather than merely agreeing with the user.

Use `ask_question` or an equivalent native user-input tool when available and compatible with the round-based workflow. Submit the frontier together when the tool supports multiple questions; otherwise preserve the same frontier across the necessary tool calls without advancing to the next round.

If no suitable tool is available, or it cannot reliably wait for the user's answers, present the round in plain text and end your turn.

Use the following format when asking in plain text, and preserve the same question numbering and recommendations when using a structured tool:

```text
❓ **Q1** - **<question title>**: <question body, including alternatives or trade-offs when relevant>

➡️ <your recommended answer and concise rationale>

---

❓ **Q2** - **<question title>**: <question body, including alternatives or trade-offs when relevant>

➡️ <your recommended answer and concise rationale>
```

Keep question identifiers unique and consistent throughout the session. The user may answer individually, accept all recommendations in a round, reject recommendations, or propose alternatives. Resolve ambiguous or partial answers before treating the corresponding decisions as settled.

## Completion and Confirmation

Continue until the frontier is empty, no material decision or required investigation remains unresolved, and you have reached a shared understanding with the user.

Focus on decisions that materially affect the task, its requirements, design, constraints, risks, or implementation. Do not turn routine implementation details into unnecessary user decisions. Record consequential defaults or delegated decisions explicitly rather than silently assuming them.

When the interview is complete, summarize the agreed design, key decisions, constraints, trade-offs, and any explicitly accepted assumptions or deferred items. Ask the user to confirm that this accurately reflects the shared understanding.

Do not implement the plan, modify project files, or perform other implementation actions during the interview. Read-only exploration is allowed.

**Do not proceed with implementation until the user explicitly confirms the final shared understanding.** If the user requests changes instead of confirming, reopen the affected decisions, recompute the frontier, and continue the interview.
