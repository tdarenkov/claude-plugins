# tdarenkov's Claude Code plugins

My focus is on making AI tools more frictionless and easier for self-taught people like me to use. These are the Claude Code plugins I build for my own daily work, published in case they help you too.

## Install

```bash
claude plugin marketplace add tdarenkov/claude-plugins
```

| Plugin | What it does | Install |
| --- | --- | --- |
| [parallel-kit](https://github.com/tdarenkov/parallel-kit) | [Parallel](https://parallel.ai), set up for agents: a lookup agent that searches and reads until it can answer, and deep research when that isn't enough, on your yes, with its claims checked at their sources. | `claude plugin install parallel-kit@tdarenkov`, then run `/parallel-kit:setup` in a session |

## Updating

Updates are not automatic. To take the latest:

```bash
claude plugin marketplace update tdarenkov
claude plugin update <plugin>@tdarenkov
```

Then `/reload-plugins`, or start a new session.

Changes: [CHANGELOG.md](CHANGELOG.md). License: [MIT](LICENSE).
