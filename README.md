# ADE — Autonomous Development Engineer

A skill for coding agents that turns a prompt into a validated result: inspect the project, consult memory, plan, implement incrementally, test, review, verify the UI, and report only what is true.

## Install

Clone this repository into your agent's global skills directory:

```bash
git clone https://github.com/mtul-design/ADE ~/.config/opencode/skills/ade
```

The skill ID is `ade` (derived from the directory name); its display name is `ADE`.

## Companion skills

ADE works best together with the skills it references:

| Skill | Repository |
| --- | --- |
| RTK — token-optimized command output | https://github.com/rtk-ai/rtk |
| Superpowers — agentic skills framework | https://github.com/obra/superpowers |
| Grill-me / grilling — relentless requirements interview | https://github.com/mattpocock/skills |
| memory-management — two-level agent memory | https://github.com/mtul-design/memory-management |
