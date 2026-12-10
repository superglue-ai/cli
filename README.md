# superglue skill

[![npm](https://img.shields.io/npm/v/@superglue/cli?style=flat-square&logo=npm)](https://www.npmjs.com/package/@superglue/cli)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

This repository distributes the superglue agent skill. The skill teaches coding agents such as Claude Code, Codex, and Cursor to build, test, and manage superglue tools with the `sg` CLI.

The skill files are synced automatically from the superglue monorepo. Do not edit them here.

## Install the CLI

The skill uses the `sg` CLI. Install it from npm:

```bash
npm install -g @superglue/cli
sg login
```

## Install the skill

Install the skill for any supported agent ([skills.sh](https://skills.sh)):

```bash
npx skills add superglue-ai/cli
```

Or target one agent:

```bash
npx skills add superglue-ai/cli -g -a claude-code
npx skills add superglue-ai/cli -g -a codex
npx skills add superglue-ai/cli -g -a cursor
```

### As a Claude Code plugin

The npm package also ships the skill as a Claude Code plugin:

```bash
claude --plugin-dir $(npm root -g)/@superglue/cli
```

## Documentation

- [Skill reference](./skills/superglue/SKILL.md): commands and workflows the agent follows
- [CLI + Skills](https://superglue.ai/docs/getting-started/cli-skills/): installation and agent setup
- [superglue Docs](https://superglue.ai/docs/): platform documentation
- [API Reference](https://superglue.ai/docs/api/): REST API docs

## License

MIT
