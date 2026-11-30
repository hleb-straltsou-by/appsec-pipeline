# Rolling the pipeline out to 30 teams — without a revolt

This repository proves the pipeline works on one service. This document is the plan for taking it to an engineering
organisation of ~30 teams so that, a month later, the checks are **still switched on** and trusted.

**The core idea:** adoption is a product problem. Developers are the customers; the product is a check that is fast, fair
and right often enough to be worth listening to. Every rule below protects one of those three properties.

---

## 1. Why rollouts fail (and what this plan does instead)

| Failure | What happens | Instead |
|---|---|---|
| Blocking on day one with the full backlog | Every PR inherits hundreds of old findings → bypassed or disabled within weeks | **Baseline**: old findings go to a backlog; gates judge only what a change adds |
| Noisy rules | 6 findings for 1 bug, false positives → "the scanner is dumb" | **Curated rule set** per stack; one rule per bug class; gate only on high-confidence rules |
| Slow checks | 20-minute PR checks → people batch changes or look for a way around | **Performance budget**: all PR checks < 5 minutes (this repo: ~1.5) |
| Findings in a dashboard nobody opens | Security tab fills up, nothing gets fixed | **Routing**: findings land in the owning team's tracker with an SLA |
| Exceptions without expiry | "Temporary" suppressions become permanent blind spots | **Exceptions with a reason, an approver and an expiry date** |
| Copy-pasted YAML per team | 30 diverging pipelines; a pin update means 30 PRs | **One central, versioned workflow** called by every repo |
| Security as the only triager, forever | Doesn't scale; security becomes the bottleneck and the enemy | Security triages during the pilot, then **champions** in each team take over with clear rules |
| Nobody owns the pipeline | It rots: tools age, rules drift, breakages linger | **Clear ownership**: platform team runs it, AppSec owns rules and policy, teams own fixes |

---

## 2. Plan in phases

### Phase 0 — Inventory (weeks 0–2)
- List repositories, languages, frameworks, CI systems and **owners** (service catalog / CODEOWNERS). No owner → no
  routing → no fixes.
- What scanners already exist, and what people think of them.
- Pick **2–3 pilot teams**: willing, with different stacks, at least one critical service.
- Agree success metrics (section 5) and publish the plan — no surprise gates.

### Phase 1 — Pilot (weeks 2–6)
- Build the **central reusable workflow** (GitHub `workflow_call`, versioned with tags). A team adopts it with ~5 lines.
- Run in **report-only** mode: everything visible, nothing blocks.
- **Baseline** existing findings into the backlog.
- Security triages every finding itself: measure the false-positive rate per rule, tune or drop noisy rules, write custom
  rules for the organisation's architecture invariants (e.g. the tenant-filter rule here).
- Measure time added to PRs. Fix whatever the pilot teams complain about — they are the reference customers.

### Phase 2 — Waves (weeks 6–16)
- Waves of **5–8 teams**. Per team: onboarding session → 2 weeks report-only → switch the gate on for **new** findings
  of the agreed severities.
- Org-level ruleset makes the central checks **required**; no per-repo opt-out.
- Each team names a **security champion** (~10% time): first-line triage, owns exceptions for low/medium.
- Weekly office hours; a public channel for questions and false-positive reports.

### Phase 3 — Steady state
- Monthly: metrics review, expired exceptions, rule-set changes (via PR, with release notes).
- Quarterly: tool and pin updates (scanners age — the ZAP lesson), retro with champions, backlog burn-down review.

---

## 3. Policy

### Gate — what blocks a PR

| Stage | Blocks on | Never blocks on |
|---|---|---|
| SAST | New findings from **high-confidence** rules (taint-based, own invariant rules) | Audit-style rules, existing findings |
| Secrets | Any new secret in the PR's commits | Old leaks (handled as incidents: rotate first) |
| Image | Fixable CRITICAL | Unfixable CVEs; HIGH and below (reported, routed) |
| DAST passive | Rules the application owns (error disclosure, PII, cookie flags) | Ingress-level headers unless the stand has prod parity |
| DAST active | — (nightly, never blocks) | — |

A rule may be promoted to gating only after **2 weeks in report-only with a false-positive rate under ~10%** on real
repositories. A gating rule that becomes noisy is demoted, not argued about.

### Triage and routing
- Findings are routed to the **owning team's tracker** (via CODEOWNERS / service catalog), not only the Security tab.
- Severity is set at triage, not by the tool: likelihood × impact, raised for internet exposure, tenant-crossing paths,
  CISA KEV, high EPSS; lowered for proven non-reachability (recorded as VEX "not affected").
- **SLA clock starts at triage.**

| Severity | Fix SLA | Notes |
|---|---|---|
| Critical | 7 days | Reachable or exposed; incident process if exploited in the wild |
| High | 30 days | |
| Medium | 90 days | |
| Low | Backlog | Fixed opportunistically or accepted |

Breached SLA → escalation to the team lead, then to the engineering manager; visible in the monthly review.

### Exceptions
- Self-service, in code or in a central file: **reason + approver + expiry**. Approver: champion for low/medium, AppSec for
  high/critical.
- Default expiry **90 days**; on expiry the finding is active again and blocks if it would gate.
- Accepted risks that are *permanent by design* (e.g. `0.0.0.0` inside a container) go into the rule exclusion list with a
  reason — reviewed when the reason may no longer hold.

### Break-glass
- Emergency hotfix may bypass the gate with a named approver; the bypass is logged and creates a follow-up ticket that
  carries the normal SLA. Bypasses are reported monthly — a rising number means the gate is wrong, not the teams.

### False-positive loop
- A developer marks a finding as false positive (label / dismiss reason) → AppSec reviews within **2 working days** →
  rule tuned, excluded or the finding confirmed with an explanation. Fast answers are what keep trust.

---

## 4. Who owns what

| Who | Owns |
|---|---|
| Platform / DevEx team | The central workflow: runners, performance, pins and tool updates, the org ruleset |
| AppSec | Rule sets and policy, custom rules, triage during the pilot, high/critical exceptions, metrics |
| Security champions | First-line triage in their team, low/medium exceptions, feedback to AppSec |
| Service teams | Fixing findings within SLA; keeping the API spec current (it is the DAST attack surface) |
| Engineering leadership | SLA escalations; backing the "gate stays on" decision |

---

## 5. Metrics

| Metric | Healthy trend | Why |
|---|---|---|
| Coverage: repos with the required checks | → 100% | Unscanned repos are the real risk |
| New criticals/highs introduced per month | ↓ | The point of gating new code |
| % fixed within SLA, MTTR by severity | ↑ / ↓ | Are findings actually fixed? |
| False-positive / dismiss rate per rule | < ~10% on gating rules | Trust |
| Time added to PRs (p50 / p95) | < 5 min | Speed |
| Bypasses and active exceptions | Flat or ↓ | Gate fitness, hidden debt |
| Developer survey: "the checks help me" | ↑ | Adoption is a product |

**Anti-metric:** total number of findings. Rewarding a lower count rewards turning rules off; rewarding a higher count
rewards noise.

---

## 6. What this repository already demonstrates

| Rollout element | Here |
|---|---|
| Gate only on new findings (baseline) | Semgrep `--baseline-commit`, gitleaks on PR commits |
| Curated rules with reasons | `semgrep-rules/excluded-rules.txt` — 10 findings → 2 |
| Custom rule for an architecture invariant, with tests | `query-without-tenant-filter` |
| Narrow gates, full reporting | Image: fixable CRITICAL only; DAST: FAIL/WARN in `.zap/rules.tsv` |
| Required checks, no bypass | Ruleset "main: security gate" |
| Nightly heavy scans → one ticket with SLA | `dast-nightly.yml` → issue |
| Performance budget | PR feedback in ~1.5 minutes |

Not here (org-level): the central reusable workflow, the org ruleset, routing to team trackers, champions, metrics.

---

> **Interview answer (30 seconds):** "I'd treat it as a product rollout. Inventory and owners first, then a pilot with
> two or three teams in report-only mode while we baseline the backlog and tune the rules. Then waves of five to eight
> teams: two weeks report-only, then a gate on *new* high-confidence findings only. One central workflow, findings
> routed to team trackers with SLAs, exceptions with an expiry, champions in each team, and a two-day answer on false
> positives. I'd measure new criticals introduced, SLA compliance, false-positive rate and PR time — never the raw
> finding count."
