# renovate-config

Shared Renovate preset for hideokamoto's calm repositories. Use it from a repository's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>hideokamoto/renovate-config"]
}
```

What `default.json` does:

- Starts from `config:recommended` with semantic commit messages.
- Merges chore-type updates (development dependencies, tooling, CI images and actions) by itself once every status check on the PR passes. Renovate merges the PR itself (`platformAutomerge: false`).
- Keeps runtime dependencies (`dependencies`, `peerDependencies`, `optionalDependencies`, Composer `require`) manual. `config:recommended` gives them `fix(deps)` commits, and a `fix` commit makes semantic-release publish a new version.

Renovate counts every check on the PR, not only CircleCI. A repository whose CircleCI pipeline does not run on update PRs should keep its updates manual in its own `renovate.json` until it does.
