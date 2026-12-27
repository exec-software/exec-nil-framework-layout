# NIL Layout package qualification

The first source candidate is `v1-rc.1`.

- Reproduce the [Djinn package](djinn.md) in two clean checkouts at the same revision and compare SHA-256 digests.
- Verify that the archive contains the layout primitives, package metadata and geometry fixtures.
- Run the geometry contract with the pinned SDK before adopting a new package version.

Advance the package version only after recording the results in the release review.
