# Codex Skill Workflow Kit

This repository is a Docker Sandboxes mixin kit for the built-in Codex agent. It is intended to be loaded with `sbx run codex --kit` from an existing project directory or an empty directory.

V1 is intentionally small. The kit injects project-scoped Codex skills, and it does not define a custom agent image, entrypoint, project template, install step, startup step, credential source, environment variable, or network policy.

## Status

Docker Sandboxes kits are Early Access. The kit file format, CLI commands, and loading behavior may change as Docker evolves the feature.

Phase 2 contains the minimal mixin kit skeleton plus bundled project-scoped skills:

- `spec.yaml` with `schemaVersion: "1"` and `kind: mixin`
- package metadata for a Codex skill workflow kit
- bundled skills under `files/workspace/.agents/skills/`
- no runtime behavior beyond making these project-scoped skills available as a mixin

## Bundled Skills

These skills are injected into the sandbox workspace where Codex can discover project-scoped skills:

- `grill-me`: stress-test and clarify a rough plan through focused questions
- `to-prd`: synthesize the current conversation into a PRD saved under `prd/`
- `prd-to-plan`: turn a PRD into phased tracer-bullet implementation work under `plans/`

After the initial import, the copies in this repository are the maintained source for bundled skill updates.

## Usage

Run from the directory you want Codex to work in:

```sh
sbx run codex --kit "git+https://github.com/ivand200/sandbox_kit.git"
```

The unpinned GitHub reference is the default V1 path while the kit is changing quickly. Later releases can use a pinned ref:

```sh
sbx run codex --kit "git+https://github.com/ivand200/sandbox_kit.git#ref=v1.0.0"
```

For local development of this kit:

```sh
sbx run codex --kit .
```

## Validation

Use Docker Sandboxes tooling when available:

```sh
sbx kit validate .
```

If `sbx kit validate` is unavailable in the installed Docker Sandboxes version, manually check that:

- `spec.yaml` exists at the repository root.
- `schemaVersion` is `"1"`.
- `kind` is `mixin`.
- `name` is lowercase, alphanumeric, and hyphenated.
- bundled skills live under `files/workspace/.agents/skills/`.
- each bundled skill has a `SKILL.md` with `name` and `description`.
- there is no `agent:` block.
- there are no `commands`, `credentials`, `env`, `network`, or template definitions.

## V1 Direction

The current slice injects skills only. Later V1 work will tighten the runtime boundary and expand user-facing validation and usage notes without adding install commands, startup commands, credentials, network policy, templates, or a custom Codex runtime.
