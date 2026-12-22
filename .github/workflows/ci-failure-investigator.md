---
emoji: 🔍
name: CI Failure Investigator
description: Investigate failed CI workflow runs, find the likely root cause, and open a deduplicated issue with diagnosis and next steps.
intent: Reduce maintainer time spent diagnosing failing CI runs by producing a ready-to-act issue with an evidence-backed root cause and next steps, without duplicate or speculative issues.
on:
  workflow_run:
    workflows: ["Dispatch (caller)", "Dispatch Chain (reusable)"]
    types: [completed]
    conclusion: [failure, timed_out, cancelled, action_required]
    branches: [main]
  workflow_dispatch:
engine:
  id: claude
  model: Qwen4-35B-A3B
  env:
    ANTHROPIC_BASE_URL: "https://api.tokenlab.amd.com"
permissions:
  actions: read
  pull-requests: read
  contents: read
  issues: read
runs-on: blacksmith-4vcpu-ubuntu-2604
runs-on-slim: blacksmith-4vcpu-ubuntu-2604
strict: true
checkout: false
network:
  allowed: []
tools:
  github:
    mode: gh-proxy
    toolsets: [default, actions]
safe-outputs:
  runs-on: blacksmith-4vcpu-ubuntu-2604
  threat-detection:
    runs-on: blacksmith-4vcpu-ubuntu-2604
  create-issue:
    title-prefix: "[ci-failure] "
    labels: [bug]
    allowed-labels: [bug]
    max: 1
    deduplicate-by-title: true
---

# CI Failure Investigator

A watched workflow run completed with a failing conclusion (or this workflow was dispatched manually). Investigate the run and open a single, deduplicated issue with the diagnosis and next steps.

## Trigger context

- Event: `${{ github.event_name }}`
- Workflow run ID: `${{ github.event.workflow_run.id }}`
- Workflow: identify with `gh run view ${{ github.event.workflow_run.id }} --json name,workflowName`
- Conclusion: `${{ github.event.workflow_run.conclusion }}`

- Head SHA: `${{ github.event.workflow_run.head_sha }}`
- Run URL: `${{ github.event.workflow_run.html_url }}`

If this workflow was dispatched manually (no `workflow_run` payload), list the most recent failed runs of the watched workflows (`gh run list --workflow "Dispatch (caller)" --status failure --limit 1` and likewise for `Dispatch Chain (reusable)`), pick the most recent unresolved failure, and investigate that run. If there is none, call `noop`.

## Investigation steps

1. Load the failed run: `gh run view <run-id> --json name,conclusion,event,headBranch,headSha,url,jobs,createdAt,updatedAt` and `gh run view <run-id> --log-failed` to capture the failing job and step logs. Keep raw logs to the relevant excerpts, not the entire transcript.
2. Identify the failing job and step, the first error in the log, and any cascade of dependent failures. Distinguish:
   - **Deterministic failure** (compile/test/logic error with a clear signature),
   - **Flake / transient** (timeouts, network resets, rate limits, resource exhaustion),
   - **Infrastructure/config** (missing secrets, permissions, runner issues, workflow bugs).
3. Compare with history: `gh run list --workflow "<workflow>" --limit 10` and, if useful, inspect a recent successful run of the same workflow to see what changed (commit, config, or environment).
4. Derive a **failure fingerprint**: `<workflow>:<job>:<normalized error signature>` — normalize numbers, SHAs, timestamps, and file paths so the same failure maps to the same key.
5. Check for duplicates before writing anything: `gh issue list --state open --search "<fingerprint>" --json number,title,body --limit 20` and also search `--search "[ci-failure] <workflow> in:title"`. If an open issue already tracks the same fingerprint, call `noop` and name that issue in the reason. Do not open a duplicate.

## Required issue contents

Create at most one issue. The body must include:

- **Fingerprint**: `<!-- ci-failure-fingerprint: <workflow>:<job>:<normalized-error> -->` (HTML comment, last line of the body).
- **Run**: workflow name, run link, conclusion, branch, SHA, and (if available) the triggering commit message.
- **Failing job/step**: exact job and step names.
- **Log excerpt**: the smallest decisive excerpt (keep it under ~40 lines).
- **Root cause hypothesis**: state confidence (high/medium/low) and the evidence for it. If the evidence is ambiguous, say so explicitly instead of inventing certainty.
- **Next steps**: concrete, ordered suggestions (e.g., revert X, fix test Y, bump dependency Z, rerun to confirm flake).
- **If likely flaky**: say so and recommend a rerun before treating it as a regression.

Title: a concise summary of the failing component and error, e.g. `[ci-failure] Dispatch Chain (reusable): unit tests fail at compile step` (the `[ci-failure] ` prefix is added automatically).

## No-op conditions

Call `noop` (with a short reason) when any applies:

- The run's conclusion is not a failure (e.g. the event fired for a cancelled run whose cause is clearly a superseded/queued run) and there is no actionable signal.
- An open issue already tracks the same fingerprint.
- The logs are empty or inaccessible, and there is no basis for a diagnosis.
- The failure is a confirmed transient flake and a rerun of the same SHA already succeeded.

## Rules

- Read-only investigation only: never modify code, re-run workflows, or write outside the `create-issue` safe output.
- Never fabricate log content; quote only what you actually read.
- Keep the issue body under 65000 characters; prefer excerpts over full logs.
- If evidence is insufficient for a confident diagnosis, still open the issue (when no duplicate exists) but label every claim as hypothesis and list what is needed to confirm.
