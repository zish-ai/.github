<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-trace-z-dark.svg">
    <img alt="Zish-AI" src="assets/logo-trace-z-light.svg" width="72" height="72">
  </picture>
</p>

<h1 align="center">Zish-AI</h1>

<p align="center">Open-source tools for building and running AI systems.</p>

---

Zish-AI is an open-source initiative by Zish — a home for projects around AI.
The focus is the practical, production-facing side of building with AI: the
tooling and infrastructure that real systems need. The set of projects will
grow over time; what holds them together is a bias toward things that are meant
to be run, not just demoed.

## AgentPlane

The current project.

**AgentPlane treats agent execution as infrastructure, not a prompt loop.**

Most frameworks help you assemble an agent. AgentPlane is concerned with what
happens once it runs: who may run it, which tools and files it may reach, which
actions require human approval, what happened during a run, and how to recover
when something fails.

Every execution is recorded as a `Run`; every meaningful step enters a `Trace`;
when an agent attempts a high-risk action, the runtime can pause it at an
approval gate, wait for a human, and resume from where it left off.

**First milestone** — the minimal closed loop: create an agent, start a run,
call a tool, hit a policy check, pause for approval, resume, and read the full
trace.

## Status

Early development. Scope and APIs are still moving.
