# Release Verification

Use this checklist before cutting a package or asking reviewers to trust the current branch.

## Local Gate

```sh
npm ci
npm run release:check
```

The release gate runs the project checks, smoke coverage, and tarball consumer
check declared in `package.json`. The locked install must leave
`package-lock.json` unchanged. CI runs this gate as a required compatibility
matrix on Node.js 20, 22, 24, and 26. A separate, non-blocking CI job runs the
same gate on the latest Node.js release (`node`) to surface future-major
compatibility issues early without expanding the declared support range. Treat
that job as advisory; add a new fixed major to the support matrix and update the
`engines` range only after reviewing compatibility and making an explicit
support decision.

`npm run package:smoke` must confirm the CLI bin, package entrypoint, skill
instructions, release-readiness docs, changelog, contribution guide, security
policy, README, and license are present in the tarball. It also installs that
tarball into an empty temporary consumer, imports and calls the documented ESM
exports, and runs the installed CLI against a fixture.
The packed CLI check includes `agent-skill-index --help`, so syntax unsupported
by the declared runtime floor is caught before release.

## Package Boundary

The `files` allowlist in `package.json` is intentionally conservative. Add new runtime directories there when future releases need them; do not rely on npm's implicit package contents.
