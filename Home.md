# Lean agent

A method for running AI coding agents over a ticket backlog, shipped as a Claude Code plugin. Tickets are shaped for the agent, a cheaper model drafts, scripts run the mechanical checks, a critic reviews what the diff says needs review, and the stronger model only sees what the critic could not close.

On one .NET codebase in September 2026 that took model use from about 66 dollars per change to about 25, at list prices, with no drop in what got caught. Treat the numbers as a shape, not a benchmark. The story behind each rule is in the [README](https://github.com/arnelirobles/lean-agent#readme). This wiki is the reference.

```bash
claude plugin marketplace add arnelirobles/lean-agent
claude plugin install lean-agent@lean-agent
```

## Start here

- [Installation](Installation): install, update, and use the scripts without the plugin.
- [The Loop](The-Loop): every step from idea to merged change, in order.
- [Settings](Settings): every environment variable in one table.

## The method

- [Shaping a Ticket](Shaping-a-Ticket): the seven parts of an agent-ready ticket.
- [Models and the Cascade](Models-and-the-Cascade): which model runs which step, and how to change it.
- [Adversarial Review](Adversarial-Review): the critic, its six questions, hunt and refute.
- [Review Rules](Review-Rules): how the diff decides whether a critic runs.
- [Holdout Check](Holdout-Check): proving a test depends on the code it claims to test.
- [Measuring a Batch](Measuring-a-Batch): cost per change, `lean-stats` and the review log.
- [Retro](Retro): how the method changes, and who approves it.

## Reference

- [Hooks](Hooks): what each hook checks, whether it blocks, and its off switch.
- [Scripts](Scripts): every script in `bin/`, with usage and exit codes.
- [Development](Development): self-tests, versioning, platforms.

## What it does not fix

A backlog with no definition of finished refills faster than it drains. Decide what done means first.
