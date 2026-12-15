# ADE — Autonomous Development Engineer

A skill for coding agents that scales documentation, testing, and handoff to the task. Small fixes can proceed once the goal and checks are clear. Larger changes benefit from a short written plan and a progress record. Forks can update upstream tests when the agreed behavior changes, while preserving coverage for the supported contract.

## Install

Clone this repository into your agent's global skills directory:

```bash
git clone https://github.com/mtul-design/ADE ~/.config/opencode/skills/ade
```

For Codex, clone into `~/.codex/skills/ade`. The skill ID is `ade`.

## Optional companion skills

Use these skills when they help with the task.

| Skill | Repository |
| --- | --- |
| RTK — token-optimized command output | https://github.com/rtk-ai/rtk |
| Superpowers — agentic skills framework | https://github.com/obra/superpowers |
| Grill-me / grilling — requirements clarification | https://github.com/mattpocock/skills |
| memory-management — two-level agent memory | https://github.com/mtul-design/memory-management |
