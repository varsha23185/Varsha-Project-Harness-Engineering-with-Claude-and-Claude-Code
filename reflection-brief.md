# Harness Engineering with Claude and Claude Code

**Name:** Varsha Ganesan  
**Date:** 26 November 2026

---

## 1. System 1 – Stop-Reason-Driven Agentic Loop

**Project:** Claims Intake Agent – Dynamic Decomposition

The first system implements an agentic loop controlled by the model's `stop_reason`. Instead of assuming that every model response completes the task, the loop checks whether the model has requested tool execution or has finished its response.

**Implementation evidence:**
- Implementation file: `claims_intake/loop.py`
- Main function: `run_agentic_loop()`
- Trace file: `claim_01_kitchen_fire.jsonl`

The observed stop-reason sequence was:

`tool_use → end_turn`

This represents two turns:

1. The first response returned `tool_use`, indicating that the agent needed to execute a tool.
2. The second response returned `end_turn`, indicating that the agent had completed its response.

The implementation continues the loop for `tool_use`, returns for `end_turn`, and raises an `UnexpectedStopReason` exception for unsupported stop reasons rather than silently retrying.

The test suite also checks normal completion, tool execution followed by another turn, and unexpected stop reasons.

**Key learning:** The model's stop reason should control the orchestration flow. Explicit handling of each supported state makes the agent more predictable and prevents silent failures.

---

## 2. System 2 – Context Engineering and Token Optimization

The second system focuses on reducing the amount of context supplied to the model while retaining the information required to answer questions correctly.

The token count was measured using the Anthropic `messages.count_tokens` endpoint.

| Metric | Result |
|---|---:|
| Baseline tokens | 38,708 |
| Assembled tokens | 16,873 |
| Token reduction | 56.41% |

The assembled context contained the following sections:

| Context section | Tokens |
|---|---:|
| Case facts | 204 |
| Resolved refund | 406 |
| Resolved subscription | 492 |
| Active section | 15,789 |

The compression API results were:

- Refund: 12,334 input tokens and 393 output tokens.
- Subscription: 11,475 input tokens and 479 output tokens.

**Evaluation results:**
- Normal evaluation: 6 out of 6 questions passed.
- Control evaluation: 1 out of 2 questions passed.

The evaluation covered refund amount, cancellation reason, AVS mismatch, card details, prorated refund, and the exact `in_progress` status.

The control evaluation showed the importance of retaining structured facts. In particular, the exact active status was not successfully recovered in the control run.

**Key learning:** Context optimization is not simply about removing as much information as possible. It requires balancing token reduction with the preservation of important facts and exact values.

---

## 3. System 3 – Claude Code Configuration and Guardrails

The third system explores how Claude Code can be configured with project-level instructions, scoped rules, skills, and tool restrictions.

The configuration includes:

- Project-level Claude Code instructions.
- Rules scoped to relevant source directories.
- A deploy-check skill.
- Tool allowlists for limiting the actions available to the skill.
- Validation of the configuration and supporting evidence.

The React rule uses path-specific matching:

```yaml
paths:
  - "src/components/**/*"
  - "src/pages/**/*"
```

The deploy-check skill uses forked context and an explicit tool allowlist. The allowed tools include reading, searching, locating files, and selected Git and GitHub CLI commands.

The validation output reported **35 checks passed** and returned an OK result.

The evidence includes the Claude directory structure, individual rule files, skill configuration, validator output, and System 3 test log.

The documented example path `~/.claude/skills/deploy-check-strict/` should be understood as a user-level configuration example, not as a claim that this exact directory was created in the project.

**Key learning:** Clear project instructions, scoped rules, and restricted tool permissions help make AI-assisted development more consistent and controlled.

---

## 4. System 4 – Multi-Shift Quality Monitoring and Orchestration

The fourth system implements a multi-tier state architecture for monitoring manufacturing defects across shifts.

The architecture separates information into:

- **Hot tier:** Current operational state stored in `hot_state.json`.
- **Warm tier:** Defect records stored in SQLite.
- **Cold tier:** Monthly Markdown summaries derived from the warm tier.

The orchestration pipeline retrieves new defects, builds the relevant context, invokes the appropriate processing flow, and updates the operational state.

**Test evidence:**

The System 4 test log reports:

- 33 tests collected.
- 33 tests passed.
- Execution time: 0.91 seconds.

The tests cover tiered state, the invocation pipeline, crash recovery, and fork-scratchpad behavior.

**Hot-state evidence:**

The recorded size of `data/hot_state.json` was **965 bytes**.

**Warm-tier SQL evidence:**

The warm-tier implementation is located in `shift_monitor/warm.py`.

It creates the following indexes:

- `idx_defects_shift_ts` on `(shift, ts)`.
- `idx_defects_ts` on `(ts)`.

The indexed retrieval method is `defects_since()`, which retrieves records newer than a supplied timestamp, orders them by timestamp, and applies a limit.

The test `test_defects_since_uses_index_and_does_not_load_full_table` checks the query plan for index usage and verifies the retrieval behavior.

The exact total number of records in the warm database and the runtime query-plan output were not separately captured, so no specific warm-tier total is claimed here.

**Shift C execution evidence:**

The recorded Shift C execution returned **17 new defects** using the warm-tier retrieval mechanism. The exact total number of records in the warm database was not separately captured, so I have not claimed an unverified full-table total.

The generated summary identified defects associated with capacitor-bank-C-7 and lot `2026-0430-B`, along with a repeated low-severity VP-4 vent-squeal issue. The output recommended lot quarantine.

**Key learning:** Separating hot, warm, and cold state helps manage information at different levels of detail. SQL-side filtering and indexing support efficient retrieval, while persistent state and recovery mechanisms help maintain continuity between shifts.

---

## 5. Overall Reflection and Comparison

Across the four systems, the main lesson was that successful AI-assisted engineering requires more than generating code. The surrounding architecture, context management, configuration, testing, and evidence collection are equally important.

The four systems demonstrated different engineering principles:

1. **Agentic orchestration:** System 1 showed how explicit stop-reason handling controls an agent's execution loop.
2. **Context optimization:** System 2 demonstrated a 56.41% reduction in token usage while maintaining full performance on the normal evaluation set.
3. **Configuration and guardrails:** System 3 demonstrated how scoped rules, skills, and tool restrictions can guide AI-assisted development.
4. **State management and recovery:** System 4 demonstrated how tiered storage, indexed SQL retrieval, and orchestration can support a multi-shift monitoring workflow.

The testing evidence was important because it provided a way to verify the behavior of each implementation rather than relying only on generated code or explanations.

---

## 6. Challenges and Lessons Learned

One concrete issue I encountered was `RuntimeError: ANTHROPIC_API_KEY is not set` during the first API-backed application run, even though the test suite had passed. I fixed this by configuring the API key and Vocareum base URL in the project terminal. This showed me that passing local tests does not necessarily mean the external API environment is correctly configured. In future, I would add a startup preflight check for the API key, base URL, and selected backend before beginning an API-backed run.

One of the main challenges was understanding how the different components worked together rather than treating each feature as an isolated implementation.

Some important lessons from the work were:

- Read the existing project structure before changing implementation details.
- Use explicit control flow instead of relying on assumptions about model responses.
- Measure token usage instead of estimating context savings.
- Preserve important structured information during context compression.
- Apply scoped configuration rules and restrict tools to the actions required.
- Use automated tests to validate expected behavior and failure cases.
- Capture execution outputs and implementation details as evidence.
- Distinguish between verified results and values that have not been measured.

The process also highlighted the importance of reproducibility. A result is more useful when it can be connected to a test, execution log, trace, or implementation file.

---

## 7. Conclusion

This project provided practical experience with harness engineering and the design of reliable AI-assisted systems.

The four implementations covered agentic control flow, context engineering, Claude Code configuration, and multi-tier orchestration. Together, they demonstrated that reliability depends on the engineering around the model: explicit execution rules, carefully selected context, controlled tool access, persistent state, automated testing, and verifiable evidence.

The most important takeaway is that an AI system should not only produce a useful result; its behavior should also be controlled, testable, explainable, and supported by evidence.