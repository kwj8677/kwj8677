# Barber `jin_mitty`

Mens' hair director in Seoul by day. Building reliable AI agent infrastructure & debugging AMD Hackintosh kernels by night.

No extra messenger app. No bloated web dashboard.  
One small VM as the brain, with thin hands attached to the devices and apps you already use.

[Operations and recovery](#operations-and-recovery) · [Review and completion](#review-and-completion) · [Tools and external actions](#tools-and-external-actions) · [AMD Hackintosh](#low-level--amd-hackintosh)

## AI Agent Infrastructure

### Operations and recovery

| Repository | Language | What it covers |
| --- | --- | --- |
| [agent-ops-fieldnotes] | JavaScript | 20 field notes on failures in a self-hosted multi-agent system, from diagnosis and root cause to fixes and prevention. |
| [agent-supervisor] | Python | Layered probes distinguish a running process from a ready service. Repair attempts are bounded, with atomic checkpoints for resuming work. |
| [agent-memory-ledger] | Python | A local SQLite event ledger with DLP redaction, idempotent event IDs and FTS5 trigram search for Korean. |

### Review and completion

| Repository | Language | What it covers |
| --- | --- | --- |
| [agent-pr-loop] | JavaScript | Ties reviews to the PR head commit, limits repair attempts and checks the head again at squash merge. |
| [agent-completion-gate] | JavaScript | Blocks completion until test results and artifacts match the revision on disk. |

### Tools and external actions

| Repository | Language | What it covers |
| --- | --- | --- |
| [agent-effect-receipts] | JavaScript | Claims a key before an external action, blocks local replays after a crash and checks the outcome at the source. |
| [agent-screen-router] | JavaScript | Checks observation hashes for stale targets and requires single-use approval for risky actions. Simulation only in v1.0.0. |
| [android-mcp-agent] | Kotlin | Android MCP core for JVM 17 with an outbound-only tunnel client, a bounded worker queue, JSON-RPC dispatch and simulated tools. |
| [agent-sms-bridge] | JavaScript | A file-backed SMS draft queue with signed mobile previews, an HTTP API and a CLI. |

## Low-Level / AMD Hackintosh

| Repository | Language | What it covers |
| --- | --- | --- |
| [amd-vega-tahoe-stability] | Python | Ryzen Vega iGPU stability on macOS Tahoe 26.x, with NootedRed benchmarks, OpenCore 1.0.8 timer analysis and a 14 GB `mmap` stress toolkit. |
| [amd-fch-hackintosh-watchdog] | PowerShell | A one-shot AMD FCH hardware watchdog for automatic recovery into Windows during OpenCore experiments. |

---

All 11 projects are open source and have a v1.0.0 release. [android-mcp-agent] is licensed under Apache-2.0 and the other 10 under MIT. Issues and pull requests welcome.

[agent-ops-fieldnotes]: https://github.com/kwj8677/agent-ops-fieldnotes
[agent-memory-ledger]: https://github.com/kwj8677/agent-memory-ledger
[agent-pr-loop]: https://github.com/kwj8677/agent-pr-loop
[agent-supervisor]: https://github.com/kwj8677/agent-supervisor
[agent-screen-router]: https://github.com/kwj8677/agent-screen-router
[agent-completion-gate]: https://github.com/kwj8677/agent-completion-gate
[android-mcp-agent]: https://github.com/kwj8677/android-mcp-agent
[agent-effect-receipts]: https://github.com/kwj8677/agent-effect-receipts
[agent-sms-bridge]: https://github.com/kwj8677/agent-sms-bridge
[amd-vega-tahoe-stability]: https://github.com/kwj8677/amd-vega-tahoe-stability
[amd-fch-hackintosh-watchdog]: https://github.com/kwj8677/amd-fch-hackintosh-watchdog
