# shared-workflows

Reusable GitHub Actions workflows used by every project's `.github/workflows/ci.yml`.

| Workflow | What it does |
|---|---|
| `secrets.yml` | Scans the whole git history with a pinned, checksum-verified Gitleaks |
| `node.yml` | `npm ci` with install scripts off, `npm audit signatures`, then the caller's checks |
| `automerge.yml` | Squash-merges a same-repo PR from Dependabot, or one labelled `automerge`, once the caller's other jobs and any external statuses (Vercel) pass |

A project calls them like this:

```yaml
jobs:
  secrets:
    uses: derrellwilliams/shared-workflows/.github/workflows/secrets.yml@main
  web:
    uses: derrellwilliams/shared-workflows/.github/workflows/node.yml@main
    with:
      run: |
        npm run typecheck
        npm test
  automerge:
    needs: [secrets, web]
    uses: derrellwilliams/shared-workflows/.github/workflows/automerge.yml@main
    permissions:
      contents: write
      pull-requests: write
      statuses: read
```

Nothing here holds secrets. Changes to `main` apply to every project at once.
