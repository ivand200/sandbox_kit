# Codex Skill Workflow Kit

Run Docker Sandboxes with the built-in `codex` agent plus this repository's project-scoped Codex skills.

This is a skills-only Docker Sandboxes mixin kit. It does not build a custom Codex image, replace the Codex CLI, install tools, run startup commands, inject credentials, configure network policy, or write project instructions into your workspace.

## What You Get

```text
Docker Sandboxes
  -> built-in codex agent
    -> this mixin kit
      -> files/workspace/.agents/skills/
        -> grill-me
        -> to-prd
        -> prd-to-plan
        -> architecture-principles
        -> glossary/LANGUAGE.md
```

The kit injects reusable workflow skills into the sandbox workspace so Codex can discover them as repo-scoped skills.

## Status

Docker Sandboxes kits are Early Access. The kit file format, CLI commands, and behavior for creating, loading, and managing kits may change as Docker evolves the feature.

This repository currently contains:

- `spec.yaml` with `schemaVersion: "1"` and `kind: mixin`
- project-scoped Codex skills under `files/workspace/.agents/skills/`
- user-facing run instructions
- maintainer validation notes

## Prerequisites

- Docker Sandboxes `sbx` installed.
- Docker Sandboxes authenticated with `sbx login`.
- Codex authentication configured through Docker Sandboxes.
- A supported Docker Sandboxes Early Access host and OS.

Use Docker's current setup guide as the source of truth for install and platform details: <https://docs.docker.com/ai/sandboxes/get-started/>.

## Codex Authentication

Codex in Docker Sandboxes supports OpenAI API key auth and OAuth.

For API key auth:

```sh
sbx secret set -g openai
```

For OAuth:

```sh
sbx secret set -g openai --oauth
```

Docker Sandboxes handles these credentials through its host-side secret flow. This kit does not add credential sources, read credential files, or place secrets in the workspace.

## Quick Start

Run from the directory you want Codex to work in:

```sh
sbx run codex --kit "git+https://github.com/ivand200/sandbox_kit.git"
```

The workspace path is omitted intentionally, so Docker Sandboxes uses the current directory.

For an existing project:

```sh
cd ~/src/my-project
sbx run codex --kit "git+https://github.com/ivand200/sandbox_kit.git"
```

For an empty workspace:

```sh
mkdir my-new-idea
cd my-new-idea
sbx run codex --kit "git+https://github.com/ivand200/sandbox_kit.git"
```

To give the sandbox an explicit name:

```sh
sbx run codex --name my-project-codex --kit "git+https://github.com/ivand200/sandbox_kit.git"
```

Pass one-off Codex CLI options after `--`:

```sh
sbx run codex --kit "git+https://github.com/ivand200/sandbox_kit.git" -- <codex-options>
```

## Existing Sandboxes

The `--kit` flag is applied when Docker Sandboxes creates a sandbox. If you reconnect to an existing sandbox, a newly added `--kit` flag may not change that already-created environment.

Use a new sandbox name, recreate the sandbox, or add this kit to an existing sandbox:

```sh
sbx kit add <sandbox-name> "git+https://github.com/ivand200/sandbox_kit.git"
```

## How To Use The Skills

After Codex starts, run `/skills` or type `$` in the Codex prompt to see available skills.

Typical workflow:

```text
$grill-me Help me stress-test this product idea: ...
```

Use this first when the idea is still fuzzy. Codex should interview you before implementation.

```text
$to-prd Turn this conversation into a PRD.
```

Use this once the idea is clear enough to write down. The skill is designed to save a PRD under `prd/`.

```text
$prd-to-plan Use prd/my-feature.md and create an implementation plan.
```

Use this after a PRD exists. The skill is designed to save a phased plan under `plans/`.

Then ask Codex to implement a specific phase:

```text
Implement Phase 1 from plans/my-feature.md.
```

```text
$architecture-principles Review this design for module depth and interface clarity: ...
```

Use this when designing, implementing, or reviewing architecture tradeoffs. The bundled `glossary/LANGUAGE.md` keeps the skill's module/interface vocabulary consistent.

## Prompting Best Practices

Codex works best with a clear task boundary. A good prompt includes:

- Goal: what you want to build, change, or decide.
- Context: relevant files, docs, errors, constraints, or prior decisions.
- Constraints: architecture, style, safety, scope, or "do not" rules.
- Done when: tests, validation, docs, or behavior that must be true at the end.

For implementation tasks, ask Codex to run the relevant checks and summarize what changed. For ambiguous work, start with `$grill-me` or ask Codex to plan before editing.

## Important Sandbox Notes

Docker Sandboxes does not automatically pick up user-level Codex configuration from the host, such as `~/.codex`. Project-level files inside the workspace are available inside the sandbox.

This kit intentionally injects skills under `.agents/skills/` and does not inject `AGENTS.md`. If your project already has an `AGENTS.md`, Codex can use it normally as project guidance. This repository's root `AGENTS.md` is only for contributors maintaining the kit.

## Runtime Boundary

V1 runtime value comes from injected skills only. The static workspace payload is limited to `files/workspace/.agents/skills/`.

The V1 kit spec intentionally has no:

- custom agent image or entrypoint
- install commands
- startup commands
- custom environment variables
- credential source configuration
- network allow or deny rules
- helper tools or background services
- templates
- project auto-detection behavior
- injected `AGENTS.md`

## Bundled Skills

- `grill-me`: stress-test and clarify a rough plan through focused questions.
- `to-prd`: synthesize the current conversation into a PRD saved under `prd/`.
- `prd-to-plan`: turn a PRD into phased tracer-bullet implementation work under `plans/`.
- `architecture-principles`: apply module/interface architecture principles during design, implementation, and review.

The `glossary/LANGUAGE.md` file is bundled as shared vocabulary used by `architecture-principles`; it is not a standalone skill.

After the initial import, the copies in this repository are the maintained source for bundled skill updates.

## Version Pinning

The unpinned GitHub reference is the default V1 path while the kit is changing quickly:

```sh
sbx run codex --kit "git+https://github.com/ivand200/sandbox_kit.git"
```

Once releases matter, future runs can pin a tag, branch, or commit:

```sh
sbx run codex --kit "git+https://github.com/ivand200/sandbox_kit.git#ref=v1.0.0"
```

## Local Kit Development

Run this repository as a local kit:

```sh
sbx run codex --kit .
```

Validate the kit:

```sh
sbx kit validate .
```

See `MAINTAINERS.md` for the source-of-truth rule for bundled skill updates, validation checklist, future skill layout, and later release-tag path.

## Manual Validation Checklist

If `sbx kit validate` is unavailable, manually check that:

- `spec.yaml` exists at the repository root.
- `schemaVersion` is `"1"`.
- `kind` is `mixin`.
- `name` is lowercase, alphanumeric, and hyphenated.
- bundled skills live under `files/workspace/.agents/skills/`.
- each bundled skill has a `SKILL.md` with `name` and `description`.
- no `AGENTS.md` exists under `files/workspace/`.
- there is no `agent:` block.
- there are no install or startup commands.
- there are no custom environment variables, credential sources, network rules, helper tools, background services, templates, or auto-detection behavior.

## Troubleshooting

If Codex does not show the skills, confirm you created a fresh sandbox with `--kit`, used `sbx kit add` for an existing sandbox, and launched Codex from the intended workspace.

If Codex authentication fails, rerun `sbx secret set -g openai` or `sbx secret set -g openai --oauth`, then start a new sandbox session.

If project guidance seems missing, remember that host-level `~/.codex` configuration is not copied into Docker Sandboxes. Put project guidance in the workspace, or keep reusable workflows in `.agents/skills/`.

## References

- Docker Sandboxes get started: <https://docs.docker.com/ai/sandboxes/get-started/>
- Docker Sandboxes Codex agent: <https://docs.docker.com/ai/sandboxes/agents/codex/>
- Docker Sandboxes kits: <https://docs.docker.com/ai/sandboxes/customize/kits/>
- Docker Sandboxes `sbx secret set`: <https://docs.docker.com/reference/cli/sbx/secret/set/>
- Codex manual: <https://developers.openai.com/codex/codex-manual.md>
