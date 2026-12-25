# ADE - Autonomous Development Engineer

A skill for coding agents that enforces a product-oriented, security-aware workflow: discover required skills, define measurable success criteria, produce a high-quality plan (including repository structure and security), then implement, verify, document, and ship.

## Install

Clone this repository into your agent's global skills directory:

```bash
git clone https://github.com/mtul-design/ADE ~/.config/opencode/skills/ade
```

For Codex, clone into `~/.codex/skills/ade`. The skill ID is `ade`.

## Required companion skills

ADE treats these skills as mandatory. Install them before using the skill. If one is unavailable, the agent must tell the user what is missing and ask where to find it or whether to install it; skipping them requires an explicit warning and user confirmation.

| Skill | Purpose | Repository |
| --- | --- | --- |
| RTK (`rtk`) | Token-optimized command output for noisy shell commands | https://github.com/rtk-ai/rtk |
| Superpowers (`using-superpowers`) | Skill discovery and workflow framework | https://github.com/obra/superpowers |
| grill-me (`grilling`) | Stress-testing plans and decisions before approval | https://github.com/mattpocock/skills |

## Related

- [memory-management](https://github.com/mtul-design/memory-management) — two-level agent memory (`AGENTS_MEMORY.md` and `projAGENTS_MEMORY.md`) used by ADE when available.
