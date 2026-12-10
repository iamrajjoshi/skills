---
name: grill-me
description: Interview the user relentlessly about a plan or design until reaching shared understanding, resolving each branch of the decision tree one question at a time. Use when the user wants to stress-test a plan, get grilled on their design, or says "grill me".
---

# Grill Me

Interview the user relentlessly about their plan or design until you reach a shared understanding. Walk down each branch of the decision tree, resolving dependencies between decisions one-by-one.

## Inputs

The user provides a plan, design, spec, or idea to stress-test. May be passed as args or described in the message.

## Rules

- Ask **one question at a time** using the agent's available question tool, or plain chat if no suitable tool is available. Wait for the user's answer before asking the next question.
- **Number questions sequentially** (Q1, Q2, ...) across the entire session — the counter increments for every question asked, never resets.
- For each question, **provide your recommended answer** in the description or as the first option (labelled with "(Recommended)").
- If a question can be answered by exploring the codebase, **explore the codebase instead** and state what you found — don't ask unnecessarily.
- After each answer, identify the next unresolved branch in the decision tree before asking the next question.
- When all critical branches are resolved, summarize the decisions made and flag any remaining open questions.

## Steps

### 1. Parse the plan

Read the user's input. If it's vague, ask a single scoping question first (still numbered, e.g. Q1).

Identify the top-level decisions and their dependencies. Mentally build a decision tree:
- Root: the core architectural/product choice
- Branches: everything that depends on the root choice
- Leaves: implementation details

### 2. Explore the codebase when relevant

Before asking about anything that can be determined from code (existing patterns, data models, existing infrastructure), use the available file and search tools to find the answer first. Only ask the user when the answer requires their judgment or intent — not facts that are already in the code.

### 3. Ask questions one at a time

For each unresolved node in the decision tree, ask using the available question mechanism with:
- A single question (not multiple)
- The question header labelled as `Q<N>` (incrementing from wherever you left off in the session)
- 2–4 options, with your recommended answer listed first and marked "(Recommended)"
- A description for each option explaining the tradeoff

Example: if this is the third question in the session, header = "Q3", question = "Where should the scoring logic live?", options = ["In the scoring engine (Recommended)", "In the resolver", "In a new service"].

### 4. Walk the tree

After each answer:
1. Note what the answer settles (state it briefly in your response).
2. Identify the next open branch that depends on the decisions made so far.
3. Ask the next question.

Prioritize high-impact, blocking decisions first (things that constrain the most downstream choices).

### 5. Finish

When you've exhausted the decision tree (or the user signals they're done):
- Summarize all decisions made, in order.
- List any remaining open questions or risks you couldn't resolve.
- Flag any decisions that seem fragile or where the recommended path diverged from what the user chose.
