---
name: ts-unused-exports
description: Find unused exports in a TypeScript project and remove the ones that are truly dead. Use when the user asks to find unused exports, clean up dead code, prune exports, audit a public API surface, or check what nothing imports. Triggers include "find unused exports", "dead exports", "clean up exports", "what is not imported", or "prune this TypeScript project".
---

# TypeScript Unused Exports

Find exports that nothing imports, verify each candidate before touching it,
remove only the confirmed dead ones, and prove the project still builds.

## Ground rules

- **Never run `npx ts-unused-exports`.** That npm package name belongs to a
  different, older project. The analyzer used here is
  https://github.com/faisalnugroho/ts-unused-exports and is run from source
  (step 2). Installing the npm namesake would run someone else's tool.
- **Report first, delete second.** Show the candidate list and get the user's
  go-ahead before removing anything, unless the user already asked for removal.
- **Entry points are public API.** Exports reachable from `index.*` barrel
  files or `package.json` `main`/`types`/`exports` targets count as used.
  Never remove those without explicit confirmation that the API may break.
- Requires Node 20+ and a `tsconfig.json` in the target project.

## Workflow

### Step 1: Locate the project

Find the target project's `tsconfig.json`. In a monorepo, ask which package,
or run once per package. Note the package's entry points from its
`package.json` before running anything.

### Step 2: Get the analyzer

If a checkout of faisalnugroho/ts-unused-exports already exists on the
machine, use it. Otherwise clone and build it in a temp directory:

```sh
git clone --depth 1 https://github.com/faisalnugroho/ts-unused-exports.git /tmp/ts-unused-exports
cd /tmp/ts-unused-exports && npm install && npm run build
```

### Step 3: Run the analysis (JSON, read-only)

```sh
node /tmp/ts-unused-exports/dist/cli.js <project-dir> --format json
```

Useful flags: `--project <path>` for a non-default tsconfig,
`--entry <glob...>` to override entry-point detection (replaces the
default), `--ignore <glob...>` for extra exclusions. Test/spec files and
`.d.ts` files are ignored by default, and imports from ignored files do
not count as usage.

### Step 4: Verify every candidate

The analyzer answers "is it imported anywhere", not "is it safe to delete".
For each reported export, check:

1. **Public API** — is it re-exported from a barrel or package entry point
   the default detection may have missed? Check `--entry` coverage.
2. **Dynamic usage** — string-based access, dependency injection registries,
   framework conventions (route handlers, page components, test fixtures),
   or reflection that static imports cannot see.
3. **External consumers** — published packages may have downstream users
   even when this repo imports nothing.
4. **Same-file use** — an export used only inside its own file is reported;
   the fix is usually dropping the `export` keyword, not deleting the code.

Classify each candidate as: remove, un-export only, or keep (with reason).
Present the classified list to the user.

### Step 5: Remove and prove

After approval, remove the confirmed exports (and any code that becomes
unreachable with them). Then, in order:

1. Re-run the analyzer — the removed names must be gone and no new unused
   exports should appear without explanation.
2. Run the project's typecheck (`tsc --noEmit` or its own script).
3. Run the project's test suite.

Report what was removed, what was kept and why, and the verification output.

### Step 6 (optional): Keep it clean in CI

Suggest adding the analyzer with `--error` (exit code 1 while unused
exports remain) to the project's CI once the list is empty, so dead
exports cannot creep back in.

## Honest limitations

- Dynamic `import()`/`require()` marks every export of the target as used.
- Side-effect-only imports (`import './x'`) keep nothing alive.
- No reachability analysis: an export imported only by another unused
  export still counts as used, so repeat step 3–5 after a removal round.
- CommonJS `export =` is not analyzed.
