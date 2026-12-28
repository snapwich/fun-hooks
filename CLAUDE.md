# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Fun Hooks is a generalized hooking API for creating runtime extensible JavaScript applications. It allows attaching before/after hooks to functions with both sync and async support.

## Important Constraints

- **No Transpilation**: This project does NOT use Babel, TypeScript, or any transpiler that would provide automatic backwards compatibility
- **Manual Backwards Compatibility**: Code must be manually written to maintain ES2017 (ECMAScript 2017) compatibility
- **Bundle Process**: Code is bundled using string templates in `scripts/bundle.js` and minified with Terser, but no syntax transformation occurs

## Build and Development Commands

- **Run tests**: `npm test` or `npm run test:debug` (for debugging)
- **Run a single test**: Use Jest's pattern matching: `npm test -- --testNamePattern="test name"`
- **Lint code**: `npm run lint`
- **Format code**: `npm run prettier`
- **Build distribution files**: `npm run bundle`
- **Full validation**: `npm run validate` (runs lint and tests)

## Architecture

### Core Module Structure

- **index.js**: Main library file containing the core hooking implementation using Proxy objects and dynamic function generation
- **eval/index.js**: Version using `new Function` for performance optimization
- **no-eval/index.js**: CSP-safe version without `new Function` for environments with strict Content Security Policy
- **index.d.ts**: TypeScript type definitions

### Key Concepts

1. **Hook Types**:
   - `sync`: For synchronous functions that return values
   - `async`: For asynchronous functions with callbacks

2. **Hook Positions**:
   - `before`: Modify arguments before function execution
   - `after`: Modify results after function execution (return value for sync, callback args for async)

3. **Dynamic Function Generation**: The library generates wrapper functions at hook creation time rather than runtime for better debugging experience and performance. Uses Proxy objects to skip scaffolding when no hooks are attached.

4. **Ready API**: Optional queuing system for async hooks called before initialization (`ready: funHooks.SYNC | funHooks.ASYNC | funHooks.QUEUE`)

### Testing

Tests are in `index.test.js` and run against both eval and no-eval versions of the code. The test suite is generated dynamically in `scripts/bundle.js`.

### Build Process

The `scripts/bundle.js` file:
- Preprocesses code for eval/no-eval versions using conditional compilation
- Generates UMD bundles for browser/Node.js compatibility
- Creates minified versions with source maps
- Outputs to `dist/` directory and special directories (`eval/`, `no-eval/`)

### GitHub

gh cli is available and has access to the origin repo

### Releases

- jr2 maintains one PR from the branch `release/next`. It holds Dependabot updates, one commit each, then the changelog
  and the version bump as the last commit. Only jr2 writes to this branch. All other changes go to `master` in their own
  PR.
- jr2 rebuilds `release/next` from `master` and force-pushes it, also while its PR is open. This is the one exception to
  the rule that a branch is not rebased after its PR is open.
- `master` has a linear history. Merge the release PR with a rebase merge, so that each update keeps its own commit.
- `.github/workflows/release.yml` publishes each version in `package.json` that has no tag and is not on npm. It stages
  the package on npm, then makes the tag and the GitHub release. A maintainer approves the staged package on npm with 2FA.
- Do not run `npm publish`, and do not make version tags by hand.
