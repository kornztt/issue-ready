# IssueReady — Jira Data-Quality Auditor

> STEM2Connect AI Hackathon 2026 · Track: **Scientific Research**
> Solo entry by Zuo Tianrui (左湉睿), Yunnan Technology and Business University, School of Artificial Intelligence — Data Science and Big Data Technology (top-up undergraduate, Class of 2026).
> Live demo site: https://issue-ready.atlassian.net · Public repo: https://github.com/kornztt/issue-ready
> Devpost submission: see `DEVPOST-SUBMISSION.md` in this package. Demo video script: see `DEMO-VIDEO-SCRIPT.md`.

## The problem

Software teams live in Jira, but Jira data goes stale fast: required fields left blank,
priorities missing, labels inconsistent, issues that have not moved for months, and
duplicates nobody notices. Triage meetings then argue about the data instead of the work.
A team cannot prioritise what it cannot trust.

IssueReady answers one question for a whole project: **how healthy is this project's
Jira data, and what exactly is blocking triage?**

## What it does

IssueReady is a Forge app for Jira. One audit engine, four ways in:

1. **Project page — data-debt board.** The whole project's data debt at a glance:
   average score, verdict counts, top recurring problems, likely duplicates, and a
   "Fix first — top 5 priority issues" list (P0/P1/P2, worst first).
2. **Issue panel.** Every issue gets a 0–100 data-quality score with every failed
   check listed, with severity, and one-click fixes.
3. **Rovo agent — IssueReady Data Auditor.** Ask in plain language, e.g.
   "How healthy is this project's Jira data?" or "Audit DEMO-3 and tell me how to
   fix it". The agent answers **only from measured audit results, never guesses**.
4. **MCP server.** Six tools for any MCP-compatible agent (Claude Code, Cursor,
   VS Code): `audit-issue`, `list-data-debt`, `project-quality-summary`,
   `suggest-fixes`, `apply-fixes`, `bulk-apply-fixes`.

Fixes are deliberately safe and narrow: set a missing priority, normalise label
casing, post an audit comment. Nothing is written back without the user confirming
first — including bulk fixes.

## How scoring works (deterministic — no LLM, no guessing)

Every issue is scored 0–100 on six dimensions (weights sum to 100):

| Dimension | Weight |
|---|---|
| Completeness | 30 |
| Ownership | 20 |
| Planning | 15 |
| Labels | 15 |
| Freshness | 10 |
| Linkage | 10 |

Verdicts: **70+ READY** (and no critical findings), **50–69 NEEDS_WORK**,
**below 50 BLOCKED**. The same issue data always gives the same score.

Duplicates are found by word-level Jaccard similarity on title and on
summary + description (higher of the two; ≥ 0.7 = likely duplicate,
0.5–0.7 = similar, not a duplicate).

Every project audit is snapshotted (date, average, verdict counts) so the project
page shows the trend, and a scheduled audit re-runs every Monday. Audits can be
exported as CSV or as a Markdown report.

## Measured results (verified, not claimed)

- Unit tests: **11/11 passed**.
- Demo data, 12 issues: **average 83/100 — 8 READY, 3 NEEDS_WORK, 1 at 21/100**.
- Live production check: one audit returned **53/100 with 5 issues** to fix.
- MCP tools, local harness against demo data (`node demo-run.js` logic):
  `audit-issue` DEMO-3 = 85 / NEEDS_WORK; `project-quality-summary` = 13 issues,
  average 94/100, 11 READY / 1 NEEDS_WORK / 1 BLOCKED; `list-data-debt`
  worst-first starting at DEMO-5 (41, P0); `suggest-fixes` DEMO-5 = `[NO_PRIORITY]`.

## How to run

### Try it (no install)
Open the demo site https://issue-ready.atlassian.net and open the IssueReady
project page / an issue panel. No account of yours is needed to watch the demo video.

### Run the code
```bash
git clone https://github.com/kornztt/issue-ready.git
cd issue-ready
npm install
npm test          # unit tests (11/11 expected)
node demo-run.js  # demo audit against the bundled demo data
forge deploy      # deploys the Forge app to your own Atlassian site (needs a Forge CLI login)
```

The MCP server is exposed by Atlassian as:
`https://mcp.atlassian.com/forge/24c0092e-8290-46cc-9c49-7cc478bdf9a9`
(see `skill.md` / `MCP-USAGE.md` in the repo for Claude Code / Cursor / VS Code setup).

## AI disclosure — what AI was used, and what it was not

**Honest disclosure, as the hackathon requires:**

- **AI in the product:** the Rovo agent (IssueReady Data Auditor) is an AI agent:
  it understands a plain-language question, picks the right audit tool, and
  reports the measured result. The *scoring itself* is deterministic rules —
  no LLM is involved in scoring, and the agent is instructed to quote only
  numbers the tools return, never to invent a score.
- **AI in development:** AI coding assistants were used to write and debug code
  (scaffolding, boilerplate, test cases), and the author reviewed and tested every
  change. The demo data, scoring weights, and verdict thresholds are the author's
  own design.
- **What AI did not do:** no LLM generates scores, no AI-generated answers are
  presented as audit results, and no part of the submission was generated wholesale
  by AI without review.

## What existed before this hackathon, and what changed during it

- **Before STEM2Connect (already built, Nov 2026):** the Forge app (v2.3.0,
  live), the deterministic scoring engine, project data-debt board, issue panel,
  weekly scheduled audit, CSV/Markdown export, Rovo agent + 6 MCP tools, and
  the Codegeist 2026 Devpost submission (ID 1310254, Software Teams category).
- **Changed during STEM2Connect (27–29 Nov 2026):** this README (AI disclosure,
  run instructions, verified results in one place), the Devpost submission text,
  and the demo-video script — i.e. the submission package that makes the existing
  project reviewable by these judges. **No production code was changed in this
  window and no new feature is claimed that was not already live.**
- The Marketplace listing application (ECOHELP-186885) was submitted; it is not
  claimed here as an approved listing.

## Verification status (honest)

- Local verification of all 6 MCP tool payloads against demo data: done (see
  "Measured results" above).
- Remote MCP transport: probed — the endpoint returns HTTP 401 until an
  interactive Atlassian OAuth sign-in is completed, which is expected, not a bug.
- **Not yet done:** a full end-to-end tool call from a third-party client
  (Claude Code / Cursor) against the live site. That needs an interactive OAuth
  sign-in and has not been run. It is **not** claimed here.

## Limitations

- Built for Jira Cloud (Forge); it does not audit other trackers.
- Scoring covers data quality only — it does not judge whether the work itself
  is correct or well estimated.
- Duplicate detection is similarity-based and can flag genuinely similar (but
  distinct) issues; the verdict is "likely duplicate", not a certainty.

## What I learned / what is next

Building this taught me that "AI" in a tool people trust is mostly about
*not* guessing: a deterministic score the team can reproduce beats a confident
LLM answer they cannot check. Next: finish the third-party MCP end-to-end test,
add a per-team weekly data-debt digest, and test the board with a real student
team's project, not just demo data.

## License / IP

Original work by the author. No third-party code is presented as the author's own.
