# ChangeLog

# Upcoming WeKan ® release

- [Restore the verified FerretDB import after the Go update](https://github.com/wekan/wekango/commit/a4c4fdc362cb29eab4efa458576425a7738bb8c2).
  The imported module files match the recorded FerretDB source, and the
  application still builds with Go 1.27.5, x/net 0.64.0, and x/crypto 0.60.0.
  The macOS ARM64 native build and test suite passed. The same binary
  passed the database tools, client address, API, Chromium SQLite board,
  and restart checks on disposable data. Thanks to xet7.

- [Update Go and x/net for the native dependency audit](https://github.com/wekan/wekango/commit/f62b2ac8dfdb4a773a6e33b8b53fdfff1728067a).
  The native audit passed with Go 1.27.5 and x/net 0.64.0. Thanks to xet7.

- [Install browser fixture dependencies before the JavaScript checks](https://github.com/wekan/wekango/commit/82f4494dfe44a101cb537dc5f49991bbd2e836b7).
  The browser job installs the locked MongoDB driver before checking the
  migration fixtures and the driver's patched version. Thanks to xet7.

<details>
<summary><a href="https://github.com/wekan/wekango/commit/a67ec6beafb01f781c6a62b0ec39c359b274714b">Stop active builds before dispatching a release</a>. Thanks to xet7.</summary>

Release All and Release All Missing wait for active builds to stop before
dispatching the new run.

</details>

<details>
<summary><a href="https://github.com/wekan/wekango/commit/c65ee283e79b9631891fdb244dccc7e44735daa3">Replace duplicate release builds and stop active builds</a>. Thanks to xet7.</summary>

Release runs replace older runs for the same release. The build menu
can cancel active build workflows in this repository. Release All Missing adds missing assets to an existing release.

</details>

- [Patch the MongoDB driver used by browser tests](https://github.com/wekan/wekango/commit/63c4403011ce17db4b33b29b08daa57b22b70b37).
  Thanks to xet7.
  MongoDB driver 7.9.1 includes the fixes for CVE-2026-126837 and
  CVE-2026-119179. The JavaScript suite verifies the installed driver.

- [Dependency audit: mongo-tools 2026-11-20 is the reviewed pin](https://github.com/wekan/wekango/commit/d66d0b1).
  Thanks to xet7.
  The dependencies job failed after the module update: the notice review still
  approved only the 2026-09-03 mongo-tools, and its test read the module's
  directory before a fresh module cache had downloaded it. The new module's
  LICENSE.md is identical and its third-party notices change only permissive
  attributions; the upstream command entry points are unchanged, so the tools'
  version, provenance notes and THIRD_PARTY_NOTICES.md name 3f7d4e8de9e4. The
  dependency audit, its tests and the database tools check pass.

- [macOS: the client address tests connect from 127.0.0.2 on CI](https://github.com/wekan/wekango/commit/e885acd).
  Thanks to xet7.
  macOS answers only on 127.0.0.1 of the loopback network, so the test's dial
  from 127.0.0.2 failed on both macOS runners. The macOS jobs add the address to
  lo0; a Mac without it skips the test with the command that adds it.

- [Windows: the embedded FerretDB opens a directory whose name has a space or braces](https://github.com/wekan/wekango/commit/9b816ab).
  Thanks to xet7.
  The SQLite URI escaped a Windows path's space and braces in the opaque part,
  which FerretDB reads as it is, so it looked for a directory that does not
  exist. A Windows directory is now unescaped after file:, a Unix one unchanged;
  a test covers both, with the old form as the negative case.

- [Fix Dependabot alerts #20-#35 and update Go modules to newest](https://github.com/wekan/wekango/commit/214b59b).
  Thanks to xet7.
  Refresh the FerretDB runtime copy from the fork's v1.112.0 release, whose
  module has grpc 1.83.2 and OpenTelemetry 1.47.0; it keeps the mutation gate
  and now stores Infinity doubles as MongoDB does, so the nonfinite sort repair
  test inserts and repairs them. Update every Go module to newest: grpc 1.85.0,
  OpenTelemetry 1.47.0, go-jose v4 4.1.9, Caddy v2.11.9, mongo-driver 2.10.1,
  x/crypto 0.59.0. go-jose v3, which has no fixed release, leaves the build with
  smallstep/certificates' master. quic-go stays at v0.63.0, which Caddy needs.
  Build, vet, all tests and govulncheck pass.

- [Fix code scanning #3: Meteor's password prehash through the crypto registry](https://github.com/wekan/wekango/commit/cdd54d0).
  Thanks to xet7.
  The SHA-256 is Meteor's compatibility prehash before the stored salted bcrypt
  verifier, never stored itself. As caddy-wekan-plugin and WeKan solved the same
  rule, it is now computed only in meteorPreHash, with crypto.SHA256.New(); the
  scheme and existing passwords are unchanged. A test checks the digest and
  scans all own Go code for a fast hash next to a password, with a negative test
  proving the scan matches the old shape.

- [Preserve re-enabled accounts and concurrent database updates](https://github.com/wekan/wekango/commit/35a37aa).
  Thanks to xet7.
  Accept re-enabled local accounts while preserving historical refusal metadata,
  password hashes and unrelated fields. Follow the source login hook's disabled
  flag truthiness, recreate absent token arrays atomically, and retain rejection
  of malformed token fields and unsupported authentication. Concurrent-login
  regressions exposed FerretDB's stale whole-document replacements; include the
  maintained fork's shared mutation gate so acknowledged tokens are not lost.
  The runtime copy records exact commit/file provenance and preserves Apache-2.0
  LICENSE/NOTICE. Builds verify the copy; source updates remain reproducible from
  local fork commits without publishing. Restore the documented rebuild wrapper.
  Full Go/build tests, 27 source comparisons, race tests, twenty repeated
  concurrent-logins, native SQLite report/export and Chromium/Firefox checks
  pass. The native dependency audit passes; cross-platform revalidation and
  including queue wait in maxTimeMS remain recorded roadmap work.

- [Preserve self and admin user REST reads with credential redaction](https://github.com/wekan/wekango/commit/94a0623).
  Thanks to xet7.
  Add the self-profile, admin user-list and admin detail endpoints with the
  source's ID-before-username lookup, field projections and membership summaries.
  Preserve missing/malformed-data errors and strip credential subtrees without
  modifying stored users or boards. Optional trailing slashes share canonical
  usage rows. Forty-five real-database comparisons against the JavaScript
  handlers, race tests and Chromium/Firefox checks pass. The manifest and roadmap
  now record seventeen implemented REST operations; user writes remain pending.

- [Preserve security-event summaries and account-specific blocking](https://github.com/wekan/wekango/commit/d4bc664).
  Thanks to xet7.
  Port the 54-category catalog, detail sanitizer, field precedence and existing
  account-block metadata. Only high/critical refusals naming an account block
  it; neighbors sharing its address retain access. Reporting and blocking fail
  independently and finish before storage closes. The user-board guard now
  uses this shared service. Actual-source, SQLite, race and native shutdown
  tests pass, together with Chromium and Firefox checks. Other runtime guards
  and DDP context integration remain tied to their endpoint/method ports.

- [Correct handling of the follow-up Meteor password-prehash CodeQL alert](https://github.com/wekan/wekango/commit/53ae916).
  Thanks to xet7.
  Alert #3 reports the intermediate SHA-256 input without accounting for the
  mandatory salted bcrypt comparison. Preserve existing Meteor credentials and
  remove ineffective suppression annotations. Document why a rescan does not
  dismiss this reviewed false positive and provide the precise maintainer
  disposition. Password and hostile-login regression tests pass under the race
  detector. The remote alert remains open pending that disposition.

- [Preserve user board listing authorization and revoked-access reports](https://github.com/wekan/wekango/commit/ebaacc4).
  Thanks to xet7.
  List active, unarchived boards for the caller or an administrator, with the
  existing helper-title exclusions. Withhold revoked memberships and fold the
  source-compatible medium-severity report without blocking accounts or exposing
  board details. Database, race and actual-source policy tests pass, together
  with Chromium and Firefox authorization checks.

- [Make login query and password verification security boundaries explicit](https://github.com/wekan/wekango/commit/b28f0b6).
  Thanks to xet7.
  Review the saved CodeQL injection and weak-password-hash findings. Login uses
  constant typed BSON selectors and the complete existing Meteor SHA-256 prehash
  plus salted bcrypt verification; neither operator objects nor bare hashes can
  authenticate. The security review documents these two false positives without
  disabling the rules elsewhere. Adversarial JSON/form inputs, literal query
  metacharacters, changed long-password suffixes and invalid verifiers have
  regression tests; Chromium and Firefox reject login operator payloads.
  No remote alert is dismissed; see the follow-up alert #3 review above for
  the corrected explanation of GitHub suppression handling.

- [Preserve API usage reports in existing event summaries](https://github.com/wekan/wekango/commit/bd49757).
  Thanks to xet7.
  Batch API requests by account and route pattern and write the existing
  eventlog summary format, preserving IDs, first-seen values, actor hashes and
  bounded overflow. Resolve public client addresses and display-only geography;
  flush pending reports before closing SQLite. Actual-source comparisons,
  concurrent database/race tests, native shutdown/export and Chromium/Firefox
  checks pass. The source writer's per-flush counter discrepancy is preserved
  and documented explicitly; exact call totals, security/account-blocking side
  effects, report UI and full application parity remain roadmap work.

- [Fix incomplete migration fixture JavaScript syntax](https://github.com/wekan/wekango/commit/db90485).
  Thanks to xet7.
  The checklist-minicard snapshot was an incomplete object fragment, causing
  CodeQL's JavaScript parser to stop at its async method. Export a complete
  module with the original marker constants and remove the dangling next-object
  opener. CI checks every repository JavaScript file and verifies once-ever
  marker behavior, legacy false-value removal and rejection of the malformed
  fragment. All four regression tests and workflow validation pass locally;
  GitHub's CodeQL scan must rerun after the maintainer publishes the fix.

- [Preserve forwarded client addresses across the embedded proxy](https://github.com/wekan/wekango/commit/edf7190).
  Thanks to xet7.
  Honor HTTP_FORWARDED_COUNT at Caddy's public ingress, preserving Meteor's
  decimal-prefix parsing, right-counted nonempty forwarded chain and original
  socket fallback. Pass the computed address through the private proxy without
  allowing forged or hop-by-hop headers to replace it. Ninety actual-source
  comparisons, 64 Caddy network cases and native executable throttle tests pass,
  along with the full Go suite, affected race suites and Chromium/Firefox login,
  board-resource authorization and startup-dashboard checks. Other client-address
  consumers remain pending with their corresponding DDP/API surfaces.

- [Embed database tools and extend board resource reads](https://github.com/wekan/wekango/commit/b6bc8ee).
  Thanks to xet7.
  All eight MongoDB tools run inside the same executable, retaining upstream
  arguments and formats. Default operations open configured external storage
  or existing FerretDB SQLite paths before application writers start. Add ten
  board/list/swimlane/card read routes with source-specific authorization,
  projections, archive filters and response shapes. Update Azure authentication
  dependencies and use maintained tcell/YAML backends through owned compatibility
  facades. Preserve Apache source notices and verify the complete license graph.
  BSON/archive/Extended JSON/GridFS round trips, terminal tests, Go/race suites,
  Chromium/Firefox authorization and executable restart tests pass. All 25
  binaries cross-compile and verify checksums; dependency scans report no
  imported-package vulnerabilities. FerretDB monitoring command gaps, remaining
  security-event middleware and full product parity remain documented in ROADMAP.

- [Port the twelve current schema upgrades and live progress dashboard](https://github.com/wekan/wekango/commit/416962d).
  Thanks to xet7.
  Run the current WeKan schema pipeline in the background, preserving its
  version gate, once-ever checklist marker, step order, stored choices and
  historical filesystem recovery. Keep unresolved work eligible for retry;
  honor skip/force flags and join the upgrade before closing SQLite. Serve
  escaped HTML and JSON progress at the existing schema-upgrade-status URL.
  Real FerretDB fixtures compare JavaScript and Go documents, counters and
  marker history across initial, gated, forced and new-version runs. Go/race,
  Chromium/Firefox and executable restart checks pass. All 25 platform binaries
  cross-compile with verified checksums. ROADMAP.md records that the older
  Meteor migration chain and full product parity still remain unfinished.

- [Build the Go drop-in compatibility foundation](https://github.com/wekan/wekango/commit/8f320c0).
  Thanks to xet7.
  Caddy, the application server and FerretDB SQLite run in one executable.
  Preserve existing bundle paths and test Meteor local sessions, authorized
  board reads and the exact one-time checklist migration. Copy WeKan docs,
  record remaining parity work in ROADMAP.md, and add platform build/release
  workflows with dependency license, source-notice and vulnerability audits.
  All 25 binaries cross-compile and verify checksums; Go/race and real-browser
  checks pass on Linux ARM64. Full Meteor UI, migrations and attachments remain
  unfinished, so this is a compatibility preview, not a production replacement.
- [Remove the obsolete driver and HTML demo](https://github.com/wekan/wekango/commit/7aad9a3).
  Thanks to xet7. The original demo remains available in git history; the older
  prototype entries below describe work superseded by the new implementation.

Current implementation work and earlier prototype history:

- [Added detecting is database MongoDB 3 or MongoDB 6. Added webserver](https://github.com/wekan/wekango/commit/f61596deed1a89fc11fc2cd7b52c7e73977eba9e).
  Thanks to xet7.
- [Added ChangeLog](https://github.com/wekan/wekango/commit/29b6197844bbf93b7aa6fd7052f3057029e801e1).
  Thanks to xet7.
- [Added translations](https://github.com/wekan/wekango/commit/ccd1dfe81efeec24fed92f77555a054df5d42027).
  Thanks to xet7.
- [Updated dependencies](https://github.com/wekan/wekango/pull/1).
  Thanks to dependabot.
- [Added CODE_OF_CONDUCT.md, CONTRIBUTING.md, GOVERNANCE.md, SECURITY.md](https://github.com/wekan/wekango/commit/e1e5e9e99d42f9549c3ef6941162c561d0ae7242).
  Thanks to xet7.
- [Updated dependencies. Added rebuild-wekan.sh](https://github.com/wekan/wekango/commit/0075e4a4ca85d2ea15179e71de9d9fabdf657063).
  Thanks to xet7.
- [Crosscompiling to many platforms](https://github.com/wekan/wekango/commit/f81dd608f954c07ea8eb32714aa5f2e98b4feaf8).
  Thanks to xet7.
- [More build target platforms](https://github.com/wekan/wekango/commit/5201fdce629749632ed7337d03e1db59c6cd03a6).
  Thanks to xet7.
- [Updated ports](https://github.com/wekan/wekango/commit/b957e2dc3f43e95e0b22f28938f9a0cd0af67b34).
  Thanks to xet7.
- [Add page text](https://github.com/wekan/wekango/commit/9424167154bd558d2b6422e6193d361099416877).
  Thanks to xet7.
- [Added test](https://github.com/wekan/wekango/commit/5fc80d39f4f2666eafa0b1b045a2b1cee707a1e8).
  Thanks to xet7.
- [To rebuild-wekan.sh, added Raspberry Pi OS 32bit at RasPi3](https://github.com/wekan/wekango/commit/975169680151e721683482a5d2298487b4ff8148).
  Thanks to xet7.
- [Updated test](https://github.com/wekan/wekango/commit/a8337d7da5710594fe2b7749c9e1c6b564d1c641).
  Thanks to xet7.
- [Updated test readme](https://github.com/wekan/wekango/commit/3b679db7702514c3cb53f7ba45757763441d6feb).
  Thanks to xet7.
- [Updated test readme](https://github.com/wekan/wekango/commit/83c5d99a177b2cbfb2db341156f9b9cf8cc8d3df).
  Thanks to xet7.

Thanks to above GitHub users for their contributions and translators for their translations.
