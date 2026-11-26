# pi-crucible: spec → implement → review → revise → integrate → PR

Formerly **pi-factory** (renamed in #23). `/factory`, the `pi-factory` resource name and
`.pi/factory.json` still work and warn; rename the config file when convenient.

An experiment in running issues through a fixed loop of
[pi-subagents](https://github.com/nicobailon/pi-subagents), with the strong model where judgment
matters and the fast model where volume does. The script is
[`workflows/crucible.js`](../workflows/crucible.js).

![The pi-crucible workflow](figures/crucible-flow-light.svg)

**Figure 1.** One run; see the [README](../README.md) for the legend.

| Stage | Model | Agent | Writes | Output |
|---|---|---|---|---|
| Spec | Opus | `worker` | `<specDir>/<issue>-<slug>.md` (default `docs/specs`), one commit | `{status, spec_path, blocking_questions}` |
| Implement | Sonnet | `worker` | code + tests, small commits | `{status, summary, changed_files, checks}`: one result per configured check |
| Diff | none | a host command, before each review round | `.pi/crucible-review/r<round>.diff` in the worktree, ignored by git | git's per-file counts, summary line and patch |
| Review | Opus | `reviewer` (read-only), one per lens, in parallel | nothing | `{verdict, findings[]}` |
| Revise | Sonnet | `worker` | fixes for blocker/major findings, spec updates | `{status, summary, responses[], changed_files, checks}` |
| Integrate | Haiku merges; host commands fetch and check; Sonnet for the fix | `worker`, once after review | a merge of `origin/<base>` into the branch; on a conflict or failing check, one fix round and a re-check | merge: `{status, summary, merge, conflicts}`; fix: `{status, summary, changed_files, non_test_files, checks}` |
| PR | Sonnet | `worker` | push, follow-up issue, `gh pr create` (or edit) | `{pr_url, draft, followup_issue}` |
| Flag | Haiku | `worker` | `needs:human` label + comment on the issue | — |

**Stage reports** are closed: every output schema sets `additionalProperties: false`, and each
stage calls `structured_output` once, at the end, and again only after a rejected call.
pi-subagents keeps the last valid call, so this stops a stray second report (in factory-control
#140, `{status: "done", pr_url: ""}` from the integrate stage) from replacing the real one. A stage
with a done/blocked status requires only `status` and `summary`; the script checks the fields a
`done` report must carry (a stage's changed files, every configured check, the merge's result and
its conflicts) and treats a `done` without them as the stage failing, with a message such as
`implement reported "done" without: checks.test`. A missing check is never read as a failing one.
The schemas use no `if`/`then`: not every model provider a config can name enforces conditional
keywords (#56).

**Review lenses** are defined per repository in `.pi/crucible.json`: a name and the text the
reviewer is told to check. `code` is required and runs on every issue, however the run is launched (the script adds it to any
`lenses` it is given; `defaultLenses` may add more, but must include it); a label `review:<name>` adds that lens to the issue's run. bioc-mcp, for
example, defines `code`, `ux` (agent and developer experience of its MCP tools) and `security`;
bioc-support-archive defines `code`, `ux` (a reader on an old link) and `privacy`. See
[`examples/`](../examples).

**Skills:** the built-in `worker` and `reviewer` agents do not inherit skills, so the config names
them per stage (`skills.build` for implement and revise, `skills.lenses.<lens>` per reviewer). A
missing skill is a warning, not a failure.

**Seams** (label `seam`, arg `seam: true`): for shared foundations that later issues build on, the
reviewers are told to rate inherited defects by blast radius, so a bypassable guard is `major`
even when nothing calls it yet. Added after #2, where four such findings came back as `minor`.

**Finding ids** are `<lens>-r<round>-<n>`, unique across rounds.

**The diff:** reviewers have no shell, so before each review round (round 0 and every
re-review) a host command runs
`git -c core.hooksPath=/dev/null diff --no-color --no-ext-diff --no-textconv --numstat --shortstat -p origin/<base>...HEAD`.
pi-subagents saves its stdout and stderr (the first 1 MiB) to `.pi/crucible-review/r<round>.diff`
in the worktree. Before the first diff another host step writes `.pi/crucible-review/.gitignore`
(`*`), so no stage commits the directory. The path is the same in every run, so after an
auto-resume the reviewers' tasks are unchanged and their finished reviews are reused. Every reviewer
gets that file's path, git's list of changed files (each in inline code) and the changed-line
counts, reads the whole diff with its read tool, and gives finding locations as `path:line` from
the diff's hunks. The list and counts come from the first 4 KiB of the command's stdout, which is
all a workflow script sees; only the lines before git's summary line are read as files. When a
diff has so many files that the summary line falls outside those 4 KiB, the list is marked partial
and the counts are unknown. The record names the file and git's insertions and deletions, e.g.
`r0.diff (+346 -125 lines, 10 files)`. These count changed lines, not lines in the file. If the
diff step fails (a git error, a workflow outside the worktree, a launch by path), the round is
reviewed from the changed-file list instead, and the crucible record says `unavailable: <why>`; the
run does not stop. Added after bioc-mcp, where reviewers without git reviewed from the file list
alone (#4). It was a Haiku stage until #57.

**Revise rounds:** at most two. Only `blocker` and `major` findings trigger a round, and only the
lenses that asked for changes review again. Revise fixes root causes and updates the spec when a
fix changes an interface, rule or example. Re-reviewers see the earlier findings and the responses
and judge the fix itself: a symptom patch that leaves the root cause is a new `major`. Added after
#2, where a post-hoc redirect check was accepted in round 1 and later replaced by hand. If
findings remain after round two, the PR opens as a **draft** listing them.

**Follow-ups:** `minor` and `nit` findings are filed as one issue, "Follow-ups from the #n review"
(a sub-issue of `parent` when given), and the PR links it.

**Integration:** each run's checks pass against the [base branch](#base-branch) it started from
(`main`, or e.g. `devel`), and parallel runs can
still break each other once merged (in bioc-mcp: a changed function signature, twice, and a test
fixture's record ids). So after review the host fetches `origin` and prints `origin/<base>`'s
commit. A Haiku worker merges `origin/<base>` into the branch (a merge commit, never a rebase) and
only that: it fetches nothing and runs no check. Its task names that commit, so when the base has
moved between a run and its auto-resume the merge runs again instead of being reused. The host then records the base commit (the record's `main` field, whatever the base is called) and the branch `head` (`git rev-parse --short
origin/<base> HEAD`) and, unless the merge conflicted, runs every configured check to the end, one
after another. A check passes when it exits 0. It fails when it exits nonzero, is killed or runs
past its 20-minute limit. A check that cannot run at all (a refused grant) is an integration error. On a
conflict or a failing check, one Sonnet fix round gets the conflicting paths, or each failing
check's exit code (`"timeout"`) and the first 200 characters of its output. pi-subagents gives the
script no more than that, so the fix round is told to run the failing checks itself. It fixes the
branch without reverting the base's changes. A re-check then fetches, merges and runs the checks again
the same way. If the fix touched files other than tests, fixtures and test data, the `code`
lens re-reviews in one more round, with its own diff; its blocker/major findings are added to the
still-open ones (it judges the fix, so it never clears an earlier finding) rather than starting
another revise round. The checks the PR reports are the post-merge ones, and
its crucible record gets an Integration line describing the final state: after a fix round, the
re-check's `main`, `head`, merge and checks, plus `firstAttempt` (what the first merge hit) when that
differs. If the re-check fails, `main`, `head` and `merge` are null, `checks` and `failing` are the
fix's, and `firstAttempt` holds the first view. A merge report that says `done` without its result
(or, on a conflict, the conflicting paths) is an integration error, not a failing check, and gets
no fix round, and no check runs. So is a fetch or rev-parse that fails. A branch that still conflicts or fails, or whose
integration could not run, opens as a draft PR saying why; the run does not stop (#5).

**Stops:** a spec with blocking questions stops the run before any code is written; an
implementation reporting `blocked` stops before review; a PR stage that fails or opens no PR stops
the run at the end. Integration never stops the run; see above. All three label the issue `needs:human` (creating the label first if the repository lacks it) and
comment why (posted verbatim from a quoted heredoc, with the integration note in inline code); the run's result says whether the flag succeeded (`flagged`). Every PR pi-crucible opens is labelled `needs:human` too; remove the label when you
have acted. Your queue is `gh issue list -l needs:human` plus `gh pr list -l needs:human`.

**Resuming:** `--start-at implement` skips the spec stage (the spec must already be on the branch);
`--start-at review` re-reviews an existing branch and integrates it again, e.g. after hand edits
or when the base has moved, and replaces the body (and base) of its PR if one exists. Use it instead of fixing review findings by hand outside pi-crucible, so the
record stays in the PR.

**Provenance:** `/crucible` passes the engine's commit (and whether its checkout had local changes),
and the PR's crucible record ends with `Engine: seandavi/pi-crucible@<sha>`. The config is read from
`origin/<base>`, so the run's config is the one at that commit (`--dry-run` shows it), unless
`/crucible` warned that it fell back to the working tree; then its checks are not granted (see
[Host commands](#host-commands)).

**Never automated:** merging the PR. A human merges, from the main session. (The integration stage merges the base into the branch, never the branch into the base.)

## Host commands

The diff, fetch, rev-parse and checks steps are host commands (pi-subagents `runs.host`, #57). Until
then they were prose instructions to Haiku, which broke the required order four times in one day of
factory-control runs (docs/research/workflow-usage-review.md). The merge and conflict resolution
stay with an agent. What the grant is and why it is safe:

- **A fixed table.** `resolve` in [`src/resource.ts`](../src/resource.ts) (`hostTable`) grants
  exactly these key → command pairs and prepends the same table to the script as
  `CRUCIBLE_HOST`. pi-subagents admits a `runs.host` call only on an exact match of key and
  command. `git` below is `git -c core.hooksPath=/dev/null`, so no repository hook runs. The keys
  are:
  - `host-worktree`: `git rev-parse --show-toplevel --abbrev-ref HEAD`
  - `host-review-ignore`: `echo '*'`, saved as `.pi/crucible-review/.gitignore`
  - `host-fetch` and `host-recheck-fetch`: `git fetch origin && git rev-parse --short origin/<base>`
  - `host-heads` and `host-recheck-heads`: `git rev-parse --short origin/<base> HEAD`
  - `host-diff-r0` to `host-diff-r6`:
    `git diff --no-color --no-ext-diff --no-textconv --numstat --shortstat -p origin/<base>...HEAD`,
    saved as `.pi/crucible-review/r<round>.diff`
  - `check-<name>` and `recheck-<name>`: each configured check's `command`, when granted (below)

  The git commands are constants. Nothing from the issue, the PR, a model's report or the args
  (the worktree path included) is put into any command. pi-subagents writes a step's saved output
  only inside the workflow cwd and never through a link; the other steps' output goes to the run's
  artifacts.
- **The base branch is the one non-constant.** `<base>` above is the run's base branch (see
  [Base branch](#base-branch)); `main` when the args name none, which gives exactly the commands
  of engines before base existed. It is not quoted: the resource refuses (and `hostTable` throws
  on) any base outside slash-separated components of `[A-Za-z0-9._-]`, none starting with `.` or
  `-` or ending in `.` or `.lock`, and no `..`, so it holds no shell metacharacter. The workflow
  script checks the same character set itself before using it, since a launch by path skips the resource.
- **Checks are granted only from origin/&lt;base&gt;.** The args are whoever calls the resource, so they
  cannot be what authorises a command. When `/crucible` (or `crucible_launch`) launches from a
  config it read from `origin/<base>`, the extension records that config's checks and that base
  for the worktree, in memory and as a `pi-crucible-check-grant` entry in the pi session. `resolve`
  grants `check-*` and `recheck-*` only when `args.config.checks` is one of the lists recorded for
  `args.worktree` with `args.base` (an entry with no base, from before base existed, means
  `main`). Otherwise (a hand launch through `subagent`, args with a changed or extra check or
  another base, a config `/crucible` read from the main checkout's working tree because
  `origin/<base>` has none yet) it grants the git commands alone. The checks then cannot run, so
  integration is an error that says so, and the PR opens as a draft. Merge the config to the base
  branch and relaunch with `/crucible`.
- **Checks are the config's strings as written.** pi-subagents has no argv mode: it runs every
  host command with `sh -c` (`shell: true`). So a check may use `&&`, pipes and `cd`, as before.
  That is safe because of where the granted strings come from: the repo's owner wrote them on
  `origin/<base>`, never in the issue's worktree, where the branch could edit them, and the implement
  and revise stages already ran them in their shell. A shell metacharacter in a string the owner
  wrote grants nothing the owner did not have. (A stricter rule, plain words only with no shell
  syntax, would have broken 7 of the 13 configs in use in 2026-10.)
- **The worktree guard is step one.** pi-subagents has no per-step cwd: host commands run in the
  workflow's cwd, so `/crucible` launches the workflow from the worktree, using the path git
  prints for it (`git rev-parse --show-toplevel`, so a symlinked `worktreeRoot` works). The
  script's first host step must print exactly `<worktree>` and `<branch>`. Otherwise no other host
  command runs, the diffs are `unavailable` and integration is an error naming the mismatch.
- **Safe to repeat.** On an auto-resume pi-subagents reuses each finished agent stage whose task
  is unchanged, and runs every `runs.host` call again. Each key runs at most once per run, and
  every step can be repeated: the guard, rev-parse and diff only read (the diff and `.gitignore`
  files are rewritten in place), fetch updates `origin`'s refs in the repository's shared `.git`
  (as `/crucible` itself does), and the checks run again against the same tree. The resumed run
  resolves the resource again; the check grants are rebuilt from the session's entries on
  `session_start`, so after a `/reload` it resolves to the same script. A resume from a session
  without the entry (or one never saved: pi writes a session file only once it has a conversation)
  resolves without the checks, so pi-subagents refuses it as changed; relaunch with
  `/crucible <n> --start-at implement` or `--start-at review`. A relaunch by hand with
  `options.reuseFrom` must use the worktree as its `cwd`.
- **What it does not do.** The checks are not tamper-proof: `just test` or `npm test` runs the
  worktree's justfile or `package.json` scripts, which the implementing agent can edit. Nor are
  the git commands: hooks are off, and `--no-ext-diff` and `--no-textconv` keep diff drivers out,
  but the rest of the repository's config still applies, e.g. `remote.origin.url` and
  `core.sshCommand` for the fetch, and any stage with a shell can edit `.git/config`. That was just
  as true when an agent ran them (same user, no sandbox), so it is no regression. Sandboxing is
  factory-control #35/#122's job. Likewise a process running as the user can write the session
  file the check grants are rebuilt from.
- **Limits.** pi-subagents allows 32 grants per resource and 32 `runs.host` calls per run. At the
  most a run can ask for (`maxRounds` 5, 8 checks, a fix round and its re-review) the table has 29
  entries and the run makes 29 calls, and the tests keep both at 32 or fewer. Each step's stdout
  reaches the script as its first 4 KiB, and a failure as at most 200 characters of message.
- **Launched by path** (not as the `pi-crucible` resource), a script has no host authority. The
  diffs are `unavailable` and integration is an error, both saying "launched without the
  pi-crucible resource; host steps unavailable". That note is also in the comment when the PR
  stage stops.

## Configuring a repository

Each repository that uses the engine keeps two things: `AGENTS.md`, which every stage reads first,
and `.pi/crucible.json`. Merge the config to the base branch: `/crucible` reads it from `origin/<base>` (see
[Running it](#running-it)). The engine holds no project text; everything below reaches the workflow as
`args.config`. The schema is [`schema/crucible.schema.json`](../schema/crucible.schema.json)
(generated from [`src/config.ts`](../src/config.ts)); point `$schema` at it for editor help.

| Field | Used by | Meaning |
|---|---|---|
| `design` | every stage | Where the design lives and how to treat it. |
| `spec.design` | spec | What the spec's Design section must pin down for this project. |
| `implement` | implement, integration fix | Project rules: fixtures, data tests must never read, setup steps. |
| `checks` | implement, revise, integration, PR | `[{name, command}]`, run with `sh` from the worktree root and reported by name. A `fail` makes the PR a draft. After merging the base branch, integration runs all of them as host commands, exactly as written and with a 20-minute limit each (see [Host commands](#host-commands)). |
| `lenses` | review | `{name: text}`; `code` is required. |
| `defaultLenses` | `/crucible` | Lenses every run gets; must include `code` (default `["code"]`). |
| `seamNote` | review | What later issues build on, for the `seam` reviewer note. |
| `skills` | implement, revise, integration fix, review | `{build, lenses: {name: skill}}`; `build` goes to implement, revise and the integration fix. |
| `specDir` | spec | Default `docs/specs`. |
| `worktreeRoot` | `/crucible` | Default `../<repo>-worktrees`, relative to the main checkout. |
| `base` | `/crucible`, integration, PR | The branch runs start from, merge and open PRs against. Default: the repository's default branch (GitHub's, else `origin/HEAD`, else `main`). See [Base branch](#base-branch). |
| `parent` | PR | Tracking issue; the follow-up issue becomes its sub-issue. |
| `repo` | `/crucible` | `owner/name`, when the `origin` remote does not say. |
| `commitAuthor` | every writing stage | `{name, email}`; default is the worktree's git config. The name may not contain control characters, backticks, `$` or `\`; the email is `local@domain` in plain characters. Both are single-quoted in the commit command. |
| `models` | every stage | `{strong, fast, small}` model ids; defaults are the claude-bridge Opus, Sonnet and Haiku 5.5. |

**Table 2.** `.pi/crucible.json` fields. Everything except `defaultLenses`, `worktreeRoot`, `parent`,
`repo` and `$schema` is sent to the workflow, and pi-subagents caps workflow args at 16 KiB, so
`/crucible` refuses a config whose lens texts push the args past that.

## Installing

The engine is a pi package. Install it on each machine from git main (no tags; `pi update --extensions`
pulls the latest main):

```sh
pi install git:github.com/seandavi/pi-crucible
```

The package's extension (`extensions/crucible.ts`) registers the workflow as the named
pi-subagents resource **`pi-crucible`** in every session. To work on the engine itself, load the
checkout instead: `pi -e ~/Documents/git/pi-crucible/extensions/crucible.ts` (after `npm install`
there); the script is re-read on each session start, so `/reload` picks up edits. Not while a run
is active: the run auto-resumes after `/reload` only if the resource still resolves to the same script.

**Named resource, not a path** (verified 2026-10-23 against pi-subagents 0.80.0). pi-subagents
exports `registerWorkflowResource` from `pi-subagents/workflow-resources` for trusted extensions.
Its registry lives on `globalThis` under `Symbol.for("pi-subagents.workflow-resources.v1")`, so the
copy this package depends on registers into the registry of the copy pi loaded, even though pi
gives each package its own module root. What that means in practice:

- Registration is per session: `session_start` registers, `session_shutdown` disposes.
- `resolve` must be synchronous with no I/O. The extension reads `workflows/crucible.js` on
  `session_start`, and rebuilds the check grants from the session's entries there; `resolve`
  validates the args (`src/resource.ts`) and returns that text.
  Bad args fail before any child starts, with every problem listed.
- pi-subagents hands a named resource's `args` only to `resolve`; the sandbox starts with empty
  `args` (`subagent-executor.js`: `const { workflow, args, ...rest } = publicParams`). So `resolve`
  prepends the validated args to the script as `const CRUCIBLE_ARGS = {...};`, and the script uses
  them, falling back to `args` when launched by path. (Corrected 2026-10-24: the first note here
  said the script sees `args`; the first real `/crucible` run failed on exactly that.) Receipts record
  the resource name and version as provenance.
- If a future pi-subagents changes the registry version, launches fail with "Unknown workflow
  resource 'pi-crucible'". Fallback: pass the installed script's path as `workflow` (raw-script
  provenance, otherwise identical), then bump the `pi-subagents` dependency here.

Checks: `npm test` (args validation and a registration round trip through pi-subagents' resolver),
`npm run check` (the script parses as a sandbox body), and
`subagent({ action: "validate", workflow: "<path to workflows/crucible.js>" })`.

## First run in a new repository

```text
/crucible init               # labels, AGENTS.md check, detected checks, starter config (printed)
/crucible init --write       # also write .pi/crucible.json (never overwrites an existing one)
/crucible init --dry-run     # report only: create nothing
```

`init` creates the labels a run uses that the repository lacks: `needs:human` (every stop and every
PR carries it; `/crucible` refuses to start without it), `seam`, and `review:<lens>` for each lens but
`code`. It warns when there is no `AGENTS.md`. When no config exists, it detects checks from
`package.json` scripts (`typecheck`, `lint`, `test`), `justfile` or `Makefile` recipes (`check`,
`lint`, `test`) and `pyproject.toml` (pytest, ruff), and offers a starter `.pi/crucible.json` with
generic texts for `design`, `spec.design`, `implement` and the `code`, `security` and `ux` lenses.
Edit those texts for the project (they make better runs) and merge the file to the base branch (the default branch, or `base`). With no
checks detected the config has none, and runs report "no checks configured".

## Before a run: triage

An issue is a claim from whoever filed it. The package ships an `issue-triage` skill
([`skills/issue-triage/SKILL.md`](../skills/issue-triage/SKILL.md)), invoked by name
(`/skill:issue-triage` in pi). It checks the issue's claims against real data, logs and code and
drafts a record for Sean to approve before it posts. The record says whether the issue is real,
what the evidence is, and what is missing; it does not design the fix, which stays with the spec
stage. Outcomes are `triage:ready` (applied by Sean only), `triage:needs-info`,
`triage:unconfirmed`, not-a-bug and duplicate. The record is a comment marked
`<!-- issue-triage -->`. The spec stage does not yet treat it differently from any other comment;
that is a follow-up. Added after omicidx#237 (#51).

## Running it

From pi, anywhere inside the repository (its main checkout or any worktree):

```text
/crucible 12                       # spec → implement → review → revise → integrate → PR
/crucible 12 --dry-run             # show the worktree, branch and args; change nothing
/crucible 12 --start-at review     # re-review and re-integrate the existing branch, update its PR
/crucible 12 --lens security       # add a lens the issue's labels do not ask for
```

`/crucible` fetches `origin`, resolves the [base branch](#base-branch), and reads
`.pi/crucible.json` as `origin/<base>` has it, so the config that drives a run is the one reviewed
on the base branch, whatever branch the main checkout is on or has uncommitted. Only when
`origin/<base>` has no config yet (while a repository's first config PR is open) does it read the
main checkout's working tree instead, with a warning. It also warns when the working tree's copy
differs from the base's, and `--dry-run` says which copy and which base it used. It
validates the config; reads the issue (it
must be open) for its title and labels; picks lenses from `defaultLenses`, `review:<lens>` labels
and `--lens`, and `seam` from the label. It then creates the worktree
`<worktreeRoot>/issue-<n>` on branch `issue-<n>-<slug>` from `origin/<base>` (or reuses it, or checks
out an existing branch, which `--start-at` requires) and launches the `pi-crucible` workflow
asynchronously through pi-subagents. Follow the run with `/subagents-fleet`.

### Base branch

A run starts from, merges and opens its PR against one branch, its base. `/crucible` resolves it
once, in `prepare`, and passes it to the workflow as `args.base`:

1. the repository's default branch: GitHub's (`gh repo view --json defaultBranchRef`), else
   `origin/HEAD` as the clone recorded it (offline), else `main`. GitHub comes first because
   `origin/HEAD` is a local ref that `git fetch` never corrects, and the base decides which config
   may grant host commands. Bioconductor packages default to `devel`, so they need no config for
   this; `--dry-run` shows the base.
2. `base` in `.pi/crucible.json`, read from the default branch, overrides it, for repositories whose
   PRs should not target the default branch. The config is then read again from `origin/<base>`,
   which must set the same `base`, so the config that drives the run (and grants its checks) is
   the base branch's.

A name outside the safe pattern in [Host commands](#host-commands), `HEAD`, or an issue branch
(`issue-<n>-...`) is skipped at step 1 and is a config error at step 2. If there is no
`origin/<base>`, `/crucible` stops before creating anything and says how to fix it (log in to gh,
`git remote set-head origin --auto`, or set `base`). When `origin` is a fork and `repo` names the
upstream, the base comes from the fork; set `base` if the two differ.

The slug comes from the issue's title only for a new branch. If the issue already has a branch
(the worktree's current one, else the one `issue-<n>-*` branch locally or on origin), that branch and its
slug are used, so retitling an issue or making the branch by hand does not break `--start-at`; several
such branches are an error that lists them. The repository should have the `needs:human` label (`/crucible` stops early with the `gh label create`
command if it is missing; the stages also create it when they flag a stop, so hand launches are covered) and should have `seam` and
`review:<lens>` for the lenses it defines (a warning if not).

**From an agent:** the extension also registers two tools on the same code path, so the agent in a
pi session can start runs without rebuilding args (#53). `crucible_plan({issue, startAt?, lenses?})`
returns what `--dry-run` shows (worktree, branch, lenses, config source, warnings, args) and changes
nothing but the fetch. `crucible_launch` with the same parameters prepares the worktree, launches and
returns the run id; it refuses with the same messages as `/crucible`. Both the launch result and the
message `/crucible` sends the agent say that a person merges the PR: the agent must not merge,
approve, push to the branch, or comment on or close the issue or PR (#35). Which issues to launch is
the caller's decision; the tools don't check triage state.

Launching by hand still works, for scripts and agents outside pi: pass the same args `/crucible --dry-run`
prints. A hand launch gets no check grants (see [Host commands](#host-commands)), so its
integration is an error and its PR a draft. The validator holds hand launches to the names `/crucible` derives: `branch` must be
`issue-<issue>-<slug>`, and `worktree` a normalized absolute path ending in `/issue-<issue>` with no control characters or shell
metacharacters. The validator cannot read the disk, so every stage that writes (spec, implement,
revise, integrate, PR) first runs `git -C '<worktree>' rev-parse --abbrev-ref HEAD`; unless it prints the issue
branch, the stage changes nothing and reports blocked (the PR stage, an empty `pr_url`). Reviewers are
read-only and have no shell, so they skip the check and read the diff the host wrote. Launch with
the worktree as `cwd`: the host commands run there, and the workflow's first host step checks it.
Use the real path (what `git -C <worktree> rev-parse --show-toplevel` prints) for both `worktree` and
`cwd`, or the check fails when any part of the path is a symlink.

```js
subagent({ workflow: "pi-crucible", async: true, cwd: "<worktree>", args: { repo, issue, slug, worktree, branch, config, lenses, seam } })
```

## What to watch while it is an experiment

- Do the reviews find real problems, or restate the spec? (Count findings that led to a change.)
- Does round two ever happen, and does it converge?
- Do findings cite the diff (`path:line` locations in changed hunks)? How often is a round's
  diff unavailable?
- Integration: how often the base had moved, how often the merge conflicted or a check failed after
  it, whether the fix round converged, and whether the code re-review found anything. Did a merge
  break still reach a human?
- Time and tokens per stage, from the run receipts.
- Severity calibration: how many `minor` findings had to be fixed before merge anyway? (#2: five,
  all in the upstream seam; the `seam` note and v2's fix-judging are the response.)
- Work done outside pi-crucible after a run. Each instance is a gap in the loop; prefer
  `startAt: "review"`.
- Skills: do findings or fixes cite `workers-best-practices`? If not after #7 and #11, drop it.
