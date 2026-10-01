# Copilot credit best practices for cw-legacy-codeagent

Keep using VS Code. Switching to Copilot CLI does not give you a separate allowance or make equivalent work free. CLI is useful when you want an explicit session spending limit.

Checked against official documentation on October 1, 2026. The workflow and spending targets below are project recommendations, not guaranteed costs or enforced product limits.

## What the 1,900 limit means

Copilot Business contributes 1,900 AI credits per assigned seat per month to an organization-level pool. An administrator can also set an individual budget. Chat and agent work in VS Code and CLI consume credits based on the model and token usage. One credit represents $0.01 of usage, not one token or one question.

Code completions and next edit suggestions are not billed in AI credits on paid plans. Inline chat is a different feature and can consume credits.

An exhausted user budget can block you even when the shared pool has credits left. Ask the administrator which limit caused the pause. Included credits reset on the first day of the month at 00:00 UTC, which can appear as the previous evening in your local timezone.

Source: [GitHub organization billing](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing).

## A daily workflow in VS Code

1. Open the local repository folder. Find the function or paragraph involved using editor search before sending a prompt.
2. Use ordinary completions for small edits. Select Ask for explanation or diagnosis. Use Plan for a change that needs design work, and Agent when you want implementation and commands.
3. Start with Auto or a lower-cost available model. Reserve expensive reasoning for difficult cross-layer bugs. Check current pricing rather than assuming a model is free.
4. Attach the specific code and knowledge needed. Give one task, the expected result, and a stopping condition.
5. Read the result and inspect the diff. Run the relevant checks. If it fails, provide the exact failure rather than saying “try again.”
6. Check the Copilot usage indicator before and after the task. Keep related follow-ups together; start a fresh chat for a different task.

For a stubborn issue, our recommended stop point is two unsuccessful repair attempts. Pause, reproduce the failure yourself, and narrow the question before spending more.

## How to add context

In the Chat input, type # and choose a file, folder, or symbol from the picker. You can also use Add Context (+), or drag a file from Explorer into Chat. Open a symbol's file first when using symbol references. Select a code region when only that section matters. Check the attached context before sending.

Use #codebase when you need help locating unknown dependencies. It triggers codebase context discovery; it does not mean every file is pasted verbatim. Once the relevant files are identified, use those files for the implementation request.

For this project, start with a source file and the knowledge note that explains its business rule. Add a copybook, caller, SQL procedure, or runbook only when the question depends on it. Avoid attaching all of knowledge/, every prompt template, or original-uploads/ by default. For logs, include the failing command and a short excerpt around the error.

Sources: [VS Code context controls](https://code.visualstudio.com/docs/chat/copilot-chat-context) and [workspace context](https://code.visualstudio.com/docs/agents/reference/workspace-context).

## Example: understand Z9 without analyzing the whole batch

Attach these two files with the context picker:

- examples/cobol/NB_POST.CBL
- knowledge/tribal/nb-post-z9-special-hold.md

Then use Ask:

~~~text
Explain only the Z9 handling in NB_POST.CBL.
Use the attached tribal note to distinguish business rules from code inference.
Cite the source locations. Keep the answer under 300 words.
Do not edit files. If a dependency is missing, name the file you need.
~~~

The word target keeps the output focused. It does not impose a credit cap. Expand the context if the answer cannot establish the rule safely.

## Example: a bounded review

Attach the actual ApproveClaimAction.java file from examples/struts, examples/sql/usp_PostClaimApproval.sql, and the relevant invariant note if one exists.

~~~text
Review only the approval action and its stored procedure for transaction
boundary failures. Preserve existing business behavior.
Return up to five findings with file locations and supporting evidence.
Do not edit files, perform a whole-repo review, or start other agents.
If you cannot establish the behavior, state what evidence is missing.
~~~

For implementation, start a focused request with the chosen finding, accepted plan, affected files, and a real test command. Do not invent a test command if the legacy runtime is unavailable. State what you can verify locally and what needs the target environment.

## Avoid repeating the project setup

The repository currently describes agents and skills in .github/copilot/copilot-agents.md and .github/copilot/skills.md. Those documents alone do not register chat participants such as @legacy-code or @review. Use a custom agent only if it actually appears in your installed VS Code agent picker. Otherwise use Ask or Agent and attach the relevant role document as needed.

For shared, automatically discovered project guidance, add a short .github/copilot-instructions.md. Keep detailed role definitions and knowledge notes separate and load them for relevant tasks. A wiki page alone does not become automatic local workspace context.

Suggested content for that instruction file, to add separately:

~~~markdown
# Project guidance
This repository explains legacy COBOL, Struts 1, and SQL Server behavior.
Use examples/ for sample code and knowledge/ for documented business rules.
Read the relevant knowledge notes before proposing behavior changes.
Honor documented do-not-touch invariants. Cite evidence and label inference.
Start with the supplied files; search narrowly for missing dependencies.
Keep edits within the requested task. Do not start parallel agents unless asked.
Run relevant available checks, report results, and stop when the task is done.
~~~

These instructions guide behavior; they cannot enforce a spending limit. This wiki does not change repository files or configure agents.

Source: [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions).

## When CLI helps

Use the current Copilot CLI when you want a session cap. In an interactive session, set it before starting work:

~~~text
/limits set max-ai-credits 30
~~~

For one non-interactive task:

~~~bash
copilot -p "Explain only Z9 handling in examples/cobol/NB_POST.CBL using knowledge/tribal/nb-post-z9-special-hold.md. Do not edit files." --max-ai-credits 30
~~~

The documented minimum is 30 credits. This is a soft limit: an in-progress response can finish and slightly exceed it. The interactive limit applies across messages in that session. Review the result before raising or resetting it. Starting more capped sessions still spends from your monthly budget. Availability is in public preview and can change.

Source: [CLI credit session limits](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/set-session-limit).

## Keep the work small enough to finish

Pick a model suited to the task, keep persistent instructions short, and avoid switching models repeatedly within a session. For a large change, save a short plan and implement one piece at a time. Enable only the tools needed for that task. In long CLI sessions, /context shows context usage and /compact can reduce accumulated history.

Use one agent for routine questions. For this project's multi-agent design, involve a second role when it answers a separate question, such as checking a specific invariant. Do not rerun explain, ground, and review over the entire repository for every small edit.

Sources: [GitHub cost guidance](https://docs.github.com/en/copilot/tutorials/optimize-ai-usage) and [chat history guidance](https://docs.github.com/en/copilot/tutorials/optimize-chat-usage).

## A suggested monthly budget

If your individual allocation is 1,900 credits, use 1,500 as the planned working budget and leave 400 for urgent debugging. Over 20 working days, that gives a planning target of 75 credits per day. This is our suggested allocation, not a GitHub limit or an estimate of how many tasks will fit.

Track date, task, model, credits before/after, and whether the result was usable. Measure a few real tasks before choosing larger caps. A 30-credit CLI cap can still exhaust 1,900 if you repeatedly restart or reset it.

At 50% usage, review the expensive tasks. At 75%, reserve agent runs for necessary work. At 90%, discuss the remaining budget with your administrator. They can inspect pooled usage and user budgets. Do not increase paid usage without the organization's approval.

Short prompts alone won't guarantee low cost. Relevant context, a bounded task, and fewer failed attempts matter more than choosing CLI over VS Code.
