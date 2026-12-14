# Updating one Maven lock across two modules

The root `pom.xml` manages Commons Lang 3.14.0. Both `app` and `worker` inherit
that version. One [Raeva](https://github.com/raeva-io/raeva) lock at the root
records the result.

## Current behavior

Renovate can change the version in the parent POM. Without a custom task,
`raeva.lock` still pins 3.14.0 and the frozen check fails.

To reproduce with Raeva 0.8.0 on Linux x86-64, run these commands separately
from the repository root. Use a JDK and allow access to Maven Central.

```sh
raeva sync --frozen
sed -i 's/3.14.0/3.22.0/' pom.xml
raeva sync --frozen  # exits 7
```

## Proposed behavior

[Renovate discussion #48965](https://github.com/renovatebot/renovate/discussions/48965) covers the proposed integration.

With the administrator's opt-in, a single update to the existing lock should
accompany the POM change in the same commit. The lock should reflect both
modules. To check the expected result locally, run the following.

```sh
raeva sync --no-build
raeva sync --frozen
raeva lock find org.apache.commons:commons-lang3
```

The frozen check passes and both modules use 3.22.0. The second Commons Lang version
is a fixed example so the reproduction works independently of which release
Renovate would pick today.

Codex generated the fixture and ran the checks.
