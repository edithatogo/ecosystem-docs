# Merge-conflict observer adoption and CI repair

The original source-only preparation below is retained as historical evidence. The CI repair section dated 17 December 2026 supersedes its scope and validation limits for the current candidate.

## Proposed scope

This record accompanies `.github/workflows/merge-conflict-reconcile.yml` for
`edithatogo/ecosystem-docs` on `main`. The source baseline is
`691891f0220e62c9e79b945f7e45c03ad0dab7e3` (tree `91373aaa554a3b997f957774cf338c6db93038e5`).
The preparation belongs to the repositories-with-other-open-PRs rollout cohort;
that census classification is not a fresh assertion that every PR is conflict-free.

This is an infrastructure-only addition outside the Astro/Starlight content and completed Conductor implementation tracks. Published guidance, site navigation, package versions and the dependency/offline-profile work in PRs #5, #7 and #10 remain unchanged. The observer contributes only its own bounded source workflow; it does not close quality-frontier issue #2.

## Fixed shared workflow

The caller and `standards_revision` input both select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`. The selected reusable workflow is
`.github/workflows/reusable-merge-conflict-reconcile.yml`, Git blob
`8f05c4e0f48445c1c45da0027a9f3541a2dd49f2`, SHA-256
`6d88a693cd681cbe03b426679deb68c1b780948c87e8467931eca636a46c90a4`.

The caller grants only `contents: read` and `pull-requests: read`. It has no
local checkout or steps and inherits no secrets. The selected shared job checks
out only its fixed central source with credential persistence disabled; it may
acquire bounded public Git objects and construct at most two isolated proposals
per invocation. Its actual job timeout is 12 minutes. Source, branch and PR
writes, merges, model execution and automatic acceptance are not authorized.

PR events, default-branch pushes, eligible workflow wake-ups, a daily check and
manual invocation request reconciliation. A self-loop guard excludes the three
central reconciliation workflow names. Serial GitHub concurrency may coalesce
pending events; this does not promise an independent run for every event.

## Ownership and validation

The complete current open-PR file lists were checked: #5 (`dcef9fd20364`), #7 (`a3fb29f3d70a`), #10 (`7717fd3ab709`).
None claims either proposed path. Both paths are additive; no existing workflow,
shared plan, registry, settings, native source or test gate is changed.

Local qualification passed on the proposed caller: actionlint 1.7.12,
Zizmor 1.31.1 (`--offline --persona pedantic`), exact canonical caller/source
checks, and 16 negative controls covering mutable or unknown source, mismatched
input, write permissions, inherited secrets, caller execution, timeout,
serialization, event guard, branch, duplicate keys and shared checkout controls.
The shared workflow's exact source bytes and 12-minute bound were verified.
Whitespace and the exact additive diff are checked before publication handoff.

The existing documentation build, privacy workflow and final proposed-head checks remain required. The current Deploy Documentation workflow requires docs/astro-site/pnpm-lock.yaml for caching and pnpm install --frozen-lockfile, but that path is absent from the exact base tree. This is a verified source prerequisite gap, not a claimed native build execution. The site build, rendering and link checks were not run in this source-only preparation.

## Integration and rollback

- [x] Prepare a reviewable source-only caller and local qualification evidence.
- [ ] Recheck the current base, path ownership and applicable native checks on the published PR.
- [ ] Merge through the repository's normal PR workflow after its required checks pass.
- [ ] Observe a receiving-default-branch run before describing the observer as deployed.

Rollback removes only this new caller; existing application, analysis, archive,
release and repository policies retain their current owners and behavior.
No installation on a user computer or upstream fork is implied.

## Applicable source context

- [README.md](https://github.com/edithatogo/ecosystem-docs/blob/691891f0220e62c9e79b945f7e45c03ad0dab7e3/README.md)
- [conductor/index.md](https://github.com/edithatogo/ecosystem-docs/blob/691891f0220e62c9e79b945f7e45c03ad0dab7e3/conductor/index.md)
- [conductor/tracks.md](https://github.com/edithatogo/ecosystem-docs/blob/691891f0220e62c9e79b945f7e45c03ad0dab7e3/conductor/tracks.md)
- [docs/astro-site/src/content/docs/guides/contributing.mdx](https://github.com/edithatogo/ecosystem-docs/blob/691891f0220e62c9e79b945f7e45c03ad0dab7e3/docs/astro-site/src/content/docs/guides/contributing.mdx)
- [.github/pull_request_template.md](https://github.com/edithatogo/ecosystem-docs/blob/691891f0220e62c9e79b945f7e45c03ad0dab7e3/.github/pull_request_template.md)

## CI repair — 17 December 2026

The failed deployment exposed an absent lockfile and package-manager version, followed by configuration, component and link errors. This candidate repairs the existing Track 1–4 site and build prerequisites alongside the observer. It does not complete Track 5 or quality-frontier issue #2.

- Pin Node 24.24.0 and pnpm 12.29.0 in CI; retain frozen lockfile installation and add the Astro check.
- Generate a real pnpm lockfile with exact direct dependencies. Keep the compatible MDX 8.1.6 peer set and css-what 8.1.0 security fix explicit in workspace overrides.
- Remove the unused developer-machine file dependency, configure the content collection and TypeScript checks, and correct logo, social, badge and component configuration.
- Correct the site-base internal links and Conductor destination. Keep the separate Starlight Polyglot project page.

Actual local validation on the final dependency and source candidate passed: frozen installation; peer validation; production audit with zero vulnerabilities; Astro check with zero errors, warnings or hints; production build of 10 pages; Pagefind indexing; all internal links; actionlint 1.7.12 for the documentation and observer workflows; and whitespace checks. The companion JSON records lock and package hashes. The original observer source pin, permissions and bounded behavior remain unchanged.

PRs #5, #7 and #10 were rechecked and claim no files in this repair. Their separate configuration, offline provisioning and privacy work remains with those PRs. Hosted checks on the published head and actual deployment are still pending. No local build is recorded as a successful GitHub Pages deployment.
