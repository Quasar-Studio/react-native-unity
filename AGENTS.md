# React Native Unity — Codex notes

Read `README.md`, `CONTRIBUTING.md`, and `CLAUDE.md` for architecture and platform details. This is a native library, not a standalone app; `example/` is a Yarn workspace.

- Use Yarn 3/Berry and the existing lockfile. Inspect package scripts before running `yarn typecheck`, `yarn lint`, `yarn test`, and `yarn prepare`.
- Public prop/command changes must agree across the Codegen spec, JS wrapper, Android old/new architecture bindings, and iOS manager. Preserve both React Native architectures.
- Unity on iOS requires a real device and a prebuilt `UnityFramework.framework`; do not claim simulator validation. Native changes need native rebuilds; JS changes can be exercised in the example app.
- Preserve the Unity player's lifecycle and nonzero parent dimensions. `yarn release` publishes artifacts and requires explicit task authorization.

Apply studio and family guidance explicitly when it is above the Git root.
