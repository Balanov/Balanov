<div align="center">
  <h1>Anton Balanov</h1>
  <p><strong>Local-first AI advisors and verifiable AI tools.</strong><br>Founder of Balanov.PRO / BAIagent.</p>
  <p>
    <a href="https://balanov.pro/">balanov.pro</a> ·
    <a href="https://github.com/Balanov/pact">PACT</a> ·
    <a href="https://github.com/Balanov/attest">attest</a> ·
    <a href="https://github.com/Balanov/pact-store">pact-store</a> ·
    <a href="https://github.com/Balanov/readiness-probe">readiness-probe</a>
  </p>
</div>

PACT here means Protocol for Agent-initiated Commerce Transactions - the format in [github.com/Balanov/pact](https://github.com/Balanov/pact), not the unrelated PACT by openpactprotocol.

## The current wave: agent-initiated payments

An agent that can spend money needs one thing the stack does not give it: a way for somebody else
to check, later, that what happened is what was agreed. The formats for how agents _talk_ to shops
are everywhere. The format for how a payment was _authorised and executed_ barely existed.

<div align="center">
  <table>
    <tr>
      <td><a href="https://github.com/Balanov/pact"><b>PACT</b></a><br>the format: quote, consent, commit, receipt, chained by digests. A GitHub template, five conformance vectors, and a spec any language can implement byte for byte.</td>
      <td><a href="https://github.com/Balanov/attest"><b>attest</b></a><br>an independent Go verifier: one static binary, standard library only, offline, fail-closed. Proves the format is portable.</td>
      <td><a href="https://github.com/Balanov/pact-store"><b>pact-store</b></a><br>a reference merchant with a browser demo you can run in thirty seconds. Copy it into your own stack.<br><a href="https://github.com/Balanov/pact-conformance"><b>pact-conformance</b></a><br>a GitHub Action that verifies a payment trail in CI and ships a badge.<br><a href="https://github.com/Balanov/awesome-pact"><b>awesome-pact</b></a><br>implementations, merchants and writing, open for additions.</td>
    </tr>
  </table>
</div>

## How I decide what to build

Not by taste. I measured the attention economy on public GitHub data — 2 400 repositories,
515 hours of event streams, and a walk-forward model — and kept the three rules the data actually
supports:

| Rule | Measured basis |
|---|---|
| Ship in a niche with 5-15 new repositories a month, not in a crowd | supply above 20/month dilutes a theme's share of attention |
| Aim for 3+ independent authors in the first 30 days | 58.0% of hits versus 4.3% of misses — a 13.5x lift |
| Make the first star land within 13 days | median day of first star for hits is 13; misses never get one |

The predictor behind those rules is breadth of contributors, not code volume. Attention follows
authors, and each author brings their own audience.

## The family

- [uncut](https://github.com/Balanov/uncut) — the lossless, headless coding agent harness
- [shim](https://github.com/Balanov/shim) — tiny local-first AI harness: any model, MCP, Agent Skills
- [latch](https://github.com/Balanov/latch) — one tiny HTTPS contract between any agent and any service
- [verdict](https://github.com/Balanov/verdict) — 197 KB semantic verifier for AI agent tool calls
- [equal](https://github.com/Balanov/equal) — real API traffic into a local sandbox and an OpenAPI spec
- [skein](https://github.com/Balanov/skein) — fail-closed swarm orchestration
- [readiness-probe](https://github.com/Balanov/readiness-probe) — what an AI shopping agent can actually read from a storefront
- [mcp-attest](https://github.com/Balanov/mcp-attest) — authorization conformance harness for MCP servers
- [held](https://github.com/Balanov/held), [asbuilt](https://github.com/Balanov/asbuilt), [until](https://github.com/Balanov/until), [priemka](https://github.com/Balanov/priemka) — evidence-gated measurement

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
