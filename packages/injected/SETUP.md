# Playwright Fork Setup Guide

## Overview

Publishing TypeScript packages from Playwright fork to access internal APIs that aren't normally exposed. Main goal is to get access to injected scripts like `domUtils`, `roleUtils`, etc.

## Initial Setup Steps

### 1. Injected Package Setup

**Intent**: Playwright moved injected scripts to a separate package, but it has no package.json. We want to publish this directly so consumers can import the TypeScript files.

- Created `packages/injected/package.json` with individual exports for each utility (injectedScript, domUtils, roleUtils, etc.)
- Set up as ESNext modules since we're targeting modern environments
- Export TypeScript source files directly, not compiled JS - consumers handle their own compilation

### 2. Handle @isomorphic Dependencies

**Intent**: Injected scripts import from `@isomorphic/*` which maps to playwright-core's utils. Since injected will be a separate package, we need to include these dependencies.

- Copied all isomorphic utilities: `cp -r packages/playwright-core/src/utils/isomorphic/* packages/injected/src/isomorphic/`
- Created `packages/injected/tsconfig.json` with path mapping `@isomorphic/*` → `./src/isomorphic/*`
- Add export in package.json for "./src/isomorphic/_": "./src/isomorphic/_". This is required to actually be able to access the isomorphic deps

- This makes the package self-contained instead of requiring consumers to install a forked version of playwright-core in addition to this.

### 3. Handle @protocol Dependencies

**Intent**: Some injected files import types from `@protocol/channels`. Rather than copy these (they could change), we publish protocol as a separate package and reference it.

- Created `packages/protocol/package.json` with export for `./channels` pointing to `src/channels.d.ts`
- Added `@brian-lyn/playwright-protocol` as dependency in injected package.json
- Added path mapping `@protocol/*` → `../playwright-protocol/src/*` in injected tsconfig
- This keeps protocol types separate and reusable

### 4. Publishing Process

**Intent**: Protocol must be published first since injected depends on it.

1. `cd packages/protocol && npm publish`
2. `cd packages/injected && npm publish`

## Syncing with Upstream

**Intent**: When Playwright updates, we need to sync our fork and update our packages.

1. Sync fork with upstream Playwright
2. Update isomorphic dependencies: `cp -r packages/playwright-core/src/utils/isomorphic/* packages/injected/src/isomorphic/`
3. Check injected files for any new `@protocol/` or `@isomorphic/` imports that might need handling
4. Bump version numbers in both package.json files
5. Republish in order: protocol first, then injected

## Usage

- Install: `npm install @brian-lyn/playwright-injected` (protocol package installed automatically as dependency)
- Import: `import { setGlobalOptions, isInsideScope } from '@brian-lyn/playwright-injected/domUtils'`
- Configure bundlers: Unfortunately, bundlers need @isomorphic/\* aliases to be explicitly aliased. Ex:
  resolve: {
  alias: {
  "@isomorphic/ariaSnapshot": "@brian-lyn/playwright-injected/src/isomorphic/ariaSnapshot.ts",
  "@isomorphic/stringUtils": "@brian-lyn/playwright-injected/src/isomorphic/stringUtils.ts",
  "@isomorphic/locatorGenerators": "@brian-lyn/playwright-injected/src/isomorphic/locatorGenerators.ts",
  "@isomorphic/selectorParser": "@brian-lyn/playwright-injected/src/isomorphic/selectorParser.ts",
  "@isomorphic/locatorUtils": "@brian-lyn/playwright-injected/src/isomorphic/locatorUtils.ts",
  "@isomorphic/locatorParser": "@brian-lyn/playwright-injected/src/isomorphic/locatorParser.ts",
  "@isomorphic/cssParser": "@brian-lyn/playwright-injected/src/isomorphic/cssParser.ts",
  "@isomorphic/cssTokenizer": "@brian-lyn/playwright-injected/src/isomorphic/cssTokenizer.ts",
  "@isomorphic/utilityScriptSerializers": "@brian-lyn/playwright-injected/src/isomorphic/utilityScriptSerializers.ts",
  },
  }
