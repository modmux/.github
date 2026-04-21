# Modmux

Modmux is a local gateway between coding agents and GitHub Copilot. It gives
supported clients one local interface, stays on localhost, and keeps
configuration reversible.

Website: https://modmux.dev/

## Why teams use it

- One local endpoint for supported coding agents
- Anthropic-compatible and OpenAI-compatible APIs
- Claude Code, Cline, and Codex support
- Reversible agent configuration with `modmux unconfigure`
- GitHub Copilot quota tracking
- Health, usage, and model discovery endpoints

## Start here

- [Install Modmux](https://github.com/modmux/modmux#install)
- [Quick start](https://github.com/modmux/modmux#quick-start)
- [Getting started guide](https://github.com/modmux/modmux/blob/main/docs/getting-started.md)
- [API reference](https://github.com/modmux/modmux/blob/main/docs/api/README.md)
- [Troubleshooting](https://github.com/modmux/modmux/blob/main/docs/troubleshooting.md)

## Core ideas

- Local-first: binds to `127.0.0.1`
- Minimal: one interface for multiple supported clients
- Predictable: built for repeatable local workflows
- Reversible: agent config changes can be undone cleanly

## Repository

- [`modmux/modmux`](https://github.com/modmux/modmux) - CLI, gateway, providers, and docs

## Contributing

Modmux is developed in the open. Start with the main repository:

- [Contributing guide](https://github.com/modmux/modmux/blob/main/CONTRIBUTING.md)
- [Issues](https://github.com/modmux/modmux/issues)

## Development

```bash
deno task quality
```

The main repo has the CLI, gateway, and contributor docs.

## Links

- Website: https://modmux.dev/
- Repository: https://github.com/modmux/modmux
- Releases: https://github.com/modmux/modmux/releases
