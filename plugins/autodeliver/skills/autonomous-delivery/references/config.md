# `.autodeliver/config.json`

`/autodeliver:init` writes this file and every other command reads it. Commit it to the repo, since it holds no secrets.

```json
{
  "version": 1,
  "project": "Acme Portal",
  "mode": "cloud",
  "host": "github",
  "profiles": ["software"],
  "repo": "acme/portal",
  "main_branch": "main",
  "branch_prefix": "work/",
  "marker_prefix": "ACME",
  "label": "acme-review-fail",
  "work_dir": ".",
  "paths": {
    "handoff": "docs/delivery/HANDOFF.md",
    "decisions": "docs/delivery/DECISIONS_LOG.md",
    "roadmap": "docs/delivery/ROADMAP.md",
    "ledgers": "docs/delivery/ledgers/",
    "plans": "docs/delivery/plans/",
    "evidence": "docs/delivery/evidence/",
    "system": "docs/delivery/SYSTEM.md",
    "host_doc": "docs/delivery/HOST.md"
  },
  "ado": {
    "org": "https://dev.azure.com/acme",
    "project": "Portal",
    "repo": "portal",
    "git_name": "Delivery Bot",
    "git_email": "delivery@acme.example",
    "reports_branch": "delivery-reports"
  },
  "proof_full": ["npm test", "npx tsc --noEmit", "npm run build"],
  "proof_touched": ["npx vitest related --run", "npx tsc --noEmit"],
  "e2e": "npx playwright test",
  "review_checklist": [],
  "locales": ["en"],
  "staging": { "client": "tools/stg.sh", "test_account_domain": "example.com" },
  "gates": ["Production deploy needs the owner's approval in chat"],
  "hard_limits": [
    "Never push or merge to the main branch except the gate merging on PASS",
    "Never touch production without the owner's approval in chat",
    "Test accounts and test data only outside production",
    "Never commit or print secrets"
  ],
  "loop": { "cap": 5, "fail_review_cap": 10, "token_budget": null, "phase_tick_cap": 12 },
  "second_opinion": null,
  "merge": { "by": "reviewer", "pending_after_min": 20 },
  "design_review": { "lenses": ["zoom-out", "comprehension", "critic", "readiness"], "rounds": 2 },
  "models": { "strong": "claude-opus-5-5", "mid": "claude-sonnet-5-5", "plan": ["fable", "mythos"] },
  "token_log": true,
  "token_log_path": ".autodeliver/token_log.csv",
  "routines": {
    "environment_id": "env_…",
    "worker": "trig_…",
    "reviewer": "trig_…",
    "fixer": "trig_…",
    "usage_inspector": "trig_…",
    "security_sweep": "trig_…"
  }
}
```

| Field | Meaning |
|---|---|
| `mode` | `local` (subagents in one session) or `cloud` (routines fired by host events) |
| `host` | `github` (default) or `ado` (Azure DevOps). Picks the host-operations doc copied to `paths.host_doc` (`templates/docs/HOST-<host>.md`); the routine prompts stay the same for both |
| `ado` | Only for `host: "ado"`: the org URL, project, repo, the git identity commits are made as, and the branch that holds the usage and security reports (Azure DevOps has no issues the loop uses) |
| `profiles` | Built-in profile names, or inline objects (see `profiles.md`) |
| `marker_prefix` / `label` | The machine-readable markers in PR comments, and the label that fires the Fixer |
| `proof_full` | Run by the reviewer before **any** PASS, never scoped down |
| `proof_touched` | Run by the fixer on what it changed |
| `gates` | The only actions that wait for a human |
| `hard_limits` | Rules no session ever crosses. A limit over files ("no X in any file") covers every file the project writes: live files, backups, scratch files, plans, ledgers and logs. A copy that must keep X, such as a pinned original, is named as an exception in the limit itself, and the proof scans exactly that set |
| `paths.system` | The living system doc (`templates/docs/SYSTEM.md`): what is built now. Default `docs/delivery/SYSTEM.md` when an older config lacks it. Phases that change the system's shape update it; the weekly sweep checks it for drift |
| `design_review` | The fresh-eyes review of each phase plan before building (`design-reviewer` agent). `lenses`: which lenses run (default all four; `drift` is for the sweep, not here). `rounds`: re-review rounds before open findings become rulings (default 2). Missing block = these defaults. Read by the Worker and `/autodeliver:loop` from this file, so it needs no placeholder |
| `loop.cap` | Local loop rounds before it stops and reports (default 5) |
| `loop.token_budget` | Optional. Local loop: stop and report when this loop's tokens (input + output + cache write, from the token log) reach it. Unset by default. It stops the loop; it never makes a review shallower |
| `loop.phase_tick_cap` | Cloud: Worker ticks a phase may take before opening its PR; past it, or when the ledger's "Next" hasn't moved for three ticks, the Worker re-plans or splits the phase (default 12) |
| `merge.by` | `reviewer` (default): the Reviewer merges on PASS, pinned to the sha, and posts `<PFX>-MERGE-PENDING` if the merge is refused. `pipeline`: an **optional workaround** for when cloud permission checks keep refusing that merge. The Reviewer only posts PASS, and an external scheduled pipeline (`templates/merge-gate/`) completes PASS heads |
| `merge.pending_after_min` | Minutes a PASS head may stay open before the Worker and `doctor` flag it (default 20; about 180 with the hourly merge pipeline, about 30 with the 10-minute server timer) |
| `second_opinion` | Optional reviewer from another model vendor: `{"command": "<CLI that reads a prompt on stdin and prints findings>", "timeout_s": 600}`, for example a read-only, non-interactive Codex or Gemini CLI call. The gate verifies each item itself; a failure never blocks a verdict. In cloud mode the CLI and its key must be installed in the environment |
| `loop.fail_review_cap` | Cloud FAIL reviews per PR before the Worker takes over (default 10) |
| `models` | `strong`: the model for design review, reviewing, fixing, simplify, checks, fact checks and security, and the lowest tier that work is handed to (Opus when unset); for building too, unless the owner set `build.external` (below), whose builder may build the tasks that fit. `mid`: the usage inspector only. `plan` (optional, `models.plan`): name fragments of planning-tier models (default `["fable", "mythos"]`). A local session whose model id contains one of them plans and checks, and hands the build and the fixes to the strong tier (playbook section 11); if `strong` itself matches `plan`, hand-overs use Opus. Cloud routines use `strong` and `mid` only |
| `token_log` | **On by default.** The plugin hook appends token usage per role and round to `token_log_path` (CSV, git-ignored). Set it to `false` to turn it off. It only runs in projects that have this config. |
| `routines` | Filled in by init in cloud mode; used by `status` and `doctor`. On Azure DevOps the routine ids are also needed by the service-hook script and the `FIXER_ROUTINE_ID` environment variable |
| `build.external` | Optional, **local mode only** (cloud routines ignore it); it takes effect only from the user-level file (below). An external builder for round-0 building; `/autodeliver:loop` "External builder" has the steps. `skill`: the skill that dispatches one build, reports its status, cancels it and returns the result (mechanics only; it never states caps or counts). `fits`: one line, or a pointer to the skill's section that lists what fits. `transport_push_ok` (default `false`): `true` is the owner's standing go for pushes to the builder's temporary repos, never to the project's own remote; pull requests and merges stay gated. `attempts` (default 2), `max_wait_min` (30), `max_job_min` (45), `poll_s` (60): attempts per task, the slot-wait cap, the run cap and the poll interval. `record`: the folder for the corrections record ("Corrections record" below); unset = no record. Unset block = today's behaviour exactly. Only building goes to the builder: design review, reviewing, fixing, simplify, checks, fact checks and security stay on the strong tier |
| `private` | Optional, project config only (default `false`). `true` marks a project whose code must not be recorded: its corrections record keeps four keys only, and its tasks go to the `build.external` builder only through the skill's private transport ("Corrections record" below) |

**User-level file.** `/autodeliver:loop` also reads `~/.autodeliver/config.json` (outside every repo, never committed; the owner writes it), for settings that must not enter a project's repo. Today it holds only `build.external`:

```json
{
  "build": { "external": {
    "skill": "<skill that dispatches one build, reports status, cancels and returns the result>",
    "fits": "<one line, or a pointer to the skill's section that lists what fits>",
    "transport_push_ok": false,
    "attempts": 2, "max_wait_min": 30, "max_job_min": 45, "poll_s": 60,
    "record": "<folder for the corrections record; unset = no record>" } }
}
```

Merge rule: `build.external` takes effect only when the user-level file has it, also for a project with no `.autodeliver/config.json` (the defaults path). A project's config may only narrow it: `attempts`, `max_wait_min`, `max_job_min` and `poll_s` take the smaller of the two values (a field the user-level file omits counts as its default; `poll_s` never below 10), and a project `fits` adds to the user-level one (a task must match both); or the project switches it off with `"build": {"external": null}`. `skill`, `transport_push_ok` and `record` in a project config are ignored (logged once). `private` lives only in the project config.

## Corrections record

When `build.external.record` is set, `/autodeliver:loop` writes one folder per external build attempt when the attempt ends ("External builder" step 9), so the builder's work and its QC can be measured later. The loop session is the one writer. `<record>` below is the configured folder; `<base>` is the task's check commit, the tip of its scratch branch.

- **Folder:** `<record>/<job-id>/`; an attempt with no job id (a dispatch error) uses `noid-<UTC yyyymmddThhmmssZ>`.
- **`meta.json`** (a project that is not private): `job_id` str, `attempt` int, `task` str, `repo` str (the folder name only), `base_commit` str, `check_cmd` str, `agent` str, `model` str, `duration_s` int or null (`job_id`, `agent`, `model` and `duration_s` are copied from the builder's result; `base_commit` is `<base>`, the check commit the job was dispatched from; `check_cmd` is the task's check command as this session's QC runs it in step 5.2 (written also when the attempt has no result to check; `check_passed` is then null); it and the brief's check command may differ by platform, for example the interpreter name, never by which tests they run), `check_passed` bool or null (this session's QC run), `verdict` str (the ledger verdict, "External builder" step 7), `qc_reasons` [str], `landed_commit` str or null, `landed_by` `"external"`, `"strong"` or null, `started` and `ended` ISO-8601, `files` {file name: author}, `redacted` [field names], `dropped` [file names], `private` false.
- **Authors** (per file, in `files`): `box` (the external builder's output), `claude` (anything a Claude session wrote, including briefs, QC reasons, the step-0 checks, and any file with content a Claude session changed), `human`, `tool` (command output), `unknown`.
- **Files:** `brief.md` (`claude`); `attempt.diff` (`git diff -U0 <base>...refs/external/<job-id>`, `box`; absent when the job produced no commit); `landed.diff` (`git diff -U0 <base> <landed commit>`: the implementation as landed, without the check; in the task's last attempt folder only, when the landed code differs from that attempt; `claude` if any of it came from a Claude session, else its source; written once, when the task lands: changes made later in fix rounds are not in the record, and can be rebuilt from git, from `landed_commit` and the later commits on the build branch); `check.txt` (this session's QC run: the command, its exit code and the last 200 lines; `tool`).
- **Private** (`"private": true` in the project config): `meta.json` with exactly `job_id`, `ended`, `verdict`, `private: true`; no other file.
- **Secrets:** before writing, each file except `meta.json` is checked against the pattern below, and a hit drops the file (listed in `dropped`). `meta.json` is checked per string field, and a hit replaces that field with `"[redacted]"` (listed in `redacted`). The pattern, case-insensitive:
  `(api[_-]?key|secret|token|passw(or)?d|bearer\s+\S{8,}|-----BEGIN [A-Z ]*PRIVATE KEY-----|ghp_[A-Za-z0-9]{20,}|gh[ousr]_[A-Za-z0-9]{20,}|sk-[A-Za-z0-9-]{20,}|xox[abp]-[A-Za-z0-9-]{10,})`
- **Accepted residuals** (by precondition): a project without `private: true`, including client or employer code, is recorded in full; any project built externally, private or not, is copied to the builder's disk for the job and may stay recoverable there after the builder deletes it.

## Template placeholders

`/autodeliver:init` fills every `{{…}}` in `templates/` from the config, or from the answers it collects. **No `{{` may remain** in the files it writes; `init` and `doctor` both check this.

| Placeholder | Filled from |
|---|---|
| `{{PROJECT}}` | `project` |
| `{{REPO}}` | `repo` (`owner/name`) |
| `{{MAIN}}` | `main_branch` |
| `{{BRANCH_PREFIX}}` | `branch_prefix` |
| `{{PFX}}` | `marker_prefix` |
| `{{LABEL}}` | `label` |
| `{{HANDOFF}}`, `{{DECISIONS}}`, `{{ROADMAP}}`, `{{LEDGERS}}`, `{{PLANS}}`, `{{EVIDENCE}}` | `paths.handoff`, `paths.decisions`, `paths.roadmap`, `paths.ledgers`, `paths.plans`, `paths.evidence` |
| `{{SYSTEM}}` | `paths.system` |
| `{{WORK_DIR}}` | `work_dir` |
| `{{HOST}}` | `host` |
| `{{HOST_DOC}}` | `paths.host_doc` |
| `{{ADO_ORG}}`, `{{ADO_PROJECT}}`, `{{ADO_REPO}}` | `ado.org`, `ado.project`, `ado.repo` (host `ado` only) |
| `{{GIT_NAME}}`, `{{GIT_EMAIL}}` | `ado.git_name`, `ado.git_email` |
| `{{REPORTS_BRANCH}}` | `ado.reports_branch` |
| `{{PROOF_FULL}}` | `proof_full`, joined with `; ` |
| `{{PROOF_TOUCHED}}` | `proof_touched`, joined with `; ` |
| `{{E2E}}` | `e2e`, or "none" |
| `{{REVIEW_CHECKLIST}}` | `review_checklist` plus each profile's built-in checklist, joined with `; ` |
| `{{LOCALES}}` | `locales`, joined with `, ` |
| `{{STAGING_CLIENT}}` | `staging.client`, or "(no staging)", in which case the prompt's staging steps are skipped |
| `{{GATES}}` | `gates`, joined with `; ` |
| `{{GATES_LIST}}` | `gates` as a numbered Markdown list |
| `{{HARD_LIMITS}}` | `hard_limits`, joined with `; ` |
| `{{HARD_LIMITS_LIST}}` | `hard_limits` as a numbered Markdown list |
| `{{FAIL_REVIEW_CAP}}` | `loop.fail_review_cap` |
| `{{MODEL_STRONG}}`, `{{MODEL_MID}}` | `models.strong`, `models.mid` |
| `{{DATE}}` | today's date (YYYY-MM-DD) |
| `{{GOAL}}` | asked at init, or drafted from the README and marked as a draft |
| `{{FIRST_PHASE_SCOPE}}`, `{{FIRST_PHASE_DONE_WHEN}}` | asked at init, or drafted |
| `{{FINAL_GATE}}` | the last entry of `gates` |
| `{{ENVIRONMENT_NOTES}}` | detected tooling, the test-DB setup and staging access, written by init |
| `{{PHASE}}`, `{{PLAN_PATH}}`, `{{BRANCH}}` | filled per phase, when a session creates a ledger from `LEDGER.md` |

