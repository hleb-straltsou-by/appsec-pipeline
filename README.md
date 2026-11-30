# appsec-pipeline

A security pipeline for a small service, built step by step on GitHub Actions. Every check runs in CI — no local
tooling required.

**Rolling it out to an organisation:** [docs/rollout-30-teams.md](docs/rollout-30-teams.md) — how to take this pipeline to
~30 teams so the checks are still switched on a month later (phases, gate policy, SLAs, exceptions, ownership, metrics).

> ⚠️ `app/` is **deliberately vulnerable** (marked `VULN-1…6`). Don't deploy it. The secret in it is fake.

## Architecture

```mermaid
flowchart LR
    PR["Pull request"] --> SEC
    PUSH["Push to main"] --> SEC
    CRON["Nightly 02:17 UTC"] --> NIGHT

    subgraph SEC["security.yml — 4 jobs in parallel"]
        direction TB
        S["SAST<br/>Semgrep: rule tests, curated pack + own rules"]
        G["Secrets<br/>gitleaks"]
        I["Image<br/>build, Syft SBOM, Trivy image + config"]
        D["DAST passive<br/>service in a container, ZAP crawler + OpenAPI"]
    end

    subgraph NIGHT["dast-nightly.yml"]
        A["DAST active<br/>ZAP attacks every endpoint from the spec"]
    end

    SEC -->|"SARIF"| CS["Security tab:<br/>code scanning"]
    SEC -->|"SBOM, ZAP reports"| ART["Run artifacts<br/>and job summary"]
    SEC -->|"4 required checks"| RS{"Ruleset on main:<br/>PR only, no bypass"}
    RS -->|"all green"| M["Merge"]
    A -->|"High findings"| ISS["One living issue<br/>owner + SLA"]
    A --> ART
```

### Stage map

| Job | Triggers | Looks at | On a PR it checks | Fails when | Output | Time |
|---|---|---|---|---|---|---|
| SAST (Semgrep) | PR, push, manual | Source code | Changed files only, new findings only (`--baseline-commit`) | Own-rule tests fail; a new finding (PR only) | SARIF `semgrep` | ~30 s |
| Secrets (gitleaks) | PR, push, manual | Git history | PR commits only (`base..head`) | A new secret (PR only) | SARIF `gitleaks` | ~15 s |
| Image (Trivy + Syft SBOM) | PR, push, manual | Built image, Dockerfile | Whole image (CVEs don't come from a diff) | Fixable CRITICAL | SARIF `trivy-image`, `trivy-config`; SBOM artifact; SBOM rescan in summary | ~50 s |
| DAST (ZAP baseline) | PR, push, manual | Running service, `api/openapi.yaml` | Every documented endpoint, passive only | A rule marked FAIL in `.zap/rules.tsv` | ZAP reports artifact; alert table in summary | ~1.5 min |
| DAST (ZAP active API scan) | Nightly, manual | Throwaway container, spec | — | Never (results go to a ticket) | Issue (comment per night), report artifact | ~1.5 min |

The four PR jobs run in parallel, so feedback on a PR arrives in about **1.5 minutes**.

### Control points

| Control | Where | What it enforces |
|---|---|---|
| Ruleset "main: security gate" | Repository settings | Changes to `main` only via PR; the 4 jobs above are **required**; no force push, no deletion; **no bypass, admins included** |
| Required = job result | Ruleset | The job's own exit code decides, not GitHub's code scanning check (it passed a leaked key rated warning) |
| Rule exclusions | `semgrep-rules/excluded-rules.txt` | Which registry rules are off, each with a reason |
| DAST rule actions | `.zap/rules.tsv` | FAIL / WARN / IGNORE per ZAP rule, each with a reason |
| Accepted exceptions | `# nosemgrep: <full rule id>` in code | Explicit, reviewed in the PR; dropped from SARIF so they don't return as alerts |

### Permissions

| Job | `GITHUB_TOKEN` | Why |
|---|---|---|
| Workflow default | `contents: read` | Nothing writes unless it has to |
| SAST, Secrets, Image | + `security-events: write` | Upload SARIF |
| DAST passive | `contents: read` only | Reports go to artifacts, not code scanning |
| DAST active | + `issues: write` | Open or update the tracking issue |

### Repository layout

```
app/                       demo service (deliberately vulnerable) + requirements
api/openapi.yaml           the attack surface for DAST
Dockerfile                 image scanned by Trivy, run for DAST
semgrep-rules/             own rules + their tests + excluded-rules.txt
.zap/rules.tsv             ZAP rule actions with reasons
.github/workflows/
  security.yml             PR / push pipeline (4 required jobs)
  dast-nightly.yml         nightly active DAST → issue
docs/rollout-30-teams.md   rollout playbook for an organisation
```

### Adding a stage — checklist

1. Pin the tool: actions by commit SHA, images by digest, binaries by version with a **14-day cooldown** and a checksum
   check.
2. Least privilege: start from `contents: read`, add only what the job needs.
3. **Report everything, gate narrowly:** all findings to SARIF or artifacts; fail only on what a PR can cause and fix.
4. On PRs judge only what the change adds (diff, baseline, PR commits); keep the job under ~2 minutes.
5. Write every exclusion or rule action down with a reason, in the repo.
6. Run in report-only mode first; make it a required check once the noise is understood.
7. Prove it can fail: a test PR that should go red (see the exercise below). A check that can't go red protects nothing.

## Stages built

| Stage | Tool | Status |
|---|---|---|
| SAST | Semgrep: `p/default` curated + own rules | ✅ |
| Secrets | gitleaks (full git history) | ✅ |
| Image + Dockerfile | Trivy (`image`, `config`) | ✅ |
| SBOM | Syft (CycloneDX) → artifact; Trivy rescans the SBOM | ✅ |
| DAST, passive (PR) | OWASP ZAP: crawler baseline + API scan in safe mode (`-S`) over `api/openapi.yaml` | ✅ |
| DAST, active (nightly) | OWASP ZAP API scan with attack payloads → tracking issue | ✅ |
| Custom rule | `query-without-tenant-filter` (cross-tenant BOLA), with its own tests | ✅ |
| Rule curation | Duplicates and context false positives excluded with reasons: 10 → 2 findings | ✅ |

Findings from every tool go to **Security → Code scanning** as SARIF.

## Policy: block only what's new

| Event | Scope | On findings |
|---|---|---|
| Pull request | Only what the PR adds (Semgrep `--baseline-commit`, gitleaks on the PR commits) | **Check fails** — blocks the merge |
| Push to `main` | Full code and full git history | Reported to the Security tab, **doesn't fail** |
| Image (any event) | Built image: OS + Python packages; Dockerfile | Everything reported; **fails only on fixable CRITICAL** |
| DAST passive (PR, push) | Service started in CI; ZAP observes responses, sends no attacks | Report + artifact; **fails only on rules marked FAIL** in `.zap/rules.tsv` |
| DAST active (nightly 02:17 UTC) | Same throwaway container; ZAP attacks every endpoint from the spec | Never fails the build; High findings → **one living issue** (comment per night). SLA for High: 7 days |

Why: existing findings are debt to triage, not a reason to block every PR. If every PR inherits 300 old findings, teams
switch the scanner off within a month. The gate is on *new* problems only.

## DAST notes
- **A crawler finds almost nothing on a JSON API** — there are no links to follow. The PR job runs both and shows the
  difference: the crawler alone reached 4 URLs, the OpenAPI spec gave ZAP 8. The spec is the attack surface.
- **Passive DAST does not find injection.** Only the active scan (nightly) sends payloads; it found the SQL injection
  (rule 40018) and the command injection (90020) that the passive run could not see.
- **Rule actions live in `.zap/rules.tsv`.** FAIL: problems the application itself owns (debug errors, PII, cookie
  flags). WARN: headers usually set at the ingress in production (CSP, HSTS, X-Content-Type-Options) — a CI container is
  not a production-parity stand, so they're verified there, not blocked here.
- **Active scans only against a throwaway target.** Payloads can corrupt data and lock accounts; never a shared
  environment, never production.
- **Pinned scanner gets old.** ZAP is pinned by digest (2.16.1), and ZAP itself warns "out of date" (10116): pinning
  trades freshness for reproducibility, so the pin needs a scheduled update (Renovate / Dependabot).

## Supply-chain hygiene in the workflow
- Third-party actions pinned by **commit SHA**, not by tag (tags can be moved).
- Tool versions pinned with a **cooldown** (newest release older than 14 days); every downloaded binary
  (gitleaks, Trivy, Syft) is verified against the release checksums before it runs; the ZAP image is pinned by digest.
- `GITHUB_TOKEN` has `contents: read` by default; only the jobs that upload SARIF get `security-events: write`.

## The demo service

`app/app.py` — a tiny notes API (Flask + SQLite) with planted bugs and their fixed counterparts:

| ID | Bug | Vulnerable endpoint | Fixed endpoint | Caught by |
|---|---|---|---|---|
| VULN-1 | SQL injection (cross-tenant read) | `/notes/search` | `/notes/search-safe` | Semgrep |
| VULN-2 | Command injection (`shell=True`) | `/diag/ping` | `/diag/ping-safe` | Semgrep |
| VULN-3 | Hardcoded secret | `PAYMENTS_API_KEY` | — (env / secret manager) | gitleaks |
| VULN-6 | Cross-tenant read by id (BOLA): parameterised, so no injection — but ignored the caller's tenant | `/notes/<id>` before PR #5 | `/notes/<id>` (fixed in place: `tenant = ? AND id = ?`) | **custom rule only** |

The fixed endpoints must **not** be reported — a quick check for false positives.

## Custom Semgrep rule

`semgrep-rules/query-without-tenant-filter.yaml` — a rule for *our* architecture, not a generic bug: in a pooled
multi-tenant service every query on a tenant-owned table must filter by the caller's tenant. `p/default` can't know
that: a parameterised `SELECT ... WHERE id = ?` is perfectly safe SQL and still lets one tenant read another's rows.

- **Tests ship with the rule:** `semgrep-rules/query-without-tenant-filter.py` (`# ruleid:` must match, `# ok:` must not),
  run in CI with `semgrep --test` before the scan. A test run that finds no tests also exits 0 — the step checks for
  "All tests passed" so an empty run fails.
- **Exceptions are explicit:** intentionally cross-tenant queries (seeding, admin jobs) carry
  `# nosemgrep: semgrep-rules.query-without-tenant-filter` with a reason. In a scan the rule id gets the folder prefix;
  a suppression with the short id silently doesn't apply.
- **Known limits (false negatives):** checks string literals only — a query built in a variable or f-string (VULN-1) is
  not inspected; it checks that *a* tenant filter exists, not that the tenant comes from the verified token; the list of
  tenant-owned tables is maintained by hand. Stronger enforcement sits below the code: RLS, scoped DB credentials.

## Rule curation: one finding per bug

`p/default` reported **10 findings for 2 bugs**: Django, SQLAlchemy and generic "audit" rules fired on the same lines as
the Flask taint rules, plus a false positive on `app.run(host="0.0.0.0")`. Rolled out to many teams, that reads as "the
scanner is dumb" and gets the check switched off.

- **Policy:** keep the base pack for coverage, remove duplicates per bug class — one rule, the highest-confidence one
  (taint-based beats pattern-only "audit" rules) — and remove false positives that are wrong *in our context*.
- **The list lives in the repo:** `semgrep-rules/excluded-rules.txt`, one rule per line **with a reason**, passed as
  `--exclude-rule`. Reviewable in a PR like any other code; revisit when the framework or the rule pack changes.
- **Result:** 10 → **2 findings** (SQL injection, command injection), the fixed endpoints still clean, the custom rule
  still active. A new SQL injection is still caught by the Flask taint rule.
- **Accepted exceptions stay accepted:** Semgrep keeps `nosemgrep` findings in SARIF with a `suppressions` field, and code
  scanning showed them as open alerts. The workflow drops suppressed results before upload (3 → 2 on this repo).
- **Trade-off:** every exclusion is a blind spot if the stack changes (e.g. someone adds SQLAlchemy). That's why each
  line names the reason — when the reason stops being true, the line goes.

## Exercise: does the gate work?

1. Create a branch and add a new vulnerable endpoint, for example:
   ```python
   @app.get("/notes/by-title")
   def by_title():
       title = request.args.get("title", "")
       with db() as conn:
           rows = conn.execute(f"SELECT id FROM notes WHERE title = '{title}'").fetchall()
       return jsonify([dict(r) for r in rows])
   ```
2. Open a pull request.
3. Expected: **Semgrep fails** and annotates the new line; the old VULN-1/2 are **not** reported on the PR (baseline);
   gitleaks passes (no new secret).
4. Then push a commit to the same branch with a fake token and watch gitleaks fail the PR.

Write down: run time, false positives, how findings look in the PR and in the Security tab.
