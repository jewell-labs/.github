# Jewell Labs

<p align="center">
  <img src="logo.png" alt="Jewell Labs" width="220">
</p>

Jewell Labs is Tyler Jewell's practice for building software with **agents in the loop**.

The work is fullstack and it moves fast. It stays structured. Design rules and
development rules are part of the build.

[jewell-labs.com](https://jewell-labs.com)

## The principle

Start from a baseline and measure everything against it. The baseline is **base pi,
connected to a local LLM and to decision models, using only what pi ships**: no
extension, no package, no MCP server. Anything we add on top has to show what it adds
over that, in numbers, or it does not ship.

## How the system is organized

| Repo | Role |
|------|------|
| **[pi-agent](https://github.com/jewell-labs/pi-agent)** | The baseline agent: pi's settings and the script that connects it to the router. Start here. |
| **[evals](https://github.com/jewell-labs/evals)** | The baseline eval: the one check that the baseline agent can take a prompt, use the LLM and pi's built-in decision support, and do the basics. Its stored results are what extensions are compared against. |
| **[worker](https://github.com/jewell-labs/worker)** | The hosts agents run on (default: unkernel on the local Apple container). |

The earlier layers we built (a shell guard, background decision hooks, a model failover,
an MCP toolkit, an 85-claim system eval) are preserved at the tag
`pre-baseline-2026-12-04`. Each can return by being measured against the baseline.
