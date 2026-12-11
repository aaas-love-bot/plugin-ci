# plugin-ci

Shared GitHub Actions workflows for the own plugin repos of aaas-love-bot (OPE-13330).

## node-test

Checks out the caller, sets up Node (default 24), runs `npm ci` when a `package-lock.json` exists, then `npm test`.
Actions are pinned by commit sha.

Caller (`.github/workflows/test.yml` in each plugin repo):

```yaml
name: test
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  node-test:
    uses: aaas-love-bot/plugin-ci/.github/workflows/node-test.yml@<sha>
```

The required status check on `main` is `node-test / test`.
