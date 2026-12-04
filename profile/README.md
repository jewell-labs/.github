# Jewell Labs

<p align="center">
  <img src="logo.png" alt="Jewell Labs" width="220">
</p>

Jewell Labs is Tyler Jewell's practice for building software with **agents in the loop**.

The work is fullstack and it moves fast. It stays structured. Design rules and
development rules are part of the build.

[jewell-labs.com](https://jewell-labs.com)

## How the system is organized

Three active repositories, plus an evaluation layer, working as one loop:

| Repo | Role |
|------|------|
| **[pi-agent](https://github.com/jewell-labs/pi-agent)** | The Pi agent configuration — extensions, skills, MCP, models, and the decision-hook judging framework. Start here. |
| **[evals](https://github.com/jewell-labs/evals)** | The frozen core eval set and Jev judge. Verifies that agents behave correctly and that models meet our bar. |
| **[worker](https://github.com/jewell-labs/worker)** | The hosts these agents run on (default: unkernel on the local Apple container). |

## The core idea

An agent reads work, a **judge** grades it, **should_change** decides whether
its target should change, **should_ask** decides whether to ask you first, and
an **action** updates the system — converging to a **proper stop**. One task in,
a bounded set of system improvements out.

See [pi-agent](https://github.com/jewell-labs/pi-agent) for the working loop.
