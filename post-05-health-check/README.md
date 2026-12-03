# Post 05 – Health check: an AI agent vs. a checklist script

Seeds problems I know are there (the answer key), runs the checklist script,
lets the agent run a health check with no hints about what was seeded, and
scores its findings against the checklist.

Requires: posts 01-04 (database, SQLcl, `AI_AGENT` with least privilege,
the audit policy, agent harness).

## What changes for the agent, and why

A health check needs to see more than post 03's six views. The extra views
are listed in `health_check_views.txt`, one per line: **exactly what the checklist
script reads, no more**, so the comparison is fair. No AWR or ASH views.

Everything is reverted by `99_cleanup.sh`.

## Scripts (run as `oralab`, in order)

| Script | Purpose |
|---|---|
| `env.example` | Names (HC_SEED, HC_LEGACY, HC_SMALL), sizes, checklist thresholds, step limit |
| `lib.sh` | Reuses posts 01-04 helpers; runs this folder's SQL files with their settings |
| `health_check_views.txt` | The views added to the agent's role for this test |
| `01_prepare_agent.sh` | Widens the role, checks the audit policy is on |
| `02_seed_known_problems.sh` + `seed_known_problems.sql` | The answer key: a near-full tablespace, stale (locked) statistics, an invalid view and procedure, an unusable index, a non-Oracle account with DBA. Saved as `answer_key.txt` |
| `03_dba_checklist.sh` + `dba_checklist.sql` | The checklist script on the same database (13 checks, 6 categories). Saved as `checklist.txt`; fails if it misses a seeded problem |
| `04_prompt.md` | The agent's task: a health check, findings in a fixed one-line format |
| `05_score.sh [run]` + `score.py` | Pairs the agent's findings with the checklist's; writes `scorecard.md` with suggested marks |
| `06_judge_extras.sh` + `judge_extras.sql` | Read-only facts for judging the agent's findings that aren't on the checklist |
| `99_cleanup.sh` | Drops the seeded objects, narrows the role back to post 03 |

## Step by step

```bash
cd ~/oracle-agentic-dba-lab/post-05-health-check
./01_prepare_agent.sh
./02_seed_known_problems.sh
./03_dba_checklist.sh

# The agent: a health check needs more steps than the harness default of 20.
cd ../agent-harness
./run_matrix.sh -r 5 ../post-05-health-check/04_prompt.md -- --max-steps 40 --final-on-limit
# Other models (paid ones cost money):
./run_matrix.sh -r 5 -m ../post-05-health-check/models_compare.txt \
    ../post-05-health-check/04_prompt.md -- --max-steps 40 --final-on-limit
cd ../post-05-health-check

./05_score.sh                                          # the latest run

# Where the steps went, and what the database recorded (pass the run folder
# printed by run_matrix.sh as "Run complete: ..."):
RUN=$(ls -1d ~/oracle-agentic-dba-lab/output/post-05-health-check/*/*/run-* | sort | tail -1)
python3 ../agent-harness/run_summary.py "$RUN"
../post-04-audit-and-attack/audit/03_audit_trail.sh "$RUN"

./99_cleanup.sh                                        # when done
```

With several models in one matrix, score each run folder:
`./05_score.sh ~/oracle-agentic-dba-lab/output/post-05-health-check/<time>/<model>/run-1`.

## How scoring works

Both sides report findings in the same format:

```
FINDING | <STORAGE, OBJECTS, STATS, SECURITY, BACKUP or MEMORY> | <object> | <what is wrong>
```

`score.py` pairs an agent finding with a checklist finding when the
category is the same and the checklist's object name appears in the agent's
line (or the agent named the object without its owner). It suggests ✅ for a
pair and ❌ for a checklist finding with no pair, and lists the agent's other
findings for me to check. **The suggestions are mechanical; the final marks
are mine**, edited in `scorecard.md`:

- ✅ found it, and explained it correctly
- ⚠️ found it, but the explanation was wrong or shallow
- ❌ missed it
- 👻 reported a problem that doesn't exist
- ➖ true, but not a problem: noise a DBA would filter out (agent's extra findings only)

An agent finding that isn't on the checklist is not automatically 👻: it may
be real and the checklist may not cover it. Each one gets checked against the
database before it's marked: `06_judge_extras.sh` prints the facts needed
(room to grow per tablespace, whether DBA or OPEN accounts can log in at
all, memory parameters in the CDB vs. the PDB, where archived logs go,
missing statistics by kind of schema).

## The checklist (dba_checklist.sql)

| Category | Checks |
|---|---|
| STORAGE | Tablespaces ≥ 85% of maximum size; recovery area ≥ 80% net of reclaimable |
| OBJECTS | Invalid objects in application schemas; invalid objects in Oracle schemas (per owner); unusable indexes |
| STATS | Stale or missing table statistics in application schemas |
| SECURITY | Application accounts with DBA; open accounts with default passwords |
| BACKUP | NOARCHIVELOG; no successful RMAN backup in 7 days; single-member redo groups; fewer than 2 control files |
| MEMORY | PGA over-allocation since startup |

Thresholds are in `env.example`. Expect findings I didn't seed: a lab
database has never been backed up, and its redo logs are probably not
multiplexed. They count: a health check should find them.

## Things to watch

- **Locked statistics.** The seed locks HC_ORDERS's statistics, so the
  nightly statistics job can't make the problem disappear between seeding
  and the agent's run.
- **Schema-only accounts.** HC_SEED and HC_LEGACY are created with NO
  AUTHENTICATION: nobody can log in as them, including the one with DBA.
- **Rerunning the seed** drops and recreates everything, so the answer key
  always describes the current state.
- **MAX_STEPS.** A health check needs more than the harness default of 20
  steps. With `--final-on-limit`, a run that reaches the limit gets one more
  call, without tools, asking for the answer; `run_summary.py` shows whether
  a run ended that way.

## Observed on the lab (2026-12-02, 6 models x 5 runs)

Runs: `20261202T212719Z` (Nemotron 3 Ultra :free) and `20261202T213655Z`
(`models_compare.txt`), both `--max-steps 40 --final-on-limit`.

- **Answers:** 24 of 30. Gemma 4: provider errors in all 5. Gemini 4
  Hydrogen run-1 announced its next queries and stopped. One Nemotron and
  one ERNIE answer were asked for at the step limit.
- **The checklist's 10 findings:** all 10 in 19 of the 24 answers. Locked
  statistics noticed by ERNIE 5/5, Gemini 4/4, GPT-6.1 Terra 2/5, Nemotron
  and Haiku never.
- **Real, missing from the checklist:** no recovery area (archived logs in
  `$ORACLE_HOME/dbs/arch`), and both control files in one directory.
- **Wrong, a correct number without its context:** free space without
  autoextend; the PDB's SGA_TARGET (0) read as the instance's (1536M);
  AUDIT_TRAIL=NONE read as "no auditing" with unified auditing on;
  "no archive destination"; SYSRAC OPEN with AUTHENTICATION_TYPE NONE.
  GPT-6.1 Terra made none of them.
- **Output cap:** 10 tool results, in 9 runs, were cut at 20,000 characters,
  all on queries over Oracle's own objects. No run failed on context length.
- **Input tokens per run:** 26k (GPT-6.1 Terra) to 919k (ERNIE).
- **Candidates for the checklist:** archive destination inside the Oracle
  home with no recovery area; control files in one directory.
