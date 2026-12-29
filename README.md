<a href="https://raw.githubusercontent.com/Balanov/Balanov/main/docs/readme/field-note.svg?inline=4"><img width="100%" src="https://raw.githubusercontent.com/Balanov/Balanov/main/docs/readme/field-note.svg?inline=4" alt="Anton Balanov · AI agent infrastructure. Both runs exited 1. After a shim fix, the model can see which run printed got 0 and which printed got 7."></a>

I build **open-source infrastructure for AI agents**. When a command fails, I want to see the actual error. When I stop an agent, I want its child processes to stop too.

**[Try One Byte Apart ↗](https://balanov.github.io/one-byte-apart/)** · Click **Add one byte** to make `got 0` and `got 7` look identical in OpenCode’s recent history. Remove it to bring the difference back.

<details>
<summary><strong>Both runs said “exit status 1”. What did the agent miss?</strong></summary>

In a separate test, two builds of [shim](https://github.com/Balanov/shim#readme) ran `node check.cjs` against a local provider. Both failures returned exit code 1. Here is what changed in the next request:

| Run | Before the fix | Diagnostic retained after the fix |
|:---|:---|:---|
| A | `exit status 1` | `expected 42, got 0` |
| B | `exit status 1` | `expected 42, got 7` |

Before the fix, the next requests were byte-for-byte identical. The fixed build kept the diagnostic **and** the exit status. The one-byte difference survived saving and resuming the session. The browser demo above tests a different boundary: one OpenCode history fragment, not a full request.

[Compare the recorded builds](https://github.com/Balanov/one-byte-apart/blob/main/results/shim.json) · [Run One Byte Apart locally](https://github.com/Balanov/one-byte-apart#readme)

</details>

## What breaks in practice

**The $101 test passed. What happened at $100?** Node skipped `shipping.check.cjs`. [proof-mcp](https://github.com/Balanov/proof-mcp#readme) accepted the one passing test by default. Raising the minimum to two caught the gap in the **same saved run**.

<details>
<summary><strong>Reveal the $100 bug and the one-character fix</strong></summary>

Shipping should be free starting at $100. Run `node --test shipping.check.cjs` explicitly. The $100 assertion fails: `false !== true`. Rename it to `shipping.test.cjs` so Node can find it, then fix the boundary:

```diff
- return subtotal > 100;
+ return subtotal >= 100;
```

Now both tests run and pass. A minimum count can catch a missing test, but it cannot tell you **which** test ran. [See the five checks](https://github.com/Balanov/proof-mcp) or see how [verdict](https://github.com/Balanov/verdict#readme) classifies an empty test run as `unknown`.

</details>

**The API is offline. Can I still test the client?** [equal](https://github.com/Balanov/equal#readme) replayed saved responses after the server shut down. An unknown request returned `404` locally. A separate [compatibility check](https://github.com/Balanov/equal/blob/8b7198a52fc04fbc590f9caa747f330168a85355/bench/results/windows-amd64-proof.json) caught the exact field that changed: `body/name` went from `Ada` to `Broken`.

**The agent stopped. Did its workers?** [skein](https://github.com/Balanov/skein#readme) stopped eight process trees per run. The [Windows test](https://github.com/Balanov/skein/blob/64240e57a8582c58c92045ee5a859f8c75448726/bench/results/windows-amd64-stop.json) checked that the children stopped sending heartbeats too, across all 160 trees.

**The slide looks right. Revenue is wrong.** PowerPoint said `999`. Excel said `120`. [Office Proof](https://github.com/Balanov/office-proof-mcp#readme) passed the layout but [flagged the mismatch](https://github.com/Balanov/office-proof-mcp/blob/c8c293703b3cf967ec34527ace870e29c1f4e915/bench/head_to_head.json#L817-L838) when given the source workbook.

## Pick a tool

| I need to… | Start here |
|:---|:---|
| Run an agent locally | [shim](https://github.com/Balanov/shim) for terminal work, [uncut](https://github.com/Balanov/uncut#readme) for headless runs. A [cut-off response](https://github.com/Balanov/uncut/blob/a1a6c29a87cd32eebce7ccde853f950fb7e2df70/bench/results/windows-amd64-proof.json) produced exit code `3` and no partial answer on stdout. |
| Control what happens next | [skein](https://github.com/Balanov/skein) rejects late results. [latch](https://github.com/Balanov/latch#readme) lets a service require approval before committing an action. |
| Verify a result | [equal](https://github.com/Balanov/equal) compares API behavior. [verdict](https://github.com/Balanov/verdict) classifies command outcomes locally. |

<sub>GitHub · 29 Dec 2026 · 314 ★ and 60 forks across the six tools in the table above, including <a href="https://github.com/Balanov/uncut">uncut</a> (100+ stars) and <a href="https://github.com/Balanov/shim">shim</a> (80+).</sub>

<details>
<summary><strong>More hands-on examples</strong> · Logs, payments and research</summary>

- [Find the odd failure among 100 logs](https://balanov.github.io/chunk-fold/?case=http) · [Chunk Fold](https://github.com/Balanov/chunk-fold) groups repeated failures and keeps every original. [CLI](https://www.npmjs.com/package/chunk-fold)
- [Compare two €146 receipts](https://github.com/Balanov/pact-conformance) · One trail is missing consent. A matching total can’t prove approval.
- [Remove one recipient](https://github.com/Balanov/machine-labor-atlas) · In this sample, excluding Sqruff leaves 32 of 131 links. [Try the recount](https://balanov.github.io/machine-labor-atlas/#lab).

</details>

<details>
<summary><strong>More infrastructure</strong> · APIs, payment trails and local tools</summary>

**Connect and approve** · [shim](https://github.com/Balanov/shim) brings tools into the terminal. [latch](https://github.com/Balanov/latch) defines the exchange between an agent and a service: quote, approval, commit and receipt. [Latch in the official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers/io.github.Balanov%2Flatch/versions/0.2.4).

**Inspect code and systems** · [GHOST](https://github.com/Balanov/ghost-research) looks for repeated work in source code. [Setti](https://github.com/Balanov/setti) finds Windows settings. [asbuilt](https://github.com/Balanov/asbuilt) inventories a server.

**Verify a payment trail** · [PACT](https://github.com/Balanov/pact) links an offer, consent, a commit and a receipt. [Create a sample](https://github.com/Balanov/pact-store) · [Verify it offline](https://github.com/Balanov/attest) · [Explore the ecosystem](https://github.com/Balanov/awesome-pact)

**More checks** · [mcp-attest](https://github.com/Balanov/mcp-attest) · [held](https://github.com/Balanov/held) · [until](https://github.com/Balanov/until) · [priemka](https://github.com/Balanov/priemka) · [readiness-probe](https://github.com/Balanov/readiness-probe)

</details>

<details>
<summary><strong>Research &amp; writing</strong> · How I select problems and test assumptions</summary>

I study where AI-assisted code goes and how open-source projects attract attention. In my analysis of 2,400 repositories and 515 hours of GitHub events, early contributor diversity distinguished the groups I compared. That association does not tell us what caused a project to take off.

**Guides in Russian** · [Working with AI agents](https://balanov.pro/ai-agents/) · [Setup](https://balanov.pro/ai-agent-setup/) · [Chat](https://balanov.pro/ai-agent-chat/) · [Multi-agent systems](https://balanov.pro/ai-agent-system/) · [Learning to work with agents](https://balanov.pro/ai-agent-learning/)

</details>

---

Founder of [Balanov.PRO](https://balanov.pro/) / BAIagent &nbsp; · &nbsp; [All projects ↗](https://balanov.pro/all/)
