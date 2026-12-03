# CDAD Quickstart

Use this when you want the shortest path from a normal project to a verified agent-ready task packet.

## 1. Install

From this repository:

```bash
python3 -m pip install -e .
cdad --help
```

Or run directly during development:

```bash
PYTHONPATH=/path/to/cdad-tools/src python3 -m cdad_tools.cli --help
```

## 2. Initialize

Run the remaining commands from the root of the project that will use CDAD.
`cdad init` creates the CDAD layout. The source files and tests come from
your project.

The commands below use a Python project with `src/auth/magic_link.py` and
`tests/test_magic_link.py`. Before starting, check that your context file
exists and that your verification command discovers at least one test. For
a different project, adapt the goal and packet to your task, use an existing
path for `--context`, and replace the example verification command and
progress file paths with your own.

Initialize the layout:

```bash
cdad init
cdad doctor
```

Expected result:

```text
created docs/architecture
created docs/decisions
created docs/specs
created agent/memory
created agent/packets
created agent/progress
created agent/verification
created agent/reports
created agent/integrations
created agent/benchmarks
created cdad.config.json
cdad layout: ok
```

## 3. Create A Goal

```bash
cdad goal new AUTH-MAGIC-LINK \
  --objective "Add passwordless magic-link login request handling." \
  --scope-in "backend service for requesting and verifying a magic link request" \
  --scope-out "frontend login screen" \
  --scope-out "social login" \
  --constraint "reuse existing email sender abstraction" \
  --constraint "token expiry must remain 15 minutes" \
  --risk "token leakage or replay" \
  --quality-bar "A valid email request queues exactly one login email, rejects invalid email input, and never returns a token to the caller." \
  --verify "PYTHONPATH=. python3 -m unittest discover -s tests -v"
```

Then:

```bash
cdad goal validate --report
```

## 4. Write And Validate Design

Create `docs/specs/magic-link-design.md` with sections for objective, scope in, scope out, constraints, risks, verification, and approval boundaries. The [example design](start-now-guide.md#step-3-write-a-design) provides a starting point.

Then:

```bash
cdad design validate docs/specs/magic-link-design.md --report
```

## 5. Create A Packet

```bash
cdad packet new AUTH-ML-01 \
  --goal-id AUTH-MAGIC-LINK \
  --objective "Implement and verify magic-link request behavior in the auth service." \
  --why-now "This is the backend increment needed before endpoint and UI packets." \
  --context src/auth/magic_link.py \
  --interface "auth magic-link request service" \
  --constraint "Do not change frontend behavior." \
  --constraint "Do not introduce a new dependency." \
  --verify "PYTHONPATH=. python3 -m unittest discover -s tests -v" \
  --scenario "valid email request returns queued status" \
  --scenario "invalid email request returns rejected status" \
  --scenario "auth token is not returned in the request response" \
  --escalate "Escalate dependency, schema, contract, security boundary, destructive, or scope-widening changes." \
  --reference docs/specs/AUTH-MAGIC-LINK.goal.json \
  --reference docs/specs/magic-link-design.md \
  --priority 1 \
  --risk 4 \
  --value 5
```

Then:

```bash
cdad validate --strict-paths --report
```

## 6. Run The CDAD Loop

```bash
cdad next --heuristic dependency-first
cdad context AUTH-ML-01 --budget 12000
cdad verify AUTH-ML-01
```

Use `cdad verification` to inspect commands CDAD can detect from project
configuration. The packet verification above runs the command supplied with
`--verify`.

Check `agent/verification/AUTH-ML-01-verification.md` for the test result
and the number of tests run. Record passed progress after the tests run
and pass:

```bash
cdad progress add AUTH-ML-01 \
  --goal "Magic link request handling" \
  --file src/auth/magic_link.py \
  --file tests/test_magic_link.py \
  --verification "PYTHONPATH=. python3 -m unittest discover -s tests -v passed" \
  --result Passed \
  --next "Create AUTH-ML-02 for HTTP endpoint routing."
```

## 7. Check Results

```bash
cdad trace
cdad trace --json --output agent/reports/trace.json
cdad coverage --report
cdad benchmark --output agent/benchmarks/metrics.json
cdad toon agent/packets/AUTH-ML-01.json --output agent/packets/AUTH-ML-01.toon --stats
cdad ci
```

Success looks like:

```text
goal coverage: ok
cdad ci: ok
```
