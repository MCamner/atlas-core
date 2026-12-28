---
name: verifier-atlas-core
description: Verify an atlas-core change by running this checkout's bounded CLI against temporary local evidence and reading run, event, status and inspect documents. Use for routing, evaluation, stop-reason or CLI changes that need actual runtime proof. Not for test suites, security audits, releases or live provider qualification.
---

# Verify Atlas Core runtime

## Evals

### Should trigger

- "verify the routing fix against a real CLI run"
- "does status agree with the completed Atlas run?"
- "show runtime evidence for the observation change"

### Should not trigger

- "run Atlas Core CI" — follow AGENTS.md
- "audit Atlas security" — use the security review workflow
- "verify the Atlas One page" — use that repo's UI verifier

## Exact-checkout CLI

Use an existing Python 3.10+ runtime, preferably the checkout's .venv interpreter.
Do not sync, upgrade or install just to make a probe run. Set absolute paths so
worker processes and old-checkout comparisons resolve the same source:

```bash
VERIFY_CHECKOUT="$PWD"
VERIFY_PYTHON="$PWD/.venv/bin/python"
atlas_verify() {
  PYTHONDONTWRITEBYTECODE=1 PYTHONPATH="$VERIFY_CHECKOUT" \
    "$VERIFY_PYTHON" -m atlas_core.cli "$@"
}
atlas_verify --help
atlas_verify routes
```

A missing interpreter or dependency is BLOCKED. The default CLI run is bounded
and deterministic; it does not select a live model adapter. Do not add --repo
(GitHub), --mqobsidian-path, memory output or --unsafe-legacy-unbounded for this
baseline. Those are different integration or mutation claims.

## Run with real local evidence

```bash
VERIFY_DIR="$(mktemp -d)"
mkdir "$VERIFY_DIR/repo"
printf '# Fixture\n\nA tiny documentation-only project.\n' > "$VERIFY_DIR/repo/README.md"
RUN_ID="$(atlas_verify create)"
atlas_verify run "Review README documentation" --repo-path "$VERIFY_DIR/repo" \
  --run-id "$RUN_ID" --event-log "$VERIFY_DIR/events.jsonl" \
  --max-iterations 2 --wall-seconds 10 --json > "$VERIFY_DIR/run.json" 2> "$VERIFY_DIR/run.err"
atlas_verify status "$RUN_ID" --event-log "$VERIFY_DIR/events.jsonl" --json
atlas_verify inspect "$RUN_ID" --event-log "$VERIFY_DIR/events.jsonl" --json
atlas_verify events "$RUN_ID" --event-log "$VERIFY_DIR/events.jsonl"
```

Capture the run exit code before any JSON reader. Check atlas-run.v1,
atlas-status.v1, atlas-inspect.v1 and atlas-event.v1 documents where relevant.
Verify that the run ID agrees, source paths identify the temporary README and
reported SHA-256 agrees with those exact bytes. Review the chosen route,
iterations, final evaluation, stop reason, uncertainties and any unmet criteria.
A documentation fixture may legitimately lack evidence needed for a passing
review; that is not permission to fabricate success or loosen a criterion.
stop_reason=passed alone does not prove the route or review claim.

## Neighbouring probes

Use a missing --repo-path, unknown option, an empty fixture directory, or a
repeated run ID/event log, as relevant. Capture the refusal and actual exit
code. Never corrupt a real log to test recovery. If testing cancellation, cancel
only a run ID and temporary log created here. Do not claim retry is verified
unless a real runtime trace contains the intended retry and its outcome.

## Evidence boundary

These probes establish deterministic CLI behavior and local source observation.
They do not prove Ollama, OpenAI, MQ adapters or a deployed service works. Live
model/adaptor checks require an explicit request and separate current evidence.
Do not edit integrations/chatgpt-skill: that is generated from
atlas_core/skill_generator.py. This verifier is a separate repo-local skill.

## Shared verification rules

Read the current repo instructions. Inspect Git status, origin/main..HEAD and
the diff against origin/main, including untracked files. State the runnable
claim; for docs-only work without one, report SKIP. For an already merged fix,
name its commit or comparison. Run this checkout's command or screen, not an
installed copy and not an imported internal function. A successful test suite
is not this skill's runtime evidence.

Use temporary artifacts and fresh browser profiles. Capture stdout, stderr,
exit codes or screen excerpts, including at least one nearby failure/edge case.
For before/after, extract the selected base commit into another temporary
checkout and use identical inputs with separate output/state directories.

Report only; fix faults only when the task includes fixing. Do not publish,
push, promote memory, call paid models or change services without separate task
authorization. Stop only processes started by this run. Compare source-repo Git
status before and after probes; never reset or clean the user's work. Keep raw
captures outside the repo and redact private paths, hosts and secrets.

## Report

Lead with PASS, FAIL, BLOCKED or SKIP, then the claim. Give each command or UI
action, exit code and short evidence excerpt. Label fixture/mock data and name
untested paths. Separate offline behavior, rendering, actual source reads and
live model/MQ integration. Missing evidence is unknown, not healthy.
