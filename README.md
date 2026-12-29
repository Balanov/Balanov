<div align="center">
  <h1>Anton Balanov</h1>
  <p><strong>Local-first AI advisors and verifiable AI tools.</strong><br>Founder of Balanov.PRO / BAIagent.</p>
  <p>
    <a href="https://balanov.pro/">balanov.pro</a> ·
    <a href="https://github.com/Balanov/uncut">uncut</a> ·
    <a href="https://github.com/Balanov/shim">shim</a> ·
    <a href="https://github.com/Balanov/verdict">verdict</a> ·
    <a href="https://github.com/Balanov/equal">equal</a> ·
    <a href="https://github.com/Balanov/pact">PACT</a>
  </p>
</div>

<a href="https://raw.githubusercontent.com/Balanov/Balanov/main/docs/readme/field-note.svg?inline=1"><img width="100%" src="https://raw.githubusercontent.com/Balanov/Balanov/main/docs/readme/field-note.svg?inline=1" alt="Anton Balanov: a missed test, a slide, a sample and a payment trail."></a>

<details>
<summary><strong>Explore the tools and the evidence behind these examples</strong></summary>

- [proof-mcp](https://github.com/Balanov/proof-mcp) · Which tests actually ran?
- [office-proof-mcp](https://github.com/Balanov/office-proof-mcp) · Does the slide agree with the workbook?
- [Machine Labor Atlas](https://github.com/Balanov/machine-labor-atlas) · What changes if you drop one recipient?
- [PACT conformance](https://github.com/Balanov/pact-conformance) · Does the trail include consent?

</details>

I build small, fail-closed tools for AI agents and write about how I choose them.

**[Chunk Fold](https://github.com/Balanov/chunk-fold)** · Find one different failure among 100 logs without sending every stack to an AI agent. [Try the API test](https://balanov.github.io/chunk-fold/?case=http) or [run the CLI](https://www.npmjs.com/package/chunk-fold).

**One Byte Apart** · I test where coding agents lose tool output. [Try the one-byte experiment](https://balanov.github.io/one-byte-apart/) or [run the offline CLI](https://github.com/Balanov/one-byte-apart#readme).

## The family

- [uncut](https://github.com/Balanov/uncut) — the lossless, headless coding agent harness
- [shim](https://github.com/Balanov/shim) — tiny local-first AI harness: any model, MCP, Agent Skills
- [latch](https://github.com/Balanov/latch) — one tiny HTTPS contract between any agent and any service
- [verdict](https://github.com/Balanov/verdict) — 197 KB semantic verifier for AI agent tool calls
- [equal](https://github.com/Balanov/equal) — real API traffic into a local sandbox and an OpenAPI spec
- [skein](https://github.com/Balanov/skein) — fail-closed swarm orchestration
- [ghost-research](https://github.com/Balanov/ghost-research) — local scanner for repeated work in Python and 17 more languages, with reproducible timings
- [setti](https://github.com/Balanov/setti) — native Windows settings launcher: fuzzy search over 220 settings pages in 3.4 MB
- [machine-labor-atlas](https://github.com/Balanov/machine-labor-atlas) — where AI-assisted code goes: 131 links to 33 open-source projects

Also: [mcp-attest](https://github.com/Balanov/mcp-attest), [held](https://github.com/Balanov/held), [asbuilt](https://github.com/Balanov/asbuilt), [until](https://github.com/Balanov/until), [priemka](https://github.com/Balanov/priemka), [readiness-probe](https://github.com/Balanov/readiness-probe).

## Now: PACT

A contract for agent-initiated payments: quote, consent, commit, receipt, chained by digests.

[pact](https://github.com/Balanov/pact) · [attest](https://github.com/Balanov/attest) · [pact-store](https://github.com/Balanov/pact-store) · [pact-conformance](https://github.com/Balanov/pact-conformance) · [awesome-pact](https://github.com/Balanov/awesome-pact)

## How I decide what to build

Not by taste. I measured the attention economy on public GitHub data — 2 400 repositories,
515 hours of event streams, and a walk-forward model — and kept the three rules the data actually
supports:

- Ship in a niche with 5-15 new repositories a month, not in a crowd — supply above 20/month dilutes a theme's share of attention.
- Aim for 3+ independent authors in the first 30 days — 58.0% of hits versus 4.3% of misses, a 13.5x lift.
- Make the first star land within 13 days — median day of first star for hits is 13; misses never get one.

The predictor behind those rules is breadth of contributors, not code volume. Attention follows
authors, and each author brings their own audience.

## On balanov.pro

Practical pages on running AI agents (in Russian):

- [Working with AI agents](https://balanov.pro/ai-agents/) - what the tools do and which are free
- [Setting up an AI agent](https://balanov.pro/ai-agent-setup/) - connect, install, run locally
- [Chatting with AI agents](https://balanov.pro/ai-agent-chat/) - one agent and several agents in one chat
- [Building a system of AI agents](https://balanov.pro/ai-agent-system/) - roles, handoff contracts, verification
- [Learning to work with AI agents](https://balanov.pro/ai-agent-learning/) - reading logs, training quality
- [Map of the ecosystem](https://balanov.pro/all/) - every project in one place

## What these have in common

Small surfaces, explicit boundaries, fail-closed behaviour, and a command behind every claim.
A receipt is not proof. The chain is.

MIT by default. Forks, ports and independent implementations are welcome — the vectors and the spec
are there so that somebody else can check my work.
