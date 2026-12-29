<a href="https://raw.githubusercontent.com/Balanov/Balanov/main/docs/readme/field-note.svg?inline=3"><img width="100%" src="https://raw.githubusercontent.com/Balanov/Balanov/main/docs/readme/field-note.svg?inline=3" alt="Anton Balanov. Open-source infrastructure for AI agents. Six featured projects, 300+ GitHub stars and 60 forks as of December 2026."></a>

I build **local-first tools** for developers who need to run agents, control their actions and verify the results.

| Task | Tools and GitHub stars |
|:---|:---|
| **Run** | **[uncut](https://github.com/Balanov/uncut#readme)** `★ 100+` &nbsp; Run coding agents headlessly and detect cut-off responses.<br>**[shim](https://github.com/Balanov/shim#readme)** `★ 80+` &nbsp; Use models, MCP tools and skills from the terminal. |
| **Control** | **[skein](https://github.com/Balanov/skein#readme)** `★ 25+` &nbsp; Coordinate agents and reject stale results.<br>**[latch](https://github.com/Balanov/latch#readme)** `★ 25+` &nbsp; Require approval before an agent commits an action. |
| **Verify** | **[equal](https://github.com/Balanov/equal#readme)** `★ 30+` &nbsp; Replay API calls offline and export an OpenAPI spec.<br>**[verdict](https://github.com/Balanov/verdict#readme)** `★ 40+` &nbsp; Classify command outcomes with a 197 KB local model. |

<sub>GitHub snapshot · 29 Dec 2026 · 314 stars and 60 forks across these six independent projects.</sub>

**Recorded Windows tests** · [Skein stopped 160/160 process trees](https://github.com/Balanov/skein/blob/64240e57a8582c58c92045ee5a859f8c75448726/bench/results/windows-amd64-stop.json) · [Equal passed 22/22 API checks](https://github.com/Balanov/equal/blob/8b7198a52fc04fbc590f9caa747f330168a85355/bench/results/windows-amd64-proof.json)

**Try it in your browser:** [Reveal one missing byte](https://balanov.github.io/one-byte-apart/) · [Find the odd failure in 100 logs](https://balanov.github.io/chunk-fold/?case=http) · [Watch the $100 test](https://github.com/Balanov/proof-mcp#readme)

<details>
<summary><strong>Engineering checks</strong> · What the tests measured</summary>

- **[uncut](https://github.com/Balanov/uncut)** · Six recorded checks cover byte transport and explicit rejection of a truncated response. A provider can still cut an answer. The point is to surface it.
- **[skein](https://github.com/Balanov/skein)** · The stop test covered 20 runs of eight parent–child process trees. It checked that the child processes stopped sending heartbeats, too.
- **[equal](https://github.com/Balanov/equal)** · The recorded end-to-end example passed 22 checks, from capture and redaction to offline replay. A replay with no recorded match fails instead of calling the live API.
- **[verdict](https://github.com/Balanov/verdict)** · When pytest collected zero tests, the classifier returned `unknown`. Its prediction is advisory, not a guarantee of success.

These are project test results, not production success rates.

</details>

<details>
<summary><strong>A working example: the $100 test</strong> · How one passing test hid a bug</summary>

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
<summary><strong>More infrastructure</strong> · APIs, payment trails and local tools</summary>

**Connect and approve** · [shim](https://github.com/Balanov/shim) brings tools into the terminal. [latch](https://github.com/Balanov/latch) defines the exchange between an agent and a service: quote, approval, commit and receipt. [Latch in the official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers/io.github.Balanov%2Flatch/versions/0.2.4).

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
