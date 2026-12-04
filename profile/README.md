# Jewell Labs

<p align="center">
  <img src="logo.png" alt="Jewell Labs" width="220">
</p>

Jewell Labs is Tyler Jewell's practice for building software with **agents in the loop**.

The work is fullstack and it moves fast. It stays structured. Design rules and
development rules are part of the build.

[jewell-labs.com](https://jewell-labs.com)

## The principle

Every unit of work is three things: a disposable **OS** (unkernel), an **agent**
(pi, configured by pi-agent) and a **git ref**. The agent has no shell. It reads
and edits the ref, calls the Jewell Labs toolkit over MCP, and ends every step in
a commit, so the branch is the state and any agent can pick it up.

Measured, not claimed. Every extension we add to base pi and unkernel has a table of reasons, each an A/B against a base of plain pi, raw unkernel and a local model, and each backed by a passing eval: **82 claims across 11 extensions**. On base, a shell command, a read of a file outside the work tree, a planted symlink and a credential write all go through; with the guard each is refused. A guest boots, runs and is discarded in 185 ms. Judging never makes an agent wait: agent blocked 0.15 ms + 0.01 ms while 3778 ms of judging ran behind it. The checks are in [evals](https://github.com/jewell-labs/evals) (`node system/run.mjs`).

## How the system is organized

Four repositories do the work, and an evaluation layer proves it:

| Repo | Role |
|------|------|
| **[pi-agent](https://github.com/jewell-labs/pi-agent)** | The agent definition: the shell guard, the decision-hook judging framework, models, and the MCP wiring. Start here. |
| **[mcp](https://github.com/jewell-labs/mcp)** | The toolkit every agent mounts: files, git, skills, guest_exec. |
| **[evals](https://github.com/jewell-labs/evals)** | The frozen core eval set and Jev judge. Verifies that agents behave correctly and that models meet our bar. |
| **[worker](https://github.com/jewell-labs/worker)** | The hosts these agents run on (default: unkernel on the local Apple container). |

## The core idea

An agent reads work, a **judge** grades it, **should_change** decides whether
its target should change, **should_ask** decides whether to ask you first, and
an **action** updates the system — converging to a **proper stop**. One task in,
a bounded set of system improvements out.

See [pi-agent](https://github.com/jewell-labs/pi-agent) for the working loop.
