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
- Merges chore-type updates (development dependencies, tooling, CI images and actions) by itself once every status check on the PR passes. Renovate turns on GitHub's auto-merge for the PR (`platformAutomerge: true`), so GitHub merges it as soon as the required checks pass instead of waiting for Renovate's next run. This needs "Allow auto-merge" in the repository settings and at least one required status check in the branch protection of the base branch; without a required check, GitHub can merge a PR whose tests fail.
- Waits one day after an npm release before it proposes the update (`minimumReleaseAge: "1 day"`). pnpm 12 checks every lockfile entry against its built-in one-day `minimumReleaseAge` and fails the install when an entry is newer, so an update younger than that would only turn CI red. The wait covers the packages Renovate updates directly. A transitive dependency that a lockfile picks up keeps pnpm's own check.
  - Security updates and `pin` updates skip this wait. Renovate gives a security update the `minimumReleaseAge` of `vulnerabilityAlerts`, which is unset by default, and does not support the wait for `pin` updates yet. Such a PR can bring in a version younger than one day, and pnpm 12 then fails the install in CI until that version is a day old.
  - The wait needs the registry to return publish times. With Renovate's default `minimumReleaseAgeBehaviour` (`timestamp-required`), an update without a publish time is held and no PR is raised. npmjs.org returns publish times, so this does not affect packages from it. A repository that uses an npm registry without publish times can set `minimumReleaseAgeBehaviour` to `timestamp-optional`, which raises those updates without the wait.
- Keeps every update that `config:recommended` gives a `fix(deps)` commit manual, such as npm `dependencies`, `peerDependencies` and `optionalDependencies`, Composer `require`, and Maven, Cargo and Python runtime dependencies. A `fix` commit makes semantic-release publish a new version. A lockfile-only update gets a `chore` commit even for a runtime dependency, so it merges. These rules copy the commit-type rules of `:semanticPrefixFixDepsChoreOthers` from Renovate 45.4.0, so a rule that a later Renovate adds there needs a matching rule here.
- Holds TypeScript below 7. The `typescript` 7 package ships the native compiler without the JavaScript compiler API, so `vite-plugin-dts` fails to load it, and `typescript-eslint` 8 supports TypeScript below 6.1 only. Updates within 5.x and 6.x still come through.

Renovate counts every check on the PR, not only CircleCI. A repository whose CircleCI pipeline does not run on update PRs should keep its updates manual in its own `renovate.json` until it does.
