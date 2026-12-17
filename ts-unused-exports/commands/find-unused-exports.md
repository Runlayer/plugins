---
name: find-unused-exports
description: Find unused TypeScript exports, verify candidates, and remove confirmed dead code
---

# Find Unused Exports

Audit the current TypeScript project for exports that nothing imports.

## What it does

1. Locates the project's `tsconfig.json` and entry points
2. Runs the zero-config analyzer from
   https://github.com/faisalnugroho/ts-unused-exports (from source — never
   `npx ts-unused-exports`, that npm name is a different project)
3. Classifies each candidate: remove, un-export only, or keep with reason
   (public API, dynamic usage, framework conventions, external consumers)
4. After approval, removes confirmed dead exports
5. Re-runs the analyzer plus the project's typecheck and tests to prove
   nothing broke

## Usage

Invoke with `/ts-unused-exports:find-unused-exports` or say "find unused
exports in this project".
