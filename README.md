---
type: document
title: "atlas-atlas"
created: 2026-08-29
description: "Dedicated Atlas store for the atlas skill. Git root is the OKF root."
origin: internal
sensitivity: public
---

# atlas-atlas

Dedicated Atlas store for the atlas skill (extracted from `references/atlas`).

This is a **knowledge store**, not an APM or skill package. Git root **is** the
OKF root (`SCHEMA.json`, `index.md`). The store has no package dependencies,
vendored CLI, or submodules.

## Mount

Authenticate GitHub access, then mount the store. The GitHub repository is
currently private; page-level `sensitivity` metadata remains independent of
repository visibility.

```text
python3 <atlas-v0.15.0>/scripts/atlas.py auth login --host github.com
python3 <atlas-v0.15.0>/scripts/atlas.py mount \
  github.com/sergio-sisternes-epam/atlas-atlas --ref main
```

The default mount and compile/query root is
`.atlas/github.com/sergio-sisternes-epam/atlas-atlas`. Use `--target` only when
the consuming repository needs a different submodule path.

## Compile

Atlas is released separately. Validate this store with Atlas v0.15.0, whose tag
resolves to commit `080081875dc3a977d2dfc8d4bb829314132268c0`:

```text
python3 <atlas-v0.15.0>/scripts/atlas.py compile --root . --json
```

CI runs the same unfocused compile for every pull request and push to `main`.
Exit `0` passes, exit `1` passes with warnings retained, and exit `2` fails.
The JSON result is printed and uploaded as the `atlas-compile-json` artifact.

### Warning baseline

Atlas v0.15.0 compiles this store with no critical findings and no warnings.
Critical findings and non-empty staging remain blocking.
Any new warning, changed warning identifier, or warning on another page must be
reviewed and explicitly dispositioned rather than silently added to this baseline.

## CI credential

The workflow downloads the CLI anonymously at the exact v0.15.0 commit from the
public `sergio-sisternes-epam/atlas` repository.

## License

Copyright (c) 2026 Sergio Sisternes. All rights reserved. The source may be
publicly readable, but it is proprietary and is not open source. See
[`LICENSE`](LICENSE).
