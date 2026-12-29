<a href="https://raw.githubusercontent.com/Balanov/Balanov/main/docs/readme/field-note.svg?inline=2"><img src="https://raw.githubusercontent.com/Balanov/Balanov/main/docs/readme/field-note.svg?inline=2" width="100%" alt="Anton Balanov. I build tools that check what AI agents actually did. Node exited 0, but no tests ran."></a>

**[proof-mcp ↗](https://github.com/Balanov/proof-mcp#readme)** &nbsp; Node exited 0. Did any tests run?

**[uncut ↗](https://github.com/Balanov/uncut#readme)** &nbsp; Know when a model cuts its answer short.

**[One Byte Apart ↗](https://balanov.github.io/one-byte-apart/)** &nbsp; Two failures look identical. Reveal the byte that separates them.

<details>
<summary><strong>Inside the $100 test</strong> · How a passing test hid a bug</summary>

Orders of $100 or more ship free. I wrote `subtotal > 100` instead of `subtotal >= 100`.

1. `node --test` skipped `shipping.check.cjs`. Exit code: **0**. Tests run: **0**.
2. I added a test for $101. It passed. The default check required one test, so it passed too. The $100 case was still missing.
3. I asked [proof-mcp](https://github.com/Balanov/proof-mcp) to check the **same saved run** against a minimum of two tests. The verdict stayed `success`, but `proven` changed to `false`.
4. I renamed the file to `shipping.test.cjs`. Now the $100 test ran and failed. Adding `=` fixed the bug. Both tests passed.

A count tells you how many tests ran, not which ones. Run the test by name when its identity matters.

</details>

<details>
<summary><strong>More experiments</strong> · Wrong numbers, missing approvals and lost output</summary>

- [Office Proof](https://github.com/Balanov/office-proof-mcp) · The slide says 999. The workbook says 120. Which check catches it?
- [PACT conformance](https://github.com/Balanov/pact-conformance) · Two receipts show €146. Which trail is missing consent?
- [Machine Labor Atlas](https://github.com/Balanov/machine-labor-atlas) · Remove one recipient from the sample. Why do 131 links become 32?
- [Chunk Fold](https://github.com/Balanov/chunk-fold) · Find the odd failure in 100 logs and recover the original. [Try the HTTP case](https://balanov.github.io/chunk-fold/?case=http) · [CLI](https://www.npmjs.com/package/chunk-fold)
- [One Byte Apart](https://github.com/Balanov/one-byte-apart#readme) · Compare what a tool printed with what the model received. Run it offline.

</details>

<details>
<summary><strong>Tools by task</strong> · Run agents, inspect APIs and verify payments</summary>

**Run agents locally** · [uncut](https://github.com/Balanov/uncut) for headless runs, [shim](https://github.com/Balanov/shim) for the terminal, [skein](https://github.com/Balanov/skein) for coordinating agents.

**Check tool calls** · [verdict](https://github.com/Balanov/verdict) classifies command outcomes. [equal](https://github.com/Balanov/equal) turns API traffic into a local sandbox and an OpenAPI spec. [latch](https://github.com/Balanov/latch) connects agents and services over HTTPS.

**Inspect code and systems** · [GHOST](https://github.com/Balanov/ghost-research) looks for repeated work in source code. [Setti](https://github.com/Balanov/setti) finds Windows settings. [asbuilt](https://github.com/Balanov/asbuilt) inventories a server.

**Verify a payment trail** · [PACT](https://github.com/Balanov/pact) links an offer, consent, a commit and a receipt. [Create a sample](https://github.com/Balanov/pact-store) · [Verify it offline](https://github.com/Balanov/attest) · [Explore the ecosystem](https://github.com/Balanov/awesome-pact)

**More checks** · [mcp-attest](https://github.com/Balanov/mcp-attest) · [held](https://github.com/Balanov/held) · [until](https://github.com/Balanov/until) · [priemka](https://github.com/Balanov/priemka) · [readiness-probe](https://github.com/Balanov/readiness-probe)

</details>

<details>
<summary><strong>Research &amp; writing</strong> · Open source and practical guides</summary>

I studied 2,400 public GitHub repositories and 515 hours of events. I used a walk-forward model to look for early signs of attention.

- **Niche size.** I look for topics with 5–15 new projects a month. Above 20, individual projects tended to get a smaller share of attention.
- **Contributors.** In my sample, 58.0% of hits had at least three independent authors in the first 30 days, versus 4.3% of misses.
- **First star.** Among hits, the median time to the first star was 13 days.

These observations guide what I explore. They don’t tell us what caused a project to take off.

**Guides in Russian** · [Working with AI agents](https://balanov.pro/ai-agents/) · [Setup](https://balanov.pro/ai-agent-setup/) · [Chat](https://balanov.pro/ai-agent-chat/) · [Multi-agent systems](https://balanov.pro/ai-agent-system/) · [Learning to work with agents](https://balanov.pro/ai-agent-learning/)

</details>

---

Founder of [Balanov.PRO](https://balanov.pro/) / BAIagent &nbsp; · &nbsp; [All projects ↗](https://balanov.pro/all/)
