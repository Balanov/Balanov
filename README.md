<a href="https://raw.githubusercontent.com/Balanov/Balanov/main/docs/readme/field-note.svg?inline=5"><img width="100%" src="https://raw.githubusercontent.com/Balanov/Balanov/main/docs/readme/field-note.svg?inline=5" alt="Anton Balanov · AI agent infrastructure. 300+ stars and 60+ forks across 33 public repositories. Six examples show what went wrong and what the tools caught."></a>

I build **open-source infrastructure for AI agents**. When an agent says “done”, I want to know which tests ran, which files changed and whether its workers actually stopped.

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

## How the tools fit together

Choose the part you need. The tools work independently, from the first command to the final check.

| Your task | Where to start |
|:---|:---|
| **Run an agent** | [shim](https://github.com/Balanov/shim#readme) connects models and tools in your terminal. [uncut](https://github.com/Balanov/uncut#readme) flags a response that ends too early. |
| **Control actions** | [skein](https://github.com/Balanov/skein#readme) stops workers and rejects late results. [latch](https://github.com/Balanov/latch#readme) lets a service require approval before it acts. [cordon](https://github.com/Balanov/cordon#readme) runs a skill command without network or secrets. |
| **Test an API** | [equal](https://github.com/Balanov/equal#readme) replays recorded traffic after the server shuts down. A compatibility check pinpoints changed fields such as `body/name`. |
| **Check the result** | [verdict](https://github.com/Balanov/verdict#readme) interprets command output. [proof-mcp](https://github.com/Balanov/proof-mcp#readme) checks your requirements. [Office Proof](https://github.com/Balanov/office-proof-mcp#readme) compares a slide against its workbook. |

**What does that catch?** The test for a $101 order passed, but Node skipped the test for exactly $100. Requiring two tests exposed the gap in the **same saved run**, without running the suite again.

<details>
<summary><strong>Reveal the $100 bug and the one-character fix</strong></summary>

Shipping should be free starting at $100. Run `node --test shipping.check.cjs` explicitly. The $100 assertion fails: `false !== true`. Rename it to `shipping.test.cjs` so Node can find it, then fix the boundary:

```diff
- return subtotal > 100;
+ return subtotal >= 100;
```

Now both tests run and pass. A minimum count can catch a missing test, but it cannot tell you **which** test ran. [See the five checks](https://github.com/Balanov/proof-mcp) or see how [verdict](https://github.com/Balanov/verdict#readme) classifies an empty test run as `unknown`.

</details>

## Architecture · two checks, shared evidence

A test runner can miss a test. A slide can show **999** when the workbook says **120**. Different checks catch these mistakes. Both tools use the same library to record what they found.

<a href="https://raw.githubusercontent.com/Balanov/Balanov/main/docs/readme/architecture.svg"><img src="https://raw.githubusercontent.com/Balanov/Balanov/main/docs/readme/architecture.svg" width="100%" alt="proof-mcp evaluates a command against requirements. office-proof-mcp checks a slide against Excel. Each uses mcp-attest receipt functions to keep its own local record."></a>

<details>
<summary><strong>Follow the code</strong> · classification, acceptance rules and local receipts</summary>

- **Command.** [proof-mcp’s classifier](https://github.com/Balanov/proof-mcp/blob/4a42c3ae6b07b43bd40cd3f2546858afac7d6089/src/proof_mcp/classify.py) combines rules with the local [verdict-tiny model](https://github.com/Balanov/verdict). [Acceptance checks](https://github.com/Balanov/proof-mcp/blob/4a42c3ae6b07b43bd40cd3f2546858afac7d6089/src/proof_mcp/tools.py#L190-L206) decide whether the evidence supports the claim. A `success` label can still yield `proven: false`.
- **Document.** [office-proof-mcp](https://github.com/Balanov/office-proof-mcp/blob/c8c293703b3cf967ec34527ace870e29c1f4e915/src/office_proof_mcp/verify.py) requires every blocking check to pass. In the [saved example](https://github.com/Balanov/office-proof-mcp/blob/c8c293703b3cf967ec34527ace870e29c1f4e915/bench/head_to_head.json#L817-L838), layout passed and the number failed the comparison with the supplied source.
- **Shared code, separate records.** The [command store](https://github.com/Balanov/proof-mcp/blob/4a42c3ae6b07b43bd40cd3f2546858afac7d6089/src/proof_mcp/store.py) and [document evidence module](https://github.com/Balanov/office-proof-mcp/blob/c8c293703b3cf967ec34527ace870e29c1f4e915/src/office_proof_mcp/evidence.py) both import [mcp-attest receipt functions](https://github.com/Balanov/mcp-attest/blob/97da38cd7c750e4728ef04ebefbdc81ac2850283/src/mcp_attest/receipts.py). A record documents the checks performed. It cannot cover a requirement nobody specified.

</details>

## Benchmarks · what the tests establish

Recorded Windows runs, not production guarantees. Open a result for the raw data or the method to reproduce it.

| Question | Observed result |
|:---|:---|
| Did a cut-off reply reach the next step? | [uncut returned exit 3 and wrote 0 bytes of partial output](https://github.com/Balanov/uncut/blob/a1a6c29a87cd32eebce7ccde853f950fb7e2df70/bench/results/windows-amd64-proof.json) with a scripted provider. [Method](https://github.com/Balanov/uncut/blob/a1a6c29a87cd32eebce7ccde853f950fb7e2df70/bench/README.md) |
| Did cancellation stop the children? | [160 of 160 process trees stopped](https://github.com/Balanov/skein/blob/64240e57a8582c58c92045ee5a859f8c75448726/bench/results/windows-amd64-stop.json). Child heartbeats stopped too. Median stop time: **142 ms** over 20 runs of eight trees. [Method](https://github.com/Balanov/skein/blob/64240e57a8582c58c92045ee5a859f8c75448726/bench/README.md) |
| Did the client need the live API? | [equal passed 22 checks](https://github.com/Balanov/equal/blob/8b7198a52fc04fbc590f9caa747f330168a85355/bench/results/windows-amd64-proof.json) using a test server. Offline replay returned `404` for a missing recording. The compatibility test located `Ada` → `Broken`. [Method](https://github.com/Balanov/equal/blob/8b7198a52fc04fbc590f9caa747f330168a85355/bench/README.md) |

<details>
<summary><strong>What was measured?</strong> · Inputs, timing boundaries and limitations</summary>

- **uncut:** A separate test transported a 442,400-byte UTF-8 payload through a prompt and resume. This checks transport, not whether a model understood every byte.
- **skein:** Timing starts with the stop command and ends when the run process exits. The test checks the heartbeats afterward. The median describes the group of eight trees, not one process.
- **equal:** The test recorded three interactions, shut the upstream down, replayed them offline and then checked compatible and deliberately incompatible implementations. The 22 checks are not a throughput measurement.

</details>

## Explore the ecosystem

[Find the odd log in 100](https://balanov.github.io/chunk-fold/?case=http) · [Compare two €146 receipts](https://github.com/Balanov/pact-conformance) · [Remove a project from the atlas](https://balanov.github.io/machine-labor-atlas/#lab)

<details>
<summary><strong>All 39 public repositories</strong> · grouped by what you want to do</summary>

- **Run agents** · [uncut](https://github.com/Balanov/uncut) · [shim](https://github.com/Balanov/shim) · [skein](https://github.com/Balanov/skein) · [until](https://github.com/Balanov/until) · [smartquick](https://github.com/Balanov/smartquick) · [cordon](https://github.com/Balanov/cordon)
- **Connect services and test APIs** · [latch](https://github.com/Balanov/latch) ([MCP Registry](https://registry.modelcontextprotocol.io/v0/servers/io.github.Balanov%2Flatch/versions/0.2.4)) · [equal](https://github.com/Balanov/equal) · [mcp-attest](https://github.com/Balanov/mcp-attest) · [42-mcp-bridge](https://github.com/Balanov/42-mcp-bridge) · [mail-proof-mcp](https://github.com/Balanov/mail-proof-mcp)
- **Verify results and inspect failures** · [verdict](https://github.com/Balanov/verdict) · [proof-mcp](https://github.com/Balanov/proof-mcp) · [office-proof-mcp](https://github.com/Balanov/office-proof-mcp) · [Chunk Fold](https://github.com/Balanov/chunk-fold) ([CLI](https://www.npmjs.com/package/chunk-fold)) · [One Byte Apart](https://github.com/Balanov/one-byte-apart#readme) · [priemka](https://github.com/Balanov/priemka) · [held](https://github.com/Balanov/held)
- **Check an agent payment trail** · [PACT specification](https://github.com/Balanov/pact) · [Reference store](https://github.com/Balanov/pact-store) · [Offline verifier](https://github.com/Balanov/attest) · [Shop-side conformance](https://github.com/Balanov/merchant-pact) · [Niche instance](https://github.com/Balanov/agent-payments-pact) · [CI checks](https://github.com/Balanov/pact-conformance) · [Awesome PACT](https://github.com/Balanov/awesome-pact)
- **Inspect software and machines** · [GHOST](https://github.com/Balanov/ghost-research) · [asbuilt](https://github.com/Balanov/asbuilt) · [Setti](https://github.com/Balanov/setti)
- **Explore research and economics** · [Machine Labor Atlas](https://github.com/Balanov/machine-labor-atlas) · [Protennoia](https://github.com/Balanov/protennoia) · [readiness-probe](https://github.com/Balanov/readiness-probe) · [agent-roi](https://github.com/Balanov/agent-roi)
- **Applications and distribution** · [BAIagent Director](https://github.com/Balanov/baiagent-director) · [BAIagent Free](https://github.com/Balanov/baiagent-free) · [Partner pilots](https://github.com/Balanov/baiagent-distribution) · [Enterprise](https://github.com/Balanov/balanov-pro-enterprise) · [2AOS](https://github.com/Balanov/2aos-core) · [Svoi](https://github.com/Balanov/svoi)
- **Profile and navigation** · [Balanov](https://github.com/Balanov/Balanov)

GitHub snapshot, 2 Jan 2027: **386 stars and 76 forks** across 39 public repositories owned by Balanov, excluding forks of other repositories. Counts are summed per repository, not unique users.

</details>

<details>
<summary><strong>Research &amp; writing</strong> · How I select problems and test assumptions</summary>

I study where AI-assisted code goes and how open-source projects attract attention. In my analysis of 2,400 repositories and 515 hours of GitHub events, early contributor diversity distinguished the groups I compared. That association does not tell us what caused a project to take off.

**Guides in Russian** · [Working with AI agents](https://balanov.pro/ai-agents/) · [Setup](https://balanov.pro/ai-agent-setup/) · [Chat](https://balanov.pro/ai-agent-chat/) · [Multi-agent systems](https://balanov.pro/ai-agent-system/) · [Learning to work with agents](https://balanov.pro/ai-agent-learning/)

</details>

## Articles

- [One Byte Apart: what a coding agent sends when tool output is truncated](https://balanov.hashnode.dev/one-byte-apart-what-a-coding-agent-sends-when-tool-output-is-truncated) · [dev.to](https://dev.to/balanov/one-byte-apart-what-a-coding-agent-sends-when-tool-output-is-truncated-2jk6)
- [GHOST: a local scanner that suggests moving work out of loops](https://balanov.hashnode.dev/ghost-a-local-scanner-that-suggests-moving-work-out-of-loops) · [dev.to](https://dev.to/balanov/ghost-a-local-scanner-that-suggests-moving-work-out-of-loops-ml3)
- [I built a 3.5 MB launcher for Windows Settings: 47 ms instead of 488 ms](https://balanov.hashnode.dev/i-built-a-3-5-mb-launcher-for-windows-settings-47-ms-instead-of-488-ms) · [dev.to](https://dev.to/balanov/i-built-a-35-mb-launcher-for-windows-settings-47-ms-instead-of-488-ms)

---

Founder of [Balanov.PRO](https://balanov.pro/) / BAIagent &nbsp; · &nbsp; [All projects ↗](https://balanov.pro/all/)
