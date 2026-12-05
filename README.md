# theway-hello-world

A prompt and a workflow for [theway](https://github.com/pixelfactoryio/theway), to check that a workflow of another repository runs on your machine.

The workflow has one step. An agent reads `greeting.txt` of this repository and reports the greeting with a name. It changes no file and runs no command.

## A first run

Lock the repository in a terminal:

```text
theway lock pixelfactoryio/theway-hello-world@v1
```

Run the workflow in Claude Code:

```text
/theway:workflow --workflow pixelfactoryio/theway-hello-world/workflows/hello.yaml@v1
```

The step reports `Hello, world!`. To greet someone else, give a name:

```text
/theway:workflow --workflow pixelfactoryio/theway-hello-world/workflows/hello.yaml@v1 name=Ada
```

## A workflow of your own

A step uses the prompt by its ref:

```yaml
steps:
  - uses: pixelfactoryio/theway-hello-world/prompts/hello.md@v1
    with:
      name: Ada
```

A pointer is a workflow of yours that runs this workflow under its own name, with its own value for `name`:

```yaml
version: theway.workflow/v1beta1
description: Greet the team
uses: pixelfactoryio/theway-hello-world/workflows/hello.yaml@v1
with:
  name: team
```

Saved in your theway home as `workflows/greet-team.yaml`, it runs with `/theway:workflow --workflow greet-team` and reports `Hello, team!`.

## Requirements

theway with the `lock` command, and Claude Code. The prompt needs no runtime and no permission rule.

## Versions

| Tag | Meaning |
|---|---|
| `v1.0.0` | A release. |
| `v1` | The current release of major version 1. It moves with each release. Run `theway lock --update pixelfactoryio/theway-hello-world@v1` to get the new commit. |
