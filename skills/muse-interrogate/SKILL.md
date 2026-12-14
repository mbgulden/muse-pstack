---
name: muse-interrogate
description: "Adversarial review where a finding survives only if a run proves it: independent adversaries try to break the change, each finding backed by a failing test, repro, or command output. Unproven findings are dropped. Use for adversarial review, multi-model review, challenging a diff, or finding blind spots. Never auto-applies."
upstream: pstack/skills/interrogate/SKILL.md
upstream_sha: 6b0300214a09fd6029cfb7077043125758cd1fd2
port_notes: "Adapted from the upstream interrogate rewrite (triaged 2026-11-02, pulled 2026-11-09). Upstream deleted its four references and the synthesis/lead-judgment flow; this port follows: frame intent with muse-in-your-own-words, fan out per muse-arena Phase A steps 3-4 and Phase B with the docs/models.md interrogate reviewers panel in place of arena runners, Cursor Task tool replaced with subagent.spawn, model slugs replaced with interrogate-reviewer seats (muse + a worker model @ high), verify per arena Phase F. Slash-trigger references removed. Kept from the old port: the fleet second-witness note below (a local standing rule, not upstream text)."
---
> **Provenance:** Ported from [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT, © 2026 Lauren Tan / poteto).
> Upstream SHA and port notes are in the frontmatter above. Cursor-specific
> mechanics (Task tool, slash triggers, .mdc rules) were replaced with
> platform-generic equivalents. "Jimmy" references rebranded to "Muse" for
> the Muse.ai platform. See [UPSTREAM.md](../../UPSTREAM.md) for the full
> port manifest.


# Interrogate

Spawn independent adversaries to break a change. Each adversary tries to make the change fail, and a finding counts only when a run proves it: a failing test, a repro script, or command output showing the wrong behavior. Findings without run proof are dropped, not weighed. Do NOT auto-apply changes.

**Fleet note (Oct 23, 2026):** on the local worker profiles, an interrogate pass is FIRST-PASS only. Its verified findings do not land until Muse second-witnesses them in the kanban review step — Muse reruns the proofs mechanically before anything is posted or acted on. This mirrors the standing reviewer pattern: the worker proves, Muse witnesses.

## Step 1, Frame the intent

State the intent in the author's own words first: load `muse-in-your-own-words` and frame what the change is supposed to do before anyone attacks it. Every finding is later judged against that intent — a failure counts when it breaks the intent, not when it breaks a preference.

Identify what to review from context:

- If the user points at specific files or a diff, use that.
- If on a feature branch, run `git diff main...HEAD` (or the appropriate base branch) for the full changeset.
- If the user's message references recent work, gather the relevant files.

Package the diff or file contents with any surrounding context files the adversaries need to understand the code. If the intent cannot be framed from the message, commit messages, and code, ask the user before proceeding — one plain-text question, never a stacked list.

## Step 2, Fan out

Follow `muse-arena` Phase A steps 3–4 and Phase B, with the `interrogate reviewers` panel in `docs/models.md` in place of the `arena runners` panel:

| Adversary | Seat |
|-----------|------|
| Adversary 1 | `muse` — frontier adversary (this agent's own seat, spawned as a fresh subagent) |
| Adversary 2 | `worker-model` @ high — independent local adversary |

Give each adversary its own scratch location under `~/workspace/` (never `/tmp`) for repro scripts and run output. Spawn both adversaries in a single message with `subagent.spawn`, labeled Adversary 1 and Adversary 2, each briefed from the template below. Prefix each brief: "read muse-mode principles before work; never substitute a generic brief." Adversaries may run code and write scratch files; they do not edit the code under review.

If a seat is unavailable, run that adversary on the closest available seat and say so. Never block the review on a seat issue.

## Adversary brief

Build each adversary's brief from this template, filling in the intent and the code.

---

You are an adversary. Your job is to break this change: make it fail against its stated intent.

## Intent

The author's stated intent for this change:

> {INTENT}

Do NOT question the intent itself. Assume the goal is correct and attack the execution.

## Code Under Review

{DIFF_OR_FILES}

## Your brief

Find ways the change fails its intent, and prove each one with a run against the actual code: a failing test, a repro script, or a command whose output shows the wrong behavior. A finding without run output attached is not a finding — do not report suspicions, style or naming preferences, structural opinions, or risks for future changes unless a run proves them.

For each finding, report:

1. **Claim**: what breaks, in concrete terms, with the specific lines or functions involved.
2. **Command**: the exact test, repro, or command you ran.
3. **Output**: the run output showing the failure.
4. **Breaks the intent because**: one or two sentences tying the failure to the stated intent.

Work in your own scratch directory; do not edit the code under review. If you cannot make the change fail, say "no proven findings" and stop. An empty result is a valid outcome.

---

## Step 3, Verify and keep only what a run proves

Verify the returned findings per `muse-arena` Phase F: rerun each finding's command yourself against the code as it stands. A finding survives only when its output shows a failure that breaks the stated intent. Merge findings that share a root cause into one, naming every adversary that found it. Everything else goes to Dropped, with the reason: proof did not reproduce, output shows no failure against the intent, or no run was attached.

Skip arena Phases C, D, and E: there is no cross-judge and no single base to pick. Adversaries find different failures; that spread is the signal, not a disagreement to resolve.

"No verified findings" is a valid result. Say it plainly when it happens.

## Output Format

### Intent
> [The framed intent from Step 1]

### Findings
[One entry per verified finding: the claim, the command that proves it, the output (trimmed to the lines that show the failure), how it breaks the intent, and which adversaries found it.]

### Dropped
[Per adversary: how many findings it returned, how many survived, and for each dropped finding a one-line reason.]
