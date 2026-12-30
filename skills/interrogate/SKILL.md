---
name: interrogate
description: "Use for \"interrogate\", \"adversarial review\", \"multi-model review\", \"challenge this\", \"stress test this code\", \"find blind spots\", or \"tear this apart\". Adversaries try to break a change or design, and only findings proven by a run survive."
disable-model-invocation: true
---

# Interrogate

Adversaries try to break a change or a design. A finding survives only when a run proves it. Report the findings. Do not apply fixes.

## Frame

The scope is what the user names. Otherwise it is the branch diff from its merge base with the base branch, through the working tree. State the intent with the **in-your-own-words** skill, from the user's message, the commits, and the PR description. Ask the user when the intent is unclear.

## Test the rules first

Do this before the first round when the result depends on stored data or on the order of events. Adversaries then look for what tests can't see. Skip it for other changes, and say so in the output.

1. Write the statements that are always true of the result, from the intent and not from the code. Examples: the order of the jobs does not matter, running a job again changes nothing, an unrelated record changes no other result.
2. Test each statement on random histories, through the real code. Mix everything in the same history: any order, repeats, changes, and groups below and above every threshold. A test that covers any order only for small groups, and large groups only in order, misses what needs both.
3. List every event that can change the stored data, such as a reset, a re-run, an edit, a hide, a delete, and a restore. Run each one before and after the result is stored.
4. When the change writes under a lock or reads a growing table, time it with the **benchmark-checklist** skill, on data that the real code wrote.

A failure is a finding. Fix it before the first round when the user asked for fixes. Give the statements, the tests, and the list of events to every adversary.

## Fan out

Run Phase A steps 3 and 4 and Phase B of the **arena** skill, with four changes. Read the `interrogate reviewers` line in place of `arena runners`. Copy the scope's uncommitted changes into each worktree. Spawn each adversary as a general-purpose subagent (`generalPurpose` in Cursor). In place of the arena task and rationale, give each adversary the scope, the intent, and this brief:

> Break this change. Prove each finding with a run against the real code, such as a failing test, a repro script, or command output that shows the wrong behavior. For a design or plan, run a prototype or probe the current tree. Keep repros in your own worktree. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.

## Verify

Verify each finding per arena Phase F by rerunning its command. Keep a finding when the output shows the failure and the failure breaks the intent. Merge findings that share a root cause.

Drop a finding when its command does not show the failure. When it does, but you think the intent allows it, you need one of these to drop it:

- the user's words that allow it, from this task or the docs they approved
- the user's OK

Until then it is open. Do not change the docs or the intent to allow it. Do not tell the next adversaries that it is decided.

Skip arena Phases C, D, and E. Adversaries find different failures, so the verdict keeps every verified finding, not one adversary's list.

## Rounds

When the user asks to fix and review until it is clean, fix between rounds. The adversaries still only report.

- You are done when fresh adversaries find nothing real on the final commit and no finding is open. Any commit after a round needs another round, docs and tests included.
- A round may cover only the new commits. The last round on product code covers the whole change.
- When two rounds in a row find problems in the same code, apply the **attack-the-premise** principle skill before the next fix.

## Output

- **Intent**: the restatement.
- **Findings**: for each verified finding, the command, its output, how it breaks the intent, and the adversaries that found it. Say "no verified findings" when none survive.
- **Open**: each finding that is real but that you think the intent allows, with the question for the user.
- **Dropped**: for each adversary, the count of dropped findings and why.
