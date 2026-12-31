# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.0] - 2026-12-31

The scanner image moves to its second major, 2.1, with Betterleaks v2 and a new
way of deciding the exit code. Read this before moving from `v1`: each item can
change the result of a workflow that passed on 1.6.

- **`trivy-exit-code: "0"` covers Trivy alone.** In `full-scan` it used to turn
  off every gate, so a workflow that set it to get a report without failing now
  fails on a secret or on a Dockerfile error. Use `soft-fail: "true"`, or
  `ARK_EXIT_CODE: "0"` as `env`, and remove `trivy-exit-code`, which overrides
  the latter.
- **A scan that did not complete exits with `2`.** `1` is now only a tripped
  gate. That includes a file an input names and that does not exist
  (`trivy-ignorefile`, `betterleaks-baseline`, `betterleaks-config`): leave the
  input empty when there is no file. On 1.6 a missing `trivy-ignorefile` failed
  with `1`, a missing `betterleaks-baseline` was ignored, and a missing
  `betterleaks-config` let the scan pass with no secret found: a workflow that
  names a config should check that the path is right.
- **Betterleaks v2 reads only v2 files, and only the ones it is given.** Convert
  the file in `betterleaks-config`: a v1 config fails the scan. Generate the
  baseline again: `betterleaks-baseline` takes the `betterleaks.json` of a run
  on this version, and a v1 baseline fails the scan too. A `.betterleaksignore`
  or `.gitleaksignore` at the repository root is no longer picked up, so the
  secrets it accepted block again: name the file in `BETTERLEAKS_IGNORE_FILE` as
  `env`, with v2 fingerprints in it.
- **`betterleaks-format` is gone.** Betterleaks v2 writes only JSON. GitHub warns
  about an input the Action does not declare and carries on, so a workflow that
  still passes it runs, and gets `betterleaks.json`.
- **The report envelope is `ark-report-tools` v1.4.** A collector behind
  `report-url` has to accept it, and to read secrets in a new place: the
  Betterleaks payload is an object with the findings under `findings`, not an
  array.

A workflow that needs time stays on `@v1.6.1`. Pinning `scanner-version: "1.15"`
under this version is not supported.

### Added

- `ARK_EXIT_CODE` set as `env` reaches the image. It is the exit code of every
  tool when it blocks, `0` for report-only, and `TRIVY_EXIT_CODE`,
  `HADOLINT_EXIT_CODE` and `BETTERLEAKS_EXIT_CODE` override it for one tool. It
  is the only variable of the `ARK_` prefix the Action passes on from the job,
  besides the three of the image identity.
- The READMEs (en, pt-BR) document the exit codes, the files Betterleaks v2 no
  longer loads by itself, the fields that tell a clean scan from one that did
  not run, and what `match.fingerprint` gives away in a fully redacted report,
  with `BETTERLEAKS_FINGERPRINT_HMAC_KEY` as the way to avoid it.

### Changed

- Scanner image bumped to `ghcr.io/tooark/security-scanner:2.1`, the new default
  of `scanner-version`. Betterleaks goes from 1.10.1 to 2.0.3 and Hadolint from
  2.15.1 to 2.18.0; Trivy stays at 0.77.0. Besides the items above:
  - every tool of `full-scan` runs to the end before the exit code is decided,
    and a tool that failed is reported as failed, never as a clean result;
  - `trivy-exit-code` above `1` is now the exit code of the step, where it used
    to become `1`;
  - `hadolint-format` works like `trivy-format`: the JSON report is always
    written, `sarif` and `tty` add a file next to it, such as `hadolint.sarif`,
    and the gate is the one of `hadolint-failure-level` in all three;
  - the envelope gained `scan_status`, `exit_code` and `steps`, one entry per
    tool with its version, its status, its gate and its number of findings.

  The Trivy database cache starts cold once, because its key carries the scanner
  tag. Newer versions of Betterleaks and Hadolint can report findings the
  previous ones did not.

  Released as a major because the image moved a major: the scanner default
  follows the image's own versioning (see `CONTRIBUTING.md`).

- The Action exits with `2`, not `1`, when it refuses to run: an unknown
  `command`, or `image-scan` without an `image`.
- `examples/security-scan.yml` and the README snippet that reads `exit-code` tell
  a finding from a scan that did not complete.
- `examples/all-inputs.yml` leaves `trivy-exit-code` empty: written out as `"1"`
  it would override an `ARK_EXIT_CODE` set as `env`.
- `SUPPORTED-INTEGRATIONS.md` pairs `2.0.x` with the 2.1 image and marks `1.6.x`
  as superseded, and `SECURITY.md` adds `2.x` to the supported versions. The
  floating tags are now `v2` and `v2.0`; `v1` and `v1.6` stay where 1.6.1 left
  them.

### Removed

- `betterleaks-format` input, see above.

## [1.6.1] - 2026-12-09

### Fixed

- The Action now runs in a repository that requires every action to be pinned
  to a full-length commit SHA. That rule also covers the actions a composite
  action calls, and `action.yml` called three of them by tag, so the job
  failed at "Set up job" before any step ran, even with
  `Tooark/action-security-scanner` itself pinned by SHA. They are now pinned to
  the commits their tags already pointed to, so nothing else changes:
  `actions/cache/restore` and `actions/cache/save` at v6.1.0
  (`55cc8345863c7cc4c66a329aec7e433d2d1c52a9`), and `actions/upload-artifact`
  at v7.0.2 (`cf430e030ddbb5b0abf93d22962f4752f3646cd9`). The scanner image
  stays at 1.15, and no input, output or default changes.

## [1.6.0] - 2026-12-02

The scanner image moves to 1.15, which only updates Trivy. No input or output
is added or removed, and the only default that changes is `scanner-version`.

### Changed

- Scanner image bumped to `ghcr.io/tooark/security-scanner:1.15`, the new
  default of `scanner-version`. Trivy goes from 0.76.2 to 0.77.0; Betterleaks
  (1.10.1) and Hadolint (2.15.1) are unchanged, and the `ark-report-tools`
  envelope is still v1.3, so a collector behind `report-url` needs no change.
  `ark-tools` itself is the one of 1.14: when a report or an SBOM is sent, and
  with which credentials, is the same.

  A newer Trivy can report findings the previous one did not, so a job gated
  on `trivy-severity-fail` or `trivy-exit-code` may start failing where it
  passed. Trivy 0.77.0 also stops silently ignoring a `trivy-ignorefile` it
  cannot read in full: a line longer than 64 KB used to drop that line and
  every ID after it, and now fails the scan. A workflow that needs time pins
  `scanner-version: "1.14"`.

  Released as a minor because the image moved a minor: the scanner default
  follows the image's own versioning (see `CONTRIBUTING.md`).

- `SUPPORTED-INTEGRATIONS.md` pairs `1.6.x` with the 1.15 image and marks
  `1.5.x` as superseded; the READMEs and every workflow in `examples/` use
  `@v1.6.0`.

## [1.5.0] - 2026-11-21

The scanner image moves to 1.14, which changes how reports and SBOMs are
delivered. Two of those changes can fail a workflow that passed on 1.4:

- **A scan other than `full-scan` now sends its report.** `report-url` was
  accepted there and nothing was sent, unless the step also set
  `REPORT_SEND_EACH_SCAN: "true"`; every command now POSTs its own envelope
  without it. A collector that only knows `full-scan` reports starts receiving
  the others, and with `report-fail-on-error: "true"` one it rejects fails the
  job. To keep a step from sending, set `REPORT_SEND_EACH_SCAN: "false"` as
  `env` on it. A workflow that already set the variable to `"true"` sees no
  change.
- **A separate SBOM destination no longer receives the report's credentials.**
  With `REPORT_SBOM_URL` set, the SBOM request carries only
  `REPORT_SBOM_TOKEN` and `REPORT_SBOM_HEADERS`. A workflow that set the URL
  and counted on `REPORT_TOKEN` or `REPORT_HEADERS` being reused now sends the
  SBOM with no `Authorization`: set `REPORT_SBOM_TOKEN` (and
  `REPORT_SBOM_HEADERS`), even when both endpoints accept the same token.

A workflow that needs time pins `scanner-version: "1.13"`.

### Added

- `report-sbom-url` input: the destination of the SBOM, next to `report-url`.
  It sets `REPORT_SBOM_URL`, which could only be set as `env`; that still
  works, and the input wins when both are present. Its token is a secret and
  stays out of the inputs: pass `REPORT_SBOM_TOKEN` as `env`.
- Three more copy-ready workflows in `examples/`:
  - `report-webhook.yml` sends the report to a collector, from `full-scan` and
    from a single scan, with a bearer token and extra headers;
  - `report-and-sbom.yml` sends the report to one destination and the SBOM to
    another, each with a credential of its own;
  - `all-inputs.yml` writes every input out at its default, as a reference to
    pick from, next to the variables that have no input.
- Three more guards in CI, each for something this release would otherwise
  have left stale: `scripts/check-sync.sh` fails when an example sets
  `scanner-version` to a tag other than the one in `VERSION`, and when the
  onboarding guide counts a number of inputs other than the one `action.yml`
  declares; `scripts/check-examples.py` fails when `examples/all-inputs.yml`
  leaves an input out.
- The header of the onboarding guide links the Action's listing on the GitHub
  Marketplace, next to the repository link.

### Changed

- Scanner image bumped to `ghcr.io/tooark/security-scanner:1.14`, the new
  default of `scanner-version`. The tools are the ones of 1.13 (Trivy 0.76.2,
  Hadolint 2.15.1, Betterleaks 1.10.1) and the envelope is still
  `ark-report-tools` v1.3; what changes is `ark-tools` itself:
  - every command sends its report when `report-url` is set, where only
    `full-scan` did. `REPORT_SEND_EACH_SCAN` now defaults to `true`, and
    `"false"` is the opt-out. `full-scan` is not affected by it: it keeps
    sending one consolidated report, never one per step;
  - with `REPORT_SBOM_URL` set, the SBOM request uses `REPORT_SBOM_TOKEN` and
    `REPORT_SBOM_HEADERS` alone, and the log names any report credential that
    was not reused. Without it nothing changes: the SBOM goes to `report-url`
    with the report's token and headers;
  - `full-scan` with `sbom: "true"` and no `image` writes and sends the SBOM
    of the source tree, `trivy-filesystem.sbom.json`, or `trivy-repo.sbom.json`
    with `scan-mode: repo`. It wrote none before, while the envelope still
    said `sbom_enabled: true`. The Action skips the image step by itself when
    `image` is empty, so this is what such a workflow gets now;
  - every request carries the header `X-Ark-Payload`, `report` or `sbom`, so
    a collector that receives both at one endpoint can tell them apart
    without reading the body.

  A collector behind `report-url` has two things to check. It may now receive
  envelopes of single scans, which keep their result under `report` where
  `full-scan` keeps its steps under `results`; the `command` field says which
  one arrived. And if it validates credentials on a separate SBOM endpoint,
  the workflows that feed it need `REPORT_SBOM_TOKEN`.

  Released as a minor because the image moved a minor: the scanner default
  follows the image's own versioning (see `CONTRIBUTING.md`).

- The READMEs (en, pt-BR) document report delivery as it is in 1.14: when a
  report is sent and how to opt out, where the SBOM goes and with which
  credentials, what the SBOM inventories for each command, and the
  `X-Ark-Payload` header. The Gotchas section warns that a report URL set for
  the whole workflow reaches every scan.

## [1.4.0] - 2026-11-19

The scanner image moves to 1.13. No input, output or default other than
`scanner-version` changes.

### Changed

- Scanner image bumped to `ghcr.io/tooark/security-scanner:1.13`, the new
  default of `scanner-version`. It carries newer tools and nothing else: Trivy
  0.74.0 → 0.76.2 and Betterleaks 1.8.1 → 1.10.1, with Hadolint still at
  2.15.1. The `ark-tools` commands, the variables the image reads and the
  `ark-report-tools` envelope v1.3 are the ones of 1.10, so no input changes
  and a collector behind `report-url` needs no update. Two things a workflow
  can notice:
  - newer scanners know more rules, so a job that passed can start failing a
    gate on a finding the older tools did not report. A project that needs
    time pins `scanner-version: "1.10"`;
  - the Trivy database cache starts cold once. Its key carries the scanner
    tag, so the first run after the update downloads a whole database and
    saves it under the new key.

  Released as a minor because the image moved a minor: the scanner default
  follows the image's own versioning (see `CONTRIBUTING.md`).

- Every reference to the sibling repository of the GitLab templates uses its
  current name, `Tooark/template-security-scanner`. It was
  `Tooark/template-ci-security-scanner`; the old links still redirect, so
  nothing breaks for a reader of an older release. Entries of earlier releases
  in this file keep the name they were written with.

### Fixed

- The card that closes the onboarding guide links the sibling guide of the
  GitLab templates at its current address,
  <https://tooark.com/template-security-scanner/>. That repository was renamed
  to `Tooark/template-security-scanner`, and unlike a repository link, a Pages
  address does not redirect: the old one answered 404.

## [1.3.0] - 2026-10-05

The repository has a new name, `Tooark/action-security-scanner`, and a single
job: the GitHub Action. The GitLab CI/CD templates moved to
[`Tooark/template-ci-security-scanner`](https://github.com/Tooark/template-ci-security-scanner).
**Every workflow has to change its `uses:` line** — see the first entry under
_Changed_.

### Added

- Three more copy-ready workflows in `examples/`: `quick-start.yml`, the
  smallest useful setup; `registry-image.yml`, a scheduled scan of an image in
  a private registry; and `code-scanning.yml`, which uploads Trivy findings as
  SARIF to the repository's Security tab.
- `tests/run-scanner.test.sh` tests `src/run-scanner.sh` without Docker: a
  stand-in `docker` records the command line the script builds, and some fifty
  assertions cover precedence, what is forwarded and what never is, path
  rewriting, soft-fail and the outputs. CI runs it on every commit.
- `scripts/check-examples.py` checks every step that calls the Action, in
  `examples/` and in the YAML blocks of both READMEs, against `action.yml`: an
  undeclared input, an undeclared output or an unknown `command` fails CI.
  GitHub itself only warns about an undeclared input, and then ignores it.
- `scripts/check-sync.sh` now also fails when an input is declared but read by
  no step, when `src/run-scanner.sh` reads an `ARK_IN_*` the Action never
  stages, when an input is missing from either README, and when the
  `scanner-version` row of a README or the current line of
  `SUPPORTED-INTEGRATIONS.md` names an image tag other than the one in
  `VERSION`.
- Contributing, Help & Security and Support sections at the end of both
  READMEs.

### Changed

- **The repository is renamed to `Tooark/action-security-scanner`.** It was
  `Tooark/ci-security-scanner`. GitHub does not redirect `uses:` for a renamed
  action repository, so **every workflow has to change its reference**, whatever
  it pins:

  ```yaml
  - uses: Tooark/action-security-scanner@v1.3.0 # was Tooark/ci-security-scanner@…
  ```

  Tags and releases carried over, so `@v1.2.0`, `@v1.1.0` and `@v1` resolve
  under the new name too. The onboarding guide moved with the repository, to
  <https://tooark.com/action-security-scanner/>. The log prefix and the file
  headers follow the name: `[action-security-scanner]`.

- The README is the complete reference for the Action: every input with its
  default, the outputs, the report files each scan writes, and recipes. It no
  longer defers to the templates' `spec:inputs`. Every section heading carries
  an icon, which changes the anchor of the section: it now starts with a
  hyphen, `#-inputs` where it was `#inputs`.
- `SUPPORTED-INTEGRATIONS.md`, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`
  and the issue and pull request templates describe the Action only, and send
  GitLab questions to the sister repository.
- The example workflow moved from `examples/github/security-scan.yml` to
  `examples/security-scan.yml`, and its advisory job sets its own
  `artifact-name`.
- The onboarding guide covers the Action only. The GitLab section is gone, the
  walkthrough of `src/run-scanner.sh` follows the script as it is now, and the
  page closes with a card pointing at the sibling guide of the GitLab
  templates. Its accent colour moved from teal to GitHub's green: each guide
  takes the colour of its platform, and the green no longer sits next to
  Trivy's teal on the gate cards.

### Removed

- **The GitLab CI/CD templates**, together with `scripts/validate-templates.py`,
  the GitLab examples and the CI/CD Catalog mirror pipeline. They moved to
  [`Tooark/template-ci-security-scanner`](https://github.com/Tooark/template-ci-security-scanner),
  which continues from the same history and the same tags. If you consume the
  templates from here:
  - a remote include must point at
    `https://raw.githubusercontent.com/Tooark/template-ci-security-scanner/<tag>/templates/<scan>.yml`.
    One that still names `Tooark/ci-security-scanner` resolves only for as
    long as GitHub redirects the old name, and only for tags up to `v1.2.0`,
    the last to carry `templates/`;
  - a catalog mirror set up from `examples/gitlab-catalog-mirror/` fails its
    `sync` job with `upstream release is missing templates` from this release
    on. Set `UPSTREAM_REPO` to `Tooark/template-ci-security-scanner`, in the
    mirror's `.gitlab-ci.yml` or as a project CI/CD variable.

### Fixed

- **A variable set with `env:` now reaches the scanner.** The documented
  precedence is `input > workflow env > image default`, but `docker run` starts
  the container with an empty environment and only inputs and seven named
  secrets were passed on. A workflow that set `TRIVY_SEVERITY` once in a
  top-level `env:` and left the input blank got the image default instead, and
  `TRIVY_SKIP_DB_UPDATE` — which the README told people to set as job `env` —
  never took effect. The Action now passes on every `TRIVY_*`, `HADOLINT_*`,
  `BETTERLEAKS_*`, `SBOM_*`, `FULL_SCAN_*` and `REPORT_*` variable found in the
  step's environment whose input is blank. An input still wins, and
  `REPORT_DIR`, `TRIVY_CACHE_DIR` and `FULL_SCAN_PATH` stay under the Action's
  control because they are container paths. **Check your workflows for
  variables under those prefixes that were being ignored until now** — they
  start to apply with this release.
- The diagram of a run in the onboarding guide no longer lets text out of its
  boxes. It was an SVG with fixed-width boxes: the label under it was cut off
  at the right edge on the published page, and opening `docs/index.html`
  without rendering it pushed the version placeholder out of the first box. It
  is now HTML, so text wraps inside each card, and the cards stack on a narrow
  screen instead of scrolling sideways.

### Security

- Secrets are handed to Docker by name (`-e REPORT_TOKEN`) instead of by value
  (`-e REPORT_TOKEN=…`), so they no longer appear in the command line of
  `docker run`, where another process on a shared runner could read them.

## [1.2.0] - 2026-09-27

### Added

- The onboarding guide is bilingual. A language button beside the theme button
  switches between Portuguese and English without reloading the page. Both
  languages live in the same file, side by side, so they cannot drift apart the
  way two separate files can; the choice is remembered per visitor, and a
  first-time visitor gets whichever language their browser asks for. Without
  JavaScript the page still renders, in Portuguese.
- The guide links out: a GitHub button beside the language and theme buttons
  and the repository badge open the repository, the version badge opens that
  version's release, and the scanner badge opens the `Tooark/base-images`
  release of the image it pins.

### Changed

- The onboarding guide no longer carries versions of its own. It writes
  placeholders, and `scripts/render-docs.sh` fills them in from `VERSION` —
  which now also declares `REPORT_SCHEMA` and `REPORT_VERSION` — before Pages
  publishes the page. Pages now also redeploys when only `VERSION` changes.
  `check-sync.sh` reads the rendered page, fails on a version typed into the
  guide by hand, and checks that every live mention of the report envelope
  names `REPORT_VERSION`.

- Scanner image bumped to `ghcr.io/tooark/security-scanner:1.10`, the new
  default of `scanner_version` / `scanner-version`. Its reports use the
  `ark-report-tools` envelope v1.3, which adds an optional `image` object —
  `name`, `version`, `tag`, `digest` and `reference` of the scanner image that
  produced the report — and sets `version` to `"1.3"`. A collector behind
  `report_url` / `report-url` that only accepts the literal `"1.2"` must be
  updated; reports without `image` still validate against the new schema.
  Released as a minor because the image moved a minor: the scanner default
  follows the image's own versioning (see `CONTRIBUTING.md`).
- Reports say which image produced them. The image knows only its own build
  version, so both front ends pass `ARK_IMAGE_NAME` and `ARK_IMAGE_TAG` from
  `scanner_image` / `scanner-image` and `scanner_version` / `scanner-version`:
  a mirror or the floating `1.10` tag is recorded as it ran, not as
  `ghcr.io/tooark/security-scanner:1.10.0`. The Action also resolves the
  digest of the image it runs and passes `ARK_IMAGE_DIGEST`, so
  `image.reference` becomes an immutable `name@sha256:…`. GitLab exposes no
  digest for a job image; a project that wants one sets `ARK_IMAGE_DIGEST` as
  a CI/CD variable. A CI/CD variable, or the job `env` on GitHub, overrides all
  three.

### Fixed

- The onboarding guide no longer serves `uses: Tooark/ci-security-scanner@v1.1.0`
  as `[email protected]`. Cloudflare proxies `tooark.com` and its Email Address
  Obfuscation rewrites anything shaped like an address; `name@vX.Y.Z` qualifies.
  The affected spans now carry Cloudflare's `email_off` opt-out.
- The `[1.0.0]` and `[1.1.0]` links at the bottom of this file pointed at a
  `v1.0.0` tag that was never pushed, so both 404'd.
- The guide's JavaScript moved out of the page and into `docs/guide.js`. The
  site is served behind a Content Security Policy of `script-src 'self'`, which
  blocks inline `<script>` outright — so the theme toggle, the language toggle
  and the nav highlight were all dead on the published page while working
  locally. The button labels moved into `data-` attributes on the buttons, so
  the script file now carries no translated text at all.
- The guide serves its own favicon. The link pointed at `../media/favicon.png`,
  which resolves above the published root — `docs/` is the site root — and only
  appeared to work because the organization's site happens to serve an
  identical file at that path. It also declared `image/x-icon` for a PNG.
- The Portuguese half of the guide had fallen behind the English one. It still
  showed `v1.0.0` in both tag tables, `actions/cache/restore@v4` and
  `actions/checkout@v4`, and it listed three `check-sync.sh` invariants where
  there are four. Both halves said the scanner version is pinned in ten places;
  it is nine, since `run-scanner.sh` has a single version fallback. On narrow
  phones the header buttons no longer overlap the eyebrow line.
- The catalog mirror's `sync` job could not push. GitLab Runner rewrites the
  bare project URL to one carrying `CI_JOB_TOKEN`
  (`url.<with token>.insteadOf <without>`), so the push went out with the
  read-only job token instead of `CATALOG_PUSH_TOKEN` and failed with
  `You are not allowed to push code to this project`. The push URL now carries
  a user part (`https://oauth2@…`), which that prefix match no longer rewrites,
  and every push resets `credential.helper` first, so a job-token helper the
  runner installs under `FF_GIT_URLS_WITHOUT_TOKENS` cannot answer instead.
- The mirror's push to the default branch carries `-o ci.skip`. Without it the
  push started a branch pipeline whose own `sync` job raced the tag push, and
  failed trying to create the same tag whenever it won.
- The README reaches the catalog mirror without `media/`, `docs/`, `examples/`,
  `action.yml` or the other language's README, so on the catalog page the
  banner and those links were broken. Links to files the mirror does not sync
  are now absolute; `templates/`, `LICENSE` and `VERSION` stay relative.
- The mirror's troubleshooting table blamed branch protection for the 403 that
  was really the runner's job token, and listed a missing description as a
  cause of an empty catalog, when it actually fails the release job with
  `Project must have a description`. It now covers both, and how to publish a
  release that was created while the **CI/CD Catalog project** toggle was off.

### Security

- The mirror pipeline pins its images by digest: `alpine:3.24.2` for `sync`,
  which holds `CATALOG_PUSH_TOKEN` (3.20 reached end of support on
  2026-04-01), and `glab` v1.119.0 for `release` instead of the mutable
  `latest`. The mirror's README notes that the `glab` path needs GitLab 18.0 or
  later.

## [1.1.0] - 2026-09-22

### Added

- Onboarding guide in `docs/`, deployed to GitHub Pages by
  `.github/workflows/pages.yml`. It walks the repository file by file and
  records the reasoning behind each decision, for readers who know software
  development but not CI.
- OSS governance files modelled on `Tooark/base-images`: `SECURITY.md`,
  `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SUPPORT.md`, `.github/CODEOWNERS`,
  `.github/FUNDING.yml`, a pull request template and issue forms.
- `SUPPORTED-INTEGRATIONS.md`, recording the support boundaries previously
  scattered across header comments and README gotchas: supported platforms,
  runners and executors, the component-to-image version pairing, and the
  network destinations a scan needs.
- `scripts/check-sync.sh` now also verifies that every copy-paste reference in
  the README, the examples, the onboarding guide and
  `SUPPORTED-INTEGRATIONS.md` pins `COMPONENT_VERSION`. Only the three forms a
  reader actually copies are matched; prose explaining the tagging scheme is
  not. Without it, a release silently left the quick start teaching the
  previous version.

### Changed

- **Minimum Actions Runner version on self-hosted runners.** `action.yml` now
  references `actions/upload-artifact@v7` and `actions/cache@v6`, which run on
  Node.js 24 and require Actions Runner **2.327.1 or newer** — the floor
  introduced by `actions/upload-artifact@v6`. GitHub-hosted runners are
  unaffected. A self-hosted runner older than that will fail the artifact
  upload and the cache steps once `v1` or `v1.0` moves to a release containing
  this change.
- This repository's own workflows moved to `actions/checkout@v7`,
  `actions/configure-pages@v6` and `actions/deploy-pages@v5`. No consumer
  impact; the runners had started warning that Node 20 is deprecated.
- The GitHub example in `examples/` moved to `actions/checkout@v7`, so a reader
  copying it does not start on a version the runner already warns about.

### Fixed

- `scripts/check-sync.sh` no longer trips ShellCheck `SC2013`, which failed the
  CI lint step on every commit and blocked every Dependabot pull request. The
  `ARK_IN_*` parity check now reads names with `while read` fed by process
  substitution, which keeps the loop in the current shell so the failure flag
  survives it.
- The onboarding guide is linked by its canonical address,
  `https://tooark.com/ci-security-scanner/`. The `tooark.github.io` URL used
  until now is a redirect: the organization serves Pages from a custom domain.

## [1.0.0] - 2026-09-21

First release. Pins `ghcr.io/tooark/security-scanner:1.9`. Never published as
a tag — this content first reached consumers as part of 1.1.0.

### Added

- GitLab CI/CD component templates, one job each: `full-scan`, `image-scan`,
  `filesystem-scan`, `config-scan`, `repo-scan`, `dockerfile-lint` and
  `secret-scan`. Usable through `include: remote:` or from a CI/CD Catalog.
- GitHub composite Action (`action.yml`) covering the same seven scans through
  a `command` input, with `exit-code`, `reports-dir` and `report` outputs.
- Shared precedence rule across both platforms: an empty input is never
  forwarded, so `input > CI variable > image default` holds everywhere.
- Secret passthrough (`TRIVY_TOKEN`, `REPORT_TOKEN`, registry credentials and
  friends) via environment rather than inputs.
- Trivy database caching on both platforms, skipped for the two scans that do
  not read the database. GitLab caches `.cache/trivy` under a fixed key; GitHub
  uses `actions/cache` with one entry per day per scanner version, saved from
  an explicit step so a tripped failure gate still populates it.
- `scripts/validate-templates.py` and `scripts/check-sync.sh`, which fail CI on
  undeclared or unused inputs, broken `ARK_IN_*` wiring, and version pins that
  drift from `VERSION`.
- Release workflow that validates, checks the tag against `VERSION`, publishes
  the GitHub release and moves the floating `vMAJOR` and `vMAJOR.MINOR` tags.
- Mirror pipeline in `examples/gitlab-catalog-mirror/` that polls GitHub
  releases on a schedule and republishes to a self-hosted CI/CD Catalog.
- Copy-ready examples for both platforms in `examples/`.

### Security

- `extra_args` is split under `set -f`, so a value such as `*` is passed
  literally instead of expanding against the files in the repository.
- The catalog mirror hands its push token to git through a credential helper
  rather than a remote URL, keeping it out of argv and out of git's errors.
- The third-party `actionlint` image is pinned by digest, and Dependabot keeps
  the remaining action references current.
- The reports directory is tightened again once a scan finishes, limiting the
  world-writable window the non-root container user requires.
- Documented the disclosure paths that configuration can open: the Docker
  socket mount, unredacted Betterleaks output, and Trivy's secret scanner
  writing findings into an uploaded artifact.

[Unreleased]: https://github.com/Tooark/action-security-scanner/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/Tooark/action-security-scanner/compare/v1.6.1...v2.0.0
[1.6.1]: https://github.com/Tooark/action-security-scanner/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/Tooark/action-security-scanner/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/Tooark/action-security-scanner/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/Tooark/action-security-scanner/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/Tooark/action-security-scanner/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/Tooark/action-security-scanner/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/Tooark/action-security-scanner/releases/tag/v1.1.0
[1.0.0]: https://github.com/Tooark/action-security-scanner/commit/56263b1c4c085d5ce785ed263194c04609b8f0be
