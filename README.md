# claude-skills

Siam's Claude Code skills, packaged as a plugin marketplace.

## Install

```
/plugin marketplace add EhsanulHaqueSiam/claude-skills
/plugin install harness@siam    # loop-engineer harness (10 skills, Hetzner port)
/plugin install siam-skills@siam      # hand-picked personal skills
```

## harness

All 10 skills from [AI-Builder-Club/skills](https://github.com/AI-Builder-Club/skills)
(MIT), with the crabbox ecosystem ported from Daytona snapshots to a persistent
static-SSH VPS. Pipeline order:

```
setup-codebase-harness         master skill — orchestrates the rest
  1. dev-local-setup           one-command local stack (everything depends on it)
  2. e2e-setup                 e2e gate, runs against that stack
  3. verifier-setup            generates the repo's /verify loop (local or box)
  4. crabbox-setup             only for CONCURRENT loops — per-agent stack on the box
  5. new-loop                  recurring workstreams that ship via /verify
```

Standalone (no pipeline): agent-context-audit, open-agent-teams, visual-flow-gif,
seo-growth.

**Bring your own VPS** — no box is baked in. On first use, `crabbox-setup` asks
for your VPS IP and GitHub username, then sets everything up automatically and
idempotently: installs the crabbox CLI locally, preps the box via its
`host-prep.sh` (dedicated no-sudo runner user, SSH keys imported from your
GitHub, rootless docker, Chrome, node/pnpm, playwright-cli), writes your
`~/.ssh/config` alias and `~/.config/crabbox/config.yaml`, and verifies
end-to-end. Root access on the box is needed once, for the prep. Re-running is
always safe — it only creates what's missing.

`open-agent-teams` needs tmux; `visual-flow-gif` installs Pillow on first use.

## siam-skills

Hand-picked: **html-communication** (publish HTML pages for humans to view),
**babysit-pr** (monitor a PR: bots, CI, reviews), **file-pr**, **file-upload**,
**dogfood**, **gpt-taste** (runs only when you name it). See
`plugins/siam-skills/skills/*/SKILL.md` for each trigger.

`file-upload` needs your own host: set `FILE_HOST_URL` and `FILE_HOST_TOKEN`.

`file-pr`, `babysit-pr` and `gpt-taste` are adapted from
[t3dotgg/tstack](https://github.com/t3dotgg/tstack) and
[Leonxlnx/taste-skill-classics](https://github.com/Leonxlnx/taste-skill-classics) (both MIT).
