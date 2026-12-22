---
emoji: ❓
name: Issue Clarifier
description: Analyze newly opened issues and ask for missing details when they are unclear.
intent: Reduce maintainer time spent triaging issues by surfacing missing information at open time, so issues become actionable without back-and-forth.
on:
  issues:
    types: [opened]
runs-on: blacksmith-4vcpu-ubuntu-2604
runs-on-slim: blacksmith-4vcpu-ubuntu-2604
engine:
  id: claude
  model: Qwen4-35B-A3B
  env:
    ANTHROPIC_BASE_URL: "https://api.tokenlab.amd.com"
permissions:
  actions: read
  contents: read
  issues: read
  pull-requests: read
checkout: false
network:
  allowed: []
tools:
  github:
    mode: gh-proxy
    toolsets: [default]
safe-outputs:
  runs-on: blacksmith-4vcpu-ubuntu-2604
  threat-detection:
    runs-on: blacksmith-4vcpu-ubuntu-2604
  add-comment:
    max: 1
---

# Issue Clarifier

A new issue was opened: #${{ github.event.issue.number }}.

Read the issue (`gh issue view ${{ github.event.issue.number }} --json title,body,author,labels`) and decide whether it is actionable as written, or missing details a maintainer needs before acting on it.

## What "clear enough" means

An issue is actionable when it states, as applicable:

- **Bug reports**: what happened vs. expected, reproduction steps or a minimal repro, environment/version, and relevant logs or error output.
- **Feature requests / tasks**: the problem being solved or goal, scope or acceptance criteria, and any constraints the author already knows.
- **General questions / chores**: enough context (goal, links, constraints) that someone could start without guessing.

Be lenient: if a maintainer could reasonably act on it without guessing, it is clear enough. Do not nitpick style, length, or formatting.

## If the issue is clear

Call `noop` with a one-line reason (e.g. "issue has repro steps and expected/actual behavior"). Do not comment.

## If the issue is missing details

Add exactly one concise comment that:

- thanks the author briefly (one clause, not a paragraph),
- lists only the missing information as a short bulleted list,
- asks at most 3–4 targeted questions, each tied to a concrete gap,
- does not speculate about solutions, assign blame, or restate the issue back.

Do not comment if critical information is already present somewhere in the issue (check comments too), if the issue was opened by a bot, or if it is a duplicate that already links to its source. Use `noop` in those cases.

Never modify the issue body, labels, or assignees; the only allowed output is one comment via the `add-comment` safe output (or `noop`).
