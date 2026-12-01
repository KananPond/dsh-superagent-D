# dsh-superagent

> **Research prototype for reference only, not an official DeepSeek product.** This code grew out of our team's day-to-day development work, with much of the engineering done by coding agents. Treat it as research code, not production-ready software. It may still contain bugs, and its coding style and engineering practices may be inconsistent. Review and adapt it before using it in your own environment.
>
> We have adapted it for publication, so it is not identical to our internal version or the implementation described in *Exploring Super-agent Design: Towards a More Autonomous Agent System*. Some designs discussed in the article are directions for future development and are not implemented in this prototype.

dsh-superagent is a proactive coding agent for one GitHub repository, packaged as a bundle for [DeepSeek Harness](https://www.deepseek.com/en/harness/). It listens to GitHub and, optionally, Feishu. When someone allowed asks the agent for work, it opens a work item, works on it in its own agent session and directory, and answers in the original conversation, for example with a pull request. A web panel shows what needs a person.

It is also a way of working with an agent: **take as little human attention as possible, and give as much value as possible.** An agent that can act for a whole team can also waste a whole team's attention, so it acts only when asked or when a rule the team wrote allows it, and speaks only when someone must act or can use a result. [docs/000-philosophy.md](docs/000-philosophy.md) explains the principle and what it asks of the operator.

## Desktop bundle port

This copy runs as a bundle inside the DeepSeek Harness desktop app. What it does now:

- It targets DSH **0.2.2-rc.5** (the current `next` release) with cordis 4.1.0 and schemastery 3.19.0, and follows the APIs that release changed: the loopback check of the host Web server, the Executor transcript read from session persistence, and the panel's read-only hint from the form snapshot's `writable`.
- `stateDir` is optional, because a desktop installation has nowhere to ask for a path. It defaults to `<DSH home>/state/superagent`; the bundle patch, `docs/006-deployment.md` and `examples/profile.cordis.patch.yml` say so.
- `icon.svg` is published both through the top-level `icon` field and as `dsh-superagent/icon`, the icon the desktop app shows for the bundle.
- The worker command shims in `<stateDir>/worker-bin` are `sh` scripts on POSIX and batch files on Windows, so workers that call `gh` or `lark-cli` through them work on both. The Agent presets already choose the PowerShell sandbox on Windows (`cordis.patch.yml`).
- `scripts/dsh-superagent` runs on POSIX through `sh`, `tmux` and `ps`, and on Windows through PowerShell's CIM process list and a hidden console. `stop` asks the service to shut down with SIGINT or Ctrl+Break and never force-kills it.

[docs/009-desktop-plugin-protocol.md](docs/009-desktop-plugin-protocol.md) records the protocol a bundle and its client half must satisfy on Windows, and checks this package against it item by item.

Windows notes: graceful `stop` needs the service to have been started by `scripts/dsh-superagent`, because the script signals the console it created. A service started elsewhere can be checked with `status` and stopped where it runs. The Windows branches are covered where a POSIX host can check them — the batch shim text and the command-line parsing have tests — but `pnpm check` has not been run on a Windows host.

## Setup

Setup has many steps, so an agent does it with you. Ask your coding agent:

> Read SETUP.md in this repository and set up dsh-superagent with me.

It asks one short question at a time, shows the full plan once, and then installs and configures everything. [SETUP.md](SETUP.md) is what it follows.

## Documentation

Read the numbered documents in order; each builds only on the ones before it.

- [000 Philosophy](docs/000-philosophy.md)
- [001 Domain model](docs/001-domain.md)
- [002 Authorization](docs/002-authorization.md)
- [003 Execution](docs/003-execution.md)
- [004 Prompts](docs/004-prompts.md)
- [005 Panel](docs/005-panel.md)
- [006 Deployment](docs/006-deployment.md): manual setup, configuration, upgrades and troubleshooting
- [007 Architecture](docs/007-architecture.md)
- [008 Cookbook](docs/008-cookbook.md): adding a Source
- [009 Desktop plugin protocol](docs/009-desktop-plugin-protocol.md): what a bundle and its client half must declare to load in the Windows desktop app, and where this package stands

## Development

`pnpm check` runs the typecheck, the tests and the build. The suite runs on a POSIX host; run it on Windows before depending on the Windows branches there.

## License

[MIT](LICENSE)
