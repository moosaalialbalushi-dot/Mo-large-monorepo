# Setup

Steps to get this repo running on any machine.

## Prerequisites

- Node.js (verified with v22.x)
- npm 10.x (repo pins `packageManager: npm@10.9.2` in `package.json`; a nearby 10.x patch version works fine)

## Install

```
git clone https://github.com/moosaalialbalushi-dot/Mo-large-monorepo.git
cd Mo-large-monorepo
npm install
```

`npm install` resolves the `apps/*` and `packages/*/*` workspaces (~534 packages) in under a minute — no build step is required to install.

## Verify it worked

```
npx nx --version
npx turbo --version
```

Both should print a version with no errors.

## Run the benchmark

```
npm run benchmark            # with the Nx daemon
npm run benchmark-no-daemon  # without it
```

See `README.md` for what's being measured and the published results.

## Known `npm audit` findings

A fresh install currently reports 29 vulnerabilities (1 low, 6 moderate, 13 high, 9 critical), all in devDependencies. They come from the pinned `nx`/`turbo`/`lage`/`typescript` versions this repo exists to benchmark — running `npm audit fix --force` would bump those versions and change what's being compared, so don't run it unless you're deliberately updating the benchmark itself.
