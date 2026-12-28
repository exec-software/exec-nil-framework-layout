# ADR 0002 — Fetch pinned NIL Framework source units in Layout CI

Status — Proposed

## Context

The geometry contract runs in a separate Matrix consumer with an SDK built
from `framework-revision.txt`. Newer framework revisions keep compiler and
standard library sources in submodules. Checking out only the parent leaves
empty directories, so CMake cannot configure the SDK.

## Decision

Enable recursive submodule checkout for the framework step in package CI.
Use the commits recorded in the parent tree. Before building, check the
parent commit, the recursive unit status and the inputs needed for the SDK.
Single-tree revisions provide the same inputs without submodules. Preserve
the framework pin and Layout’s package metadata.

## Tradeoffs

Split revisions require additional Git fetches. A missing or mismatched
unit now stops the job before SDK compilation. The checkout check cannot
prove geometry behavior, so the locked VM and native consumer tests remain
part of the workflow.

## Verification

Run these commands from the Layout repository with a clean temporary directory.

```sh
framework="$(mktemp -d)"
git clone https://github.com/exec-software/exec-nilf.git "$framework"
git -C "$framework" checkout --detach "$(cat framework-revision.txt)"
git -C "$framework" submodule update --init --recursive
python3 -B tests/check_framework.py "$framework"
```

With a split pin, check that an uninitialized checkout fails and that the
same checkout passes after initialization. Build the SDK and run the
[locked geometry contract](../../readme.md#test-the-package) with both engines.
