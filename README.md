# Barber `jin_mitty`

Men’s hair director in Seoul by day. Building reliable AI agent infrastructure & debugging AMD Hackintosh kernels by night.

### [Why does a 500 ms timeout convert to 116 ms on Ryzen?](https://github.com/kwj8677/opencore-amd-timer-fix)

A 2022 audio workaround led me to a 4.295× difference in OpenCore’s timer math. Trace it through Apple’s XNU source and reproduce the calculation in 30 seconds with Python. One Tahoe machine booted with the candidate patch. I’m looking for independent results from other Ryzen systems.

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
| [agent-screen-router] | JavaScript | Checks observation hashes for stale targets and requires single-use approval for risky actions. v1.1.0 adds macOS Accessibility (AX) modes and a reference worker. |
| [android-mcp-agent] | Kotlin | Android MCP core for JVM 17 with an outbound-only tunnel client, a bounded worker queue, JSON-RPC dispatch and simulated tools. |
| [agent-sms-bridge] | JavaScript | A file-backed SMS draft queue with signed mobile previews, an HTTP API and a CLI. |

## Low-Level / AMD Hackintosh

| Repository | Language | What it covers |
| --- | --- | --- |
| [opencore-amd-timer-fix] | Python / C | Reproduce the AMD timer discrepancy, inspect the two-line patch and compare DEBUG logs. |
| [amd-xhci-s3-pme-fix] | Python | Four OpenCore find/replace entries set `0x10003` in `AppleUSBXHCIPCI` to stop XHC1 PCI PME early wake from S3. Includes config tools, a log verifier and test metadata from one Ryzen laptop and OS build. |
| [macos-ac-sleep-bt-guard] | Shell / C | A macOS daemon keeps the machine awake on AC with `caffeinate` and restores sleep on battery. The Bluetooth guard runs only on battery. No personal settings are hard-coded. |
| [amd-vega-tahoe-stability] | Python | Ryzen Vega iGPU stability on macOS Tahoe 26.x, with NootedRed benchmarks, OpenCore 1.0.8 timer analysis and a 14 GB `mmap` stress toolkit. |
| [amd-fch-hackintosh-watchdog] | PowerShell | A one-shot AMD FCH hardware watchdog for automatic recovery into Windows during OpenCore experiments. |

---

These 14 projects are open source. [android-mcp-agent] uses Apache-2.0 and the other 13 use MIT. Issues and pull requests welcome.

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

[opencore-amd-timer-fix]: https://github.com/kwj8677/opencore-amd-timer-fix
[amd-xhci-s3-pme-fix]: https://github.com/kwj8677/amd-xhci-s3-pme-fix
[macos-ac-sleep-bt-guard]: https://github.com/kwj8677/macos-ac-sleep-bt-guard
