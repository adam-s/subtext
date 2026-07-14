# Claude Code plugin conventions — quick reference

Distilled from Anthropic's official Claude Code docs. **Authoritative source is
the official docs**; this file exists so we don't reinvent formats. Re-research
if formats change.

- Plugins: https://code.claude.com/docs/en/plugins
- Skills: https://code.claude.com/docs/en/skills
- Sub-agents: https://code.claude.com/docs/en/sub-agents
- Hooks: https://code.claude.com/docs/en/hooks

---

## Plugin anatomy

A plugin is a directory with a manifest and one or more capability directories.
This repo **is** the plugin — its root is the plugin root.

```
subtext/                       # plugin root
├── .claude-plugin/
│   └── plugin.json            # manifest — the ONLY thing in this dir
├── skills/                    # shipped skills, one folder each
│   └── <name>/SKILL.md
├── agents/                    # shipped sub-agents, one .md each
│   └── <name>.md
├── hooks/                     # optional; hooks/hooks.json (NOT used in v1)
└── commands/                  # optional slash commands (NOT used)
```

**Hard rule:** `.claude-plugin/` contains only `plugin.json`. Everything else
(`skills/`, `agents/`, `hooks/`) sits at plugin root.

**Manifest** (`.claude-plugin/plugin.json`): required `name` (kebab-case);
optional `version`, `description`, `author`, `license`, `homepage`,
`repository`, and path overrides (`skills`, `agents`, `hooks`) if the defaults
don't fit. We use the defaults.

**Install / distribute:** `/plugin install <url>`; local dev with
`claude --plugin-dir .`. Skills surface namespaced as `/<plugin>:<skill>`, e.g.
`/subtext:review`.

---

## Skills — `skills/<name>/SKILL.md`

Required frontmatter: `name`, `description`. Everything else optional.

```markdown
---
name: review
description: What it does + when to use it. Keyword-matched for auto-discovery —
  front-load the trigger phrases ("check this email", "how will this read",
  "review the wording/tone").
allowed-tools: Read, Edit, Task            # pre-approve tools this skill uses
disable-model-invocation: false            # true = user-invoked only, no auto-trigger
user-invocable: true                       # false = hidden from slash menu
model: opus                                # override session model (optional)
effort: high                               # low | medium | high | xhigh | max
---

# Skill body — the instructions Claude follows.
```

Keep SKILL.md focused (~500 lines max). Bundle long supporting material
alongside (`reference.md`) or in a shared reference dir and link it.

**Skill-as-prompt-template pattern** (what we use): the SKILL.md body is a
procedure Claude follows directly, including fanning work out to a sub-agent via
the `Task`/`Agent` tool. No external runtime scripts.

---

## Sub-agents — `agents/<name>.md`

```markdown
---
name: misread-verifier
description: When to invoke this agent — the main skill calls it to refute findings.
tools: Read                                # whitelist; read-only judge = Read only
model: opus
---

System prompt / instructions for the sub-agent.
```

**Plugin agents do NOT support** `hooks`, `mcpServers`, or `permissionMode`
(security restriction). Stick to `name`, `description`, `tools`, `model`.

The main skill invokes the agent through the `Task` tool (fan out one call per
finding for parallel verification).

---

## What this repo deliberately does NOT use (v1)

| Artifact | Status | Why |
|---|---|---|
| `hooks/hooks.json` | not used | No interception layer exists — no hook can rewrite Claude's response before the user sees it. Review-and-revise via hook feedback burns tokens on every edit. Deferred to an opt-in Phase 4; see `docs/plan.md`. |
| `.claude/settings.json` | not used | No committed permissions/env need yet. |
| `commands/` | not used | The product surface is skills, not slash commands. |
| `.agents/skills/` | not used yet | For *developing* this repo (self-improve, red-team), separate from the shipped `skills/`. Add only when a recurring procedure earns one. |

## Interaction reality (verified)

There is no way for a plugin to intercept and transform Claude's outgoing
response text. The only invocation patterns are: explicit (`/subtext:review`),
model auto-invocation (driven by the skill `description`), and — later, opt-in —
hook-driven review-and-revise loops that feed findings back through the model
via `additionalContext` (PostToolUse) or block-with-reason (Stop). All are loops
through the model, not text substitution.

## Marketplace & distribution

A **marketplace** is what `/plugin marketplace add <owner/repo>` reads to
discover installable plugins. It is a separate manifest from `plugin.json`.

Manifest path: `.claude-plugin/marketplace.json` (repo root, beside
`plugin.json`). Minimum valid shape for a single plugin that lives at the repo
root:

```json
{
  "name": "subtext",
  "owner": { "name": "Adam S" },
  "description": "One line — clears a validator warning.",
  "plugins": [
    { "name": "subtext", "source": "./", "description": "..." }
  ]
}
```

- **`source: "./"`** means "the plugin is this same repo, at its root." Paths
  resolve relative to the marketplace root (the repo root), not `.claude-plugin/`.
- **Relative-path sources only work when the marketplace is added via git**
  (`owner/repo`, a GitLab path, or a git URL). If someone adds it by pointing
  Claude Code at a raw `marketplace.json` URL, `"./"` silently fails to resolve.
  This is the top distribution gotcha — distribute via the git repo, not a raw
  file URL.
- **Marketplace source and plugin source are independent.** A catalog repo can
  list plugins that live in other repos, each pinned to its own branch/commit.
  We don't need that here (one repo, one plugin), but it's why the two manifests
  are separate.
- **Reserved marketplace names** (`claude-code-marketplace`, `anthropic-plugins`,
  and similar) are blocked. `subtext` is fine.

**Install flow for users:**

```
/plugin marketplace add adam-s/subtext
/plugin install subtext@subtext        # <plugin-name>@<marketplace-name>
/reload-plugins
```

`subtext@subtext` reads as plugin `subtext` from marketplace `subtext` — both are
named the same here, which is allowed and common for a single-plugin repo.

**Versioning.** The version in `plugin.json` is authoritative; if
`marketplace.json` also carries one, `plugin.json` wins. Keep the version in one
place (`plugin.json`), and to release: bump it by semver (patch/minor for fixes
and additive changes, major for renamed skills/commands or changed behavior),
note the change, and tag the git commit to match so users can pin a version.
Forgetting to bump means installed users won't see an update.

**Validate before pushing:** `claude plugin validate .` from the repo root checks
both manifests and reports errors and warnings. Run it after any manifest edit.

## When to update this file

A format doesn't behave as documented here; Anthropic ships or deprecates an
artifact type; this repo adopts a pattern worth recording. If in doubt, re-fetch
the docs URLs above.
