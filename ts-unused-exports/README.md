# ts-unused-exports

Find and safely remove unused TypeScript exports.

Dead exports accumulate quietly: a helper stops being imported, a type is
superseded, a barrel keeps re-exporting both. This plugin runs a
zero-config analyzer over your project, then walks every candidate through
the checks static analysis cannot do — public API surface, dynamic usage,
framework conventions, external consumers — before anything is deleted.
Removal is followed by a re-run, typecheck, and the project test suite.

## What you get

- **Skill** `ts-unused-exports` — triggers on "find unused exports",
  "dead exports", "clean up exports", "what is not imported"
- **Command** `/ts-unused-exports:find-unused-exports`

## How it works

The analyzer is
[faisalnugroho/ts-unused-exports](https://github.com/faisalnugroho/ts-unused-exports),
a single-purpose successor to ts-prune: it builds a TypeScript program
from your `tsconfig.json` with the official compiler API, follows
re-export aliases through barrels, and reports every export nothing
imports, with file, line, column, and kind. Entry points (`index.*`
barrels and `package.json` `main`/`types`/`exports` targets) count as
used. No config file.

> **Note:** the plugin runs the analyzer from its GitHub source. Do not
> substitute `npx ts-unused-exports` — that npm package name belongs to a
> different, older project.

Requires Node 20+.

## Install

Claude Code:

```bash
claude /plugin marketplace add https://github.com/runlayer/plugins
claude /plugin install runlayer-plugins/ts-unused-exports
```

Cursor: install from the marketplace once published, or load this
directory as a local plugin.

## License

MIT
