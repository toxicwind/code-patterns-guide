<div align="center">

# code-patterns-guide

**A forward-looking style guide for using forge as the master over five code-intelligence capabilities: borrow, search, paper-finder (correlate), race, and audit.**

*Synthesised for the assisted-by-AI era. Rules carry flat R-NNN ids so they can be cited in code review, commit messages, and PR replies. Renumbering is forbidden.*

</div>

---

1. [Scope](#scope)
2. [Rules](#rules)
3. [Gates](#gates)
4. [Contributing](CONTRIBUTING.md)

---

## Scope

What this guide governs: how an agent drives `forge` (the `code-patterns` engine,
`bin/forge`) and its five capabilities -- **borrow** (R-1xx), **search** (R-2xx),
**paper-finder/correlate** (R-3xx), **race** (R-4xx), and **audit** (R-5xx) -- as a
single coordinating master (R-6xx), end to end through forge-mcp and the CLI.

What it deliberately does not: prescribe the internals of each provider, or
hand-roll what the engine already exposes. We race first and hand-roll only when
the fast path is truly absent (R-1xx).

## Rules

Rules are flat-numbered by area. Each rule carries a statement, a **Why** naming
the failure mode it prevents, a **Correct/Avoid** pair where the domain allows
executable examples, and **Provenance**.

<!-- ============ R-1xx: COMPOSE (all 5, forward) ============ -->

### R-1xx: Compose

**R-101. Treat forge as the coordinating master, not five separate tools.**
Plan one orthogonal jump -- borrow the shape, search your tree, correlate the
literature, race the candidates, audit the claim -- and let forge carry all five
in flight concurrently.

*Why.* The failure mode is sequential, disconnected hops: you borrow without
searching your own tree, race without grounding, audit after the decision is set
and nothing changes. Latency becomes a correctness criterion when the answers
compete instead of queue (hft-latency doctrine).

Correct:
```bash
forge borrow "vector index compaction" &     # prior art (code + papers)
forge retrieve --query "Session.create" &    # your own tree, in parallel
forge paper "agentic session compaction" &   # correlate the literature
forge audit --claim "Session.create opens a sqlite db" &
wait   # all legs raced; first valid shapes the rest
```
Avoid:
```bash
forge borrow "vector index compaction"   # ...wait...
forge search "Session.create"            # ...wait again...
forge audit "Session.create opens a db"  # sequential; slow is wrong
```

**R-102. Lead with the documented fast path on every capability invocation.**
The engine exposes targeted, single-unit calls (a file, a symbol, a claim) that
complete in milliseconds; whole-catalog sweeps only when explicitly warranted.

*Why.* Whole-package sweeps are the slow path; a single-file borrow/search/audit
can be 100x-10000x faster. Every invocation should ask "is there a narrower fast
path first?"

**R-103. Prefer the MCP surface (forge-mcp) when an agent context is active.**
The skill registers the binary's capabilities as MCP tools
(`forge_retrieve`, `forge_borrow`, `forge_paper`, `forge_race`, `forge_audit`);
call those tools where the transport is available, and fall back to the CLI only
off-MCP. One capability, one named tool, no shell-ad-hoc-ery.

<!-- ============ R-2xx: BORROW ============ -->

### R-2xx: Borrow

**R-201. State the exact capability you are borrowing, not a vague topic.**
A borrow query is a noun-phrase capability -- "session compaction capillary
limit" -- so cross-source ranking can tie papers to code fairly.

*Why.* Vague topics produce paper-biased or code-biased result mixes that
resolve to the wrong leg; the query shape drives the fair cross-source rank.

Correct: `forge borrow "session compaction capillary limit" --per-source 5`
Avoid: `forge borrow "how do sessions work"`

**R-202. Borrow before inventing; never invent a shape forge already races.**
If any prior art leg returns a candidate, adopt/adapt it (attribution) rather than
hand-rolling the pattern from scratch.

*Why.* Reinvention burns the latency the race just bought and reintroduces bugs
the borrowed, proven shape already solved (hft-latency "borrow before inventing").

<!-- ============ R-3xx: PAPER-FINDER / CORRELATE ============ -->

### R-3xx: Paper-finder (correlate)

**R-301. Use paper-finder to correlate agentic/tooling engineering with the
academic literature, naming the lineage.**
When a claim or design touches agentic behavior, routing, or tool orchestration,
run `forge paper` (or `forge_paper`) to surface arXiv/OpenAlex/S2/DBLP grounding,
and cite the lineage (arXiv id or doi) in the decision.

*Why.* The failure mode is building on folklore. Correlating the literature
turns a guess into a referenced position and surfaces prior work that changes the
design before the code is written.

Correct:
```bash
forge paper "agentic session compaction routing" --per-source 5
# -> cites 3 arXiv ids; design cites them
```
Avoid:
```bash
# no correlation; the design reinvents what arXiv 26xx already bounded
```

**R-302. Correlate, do not collect.** Keep the correlated papers that change a
decision or ground a citation; discard the rest. A paper that changes nothing is
a collection, not a correlation.

*Why.* Unbounded paper dumps become noise that buries the signal; correlation is
the act of binding literature to a decision, which is one-forward not one-wide.

<!-- ============ R-4xx: RACE ============ -->

### R-4xx: Race

**R-401. Race redundant, distinct approaches; first valid wins.**
When fork-in-the-road over approach, run the candidates concurrently with a short
ceiling and let the first valid result decide. Never a sequential retry loop.

*Why.* A slow correct answer that arrives after a fast correct answer is the
wrong answer for the race (hft-latency). Redundant interception beats one
tortured path.

**R-402. Fail fast and record the loser as data, not failure.**
Each attempt gets a per-leg ceiling; a timed-out/errored leg is recorded with its
latency and abandoned, never retried in place.

*Why.* Blocked paths (dead mirror, slow provider) dominate the serial timeline;
recording the loser keeps it as a lesson while the winner advances the work.

<!-- ============ R-5xx: AUDIT ============ -->

### R-5xx: Audit

**R-501. Verify every claim against the AST before merging; never trust prose.**
Use `forge audit` (ast-grep) to confirm "X calls Y" or "A imports B" against the
abstract syntax tree and quote the evidence (file, line, node).

*Why.* READMEs and comments lie about what code does. An AST-verified claim is a
precondition for a durable decision; an unverified claim is a guess dressed as a
fact.

<!-- ============ R-6xx: MASTER ============ -->

### R-6xx: Master orchestration

**R-601. Close the loop: every work item ends with the three proof legs.**
Whatever you borrow/search/race, finish with (a) a searched local tree, (b) a
correlated paper lineage, and (c) an AST-audited claim. The trio is the exit
criterion, not individual steps.

*Why.* One or two legs leaves a decision half-grounded; the doctrine is maximal
and forward -- future-usable, cutting-edge, and proven.

**R-602. Keep the winner hot.** After a proven borrow or race, fold the winner
back so the next run leads with it instead of rediscovering it.

*Why.* A winner log is a cache, not a trophy; rediscovery is the slow path that a
proven winner should replace.

## Gates

Every change must pass all gates before merge. Run from repo root:

```bash
node bin/validate.js
```

`bin/validate.js` is the canonical proof command of the TASK phase
(`.github/prompts/task.prompt.md`). A change is not done until the gate exits 0.
Additionally, every rule added must carry flat R-NNN ids, a Why paragraph naming
the failure mode, a Correct/Avoid pair, and Provenance (upstream or
`estate-original`).

## SDD workflow

This repo dogfoods spec-driven development:

1. `/spec` - elicit a behavioral spec into `specs/NNN-<slug>/spec.md` (Plan agent, read-only).
2. `/task` - synthesize the rule + gate, one proof-gated step at a time.
3. `/verifySpec` - independent verification: Spec Fidelity + gate reproduction.

Synthesis and release authority are separated (SDAD, arXiv 2608.20341).
Elicitation precedes synthesis (SpecFirst, arXiv 2607.27167).