# GeekBye release notes archive

Historical release notes, preserved as originally written in reverse chronological order by publication date. Build-status wording inside the notes reflects the original text; check the available releases for current status.

This archive preserves release notes, not installers or other release assets. Notes may contain links to downloads that are no longer available.

[View available releases](https://github.com/aiescu/geek-bye-releases/releases)

## Versions

- [v2.0.21](#release-388328580) — 2026-09-14
- [v2.0.20](#release-384019668) — 2026-09-07
- [v2.0.19](#release-377300098) — 2026-08-26
- [v2.0.18](#release-376690324) — 2026-08-25
- [v2.0.17](#release-369552836) — 2026-08-12
- [v2.0.16](#release-362739632) — 2026-07-30
- [v2.0.15](#release-362465249) — 2026-07-30
- [v2.0.14](#release-361760150) — 2026-07-29
- [v2.0.12](#release-352007909) — 2026-07-10
- [v2.0.11](#release-348535785) — 2026-07-03
- [v2.0.10](#release-348279865) — 2026-07-02
- [v2.0.9](#release-348131581) — 2026-07-02
- [v2.0.8](#release-348031927) — 2026-07-02
- [v2.0.7](#release-347342267) — 2026-07-01
- [v2.0.6](#release-346161597) — 2026-06-29
- [v2.0.5](#release-343967417) — 2026-06-24
- [v2.0.4](#release-341354966) — 2026-06-18
- [v2.0.3](#release-340940829) — 2026-06-17
- [v2.0.2](#release-340558225) — 2026-06-17
- [v2.0.1](#release-340540154) — 2026-06-17
- [v2.0.0](#release-340091688) — 2026-06-16
- [v1.9.0](#release-334543654) — 2026-06-04
- [v1.8.20](#release-309475415) — 2026-04-15
- [v1.8.19](#release-307416883) — 2026-04-10
- [v1.8.18](#release-307041942) — 2026-04-09
- [v1.8.17](#release-306166033) — 2026-04-07
- [v1.8.16](#release-306086467) — 2026-04-07
- [v1.8.15](#release-305989857) — 2026-04-07
- [v1.8.14](#release-304943653) — 2026-04-03
- [v1.8.13](#release-304119608) — 2026-04-01
- [v1.8.12](#release-301229207) — 2026-03-25
- [v1.8.11](#release-299420614) — 2026-03-20
- [v1.8.10](#release-299329254) — 2026-03-20
- [v1.8.9](#release-296708415) — 2026-03-13
- [v1.8.8](#release-293848513) — 2026-03-06
- [v1.8.6](#release-292448267) — 2026-03-03
- [v1.8.5](#release-290989238) — 2026-02-26
- [v1.8.4](#release-289770485) — 2026-02-24
- [v1.8.3](#release-289370406) — 2026-02-23
- [v1.8.2](#release-285159172) — 2026-02-11
- [v1.8.1](#release-283720651) — 2026-02-06

---

<a id="release-388328580"></a>

## v2.0.21

**Release title:** 2.0.21

**Published:** 2026-09-14 11:02:40 UTC

Draft testing build for **Apple Silicon Macs running macOS 14 or later**. Keep this release as a draft and do not mark it as latest.

This is the signed and notarized v2.0.21 candidate from source commit `d895b8d84d92b2aa97b132f6d42342f6fefcae08`, tracked in [desktop PR #357](https://github.com/aiescu/geek-bye/pull/357).

- Includes the account-storage, account-switching, recording-failure, and notice-layout review fixes.
- Fresh installations start with encrypted storage and require no migration. Videos remain unencrypted.
- Existing users can defer migration from the dashboard. Earlier local data may remain in a separate archive; see the storage guide in Settings.

**Install manually:** quit GeekBye, extract `GeekBye-2.0.21-arm64-mac.zip`, and move `GeekBye.app` into Applications. Preserve your previous app and profile backup for testing.

The package hash, application signature, notarization ticket, and Gatekeeper acceptance were verified before upload. Investigation of the reported desktop hangs and second-machine interview/recording qualification remain open; this draft is not public-release clearance.

ZIP SHA-256: `2666906c525e6d66b4add239dd1a8c4f00c2bd386c10e67a296098823c89d000`.

### Windows internal alpha candidate (2026-09-14)

Built from `fix/security-audit-20260907` at `d895b8d84d92b2aa97b132f6d42342f6fefcae08`, matching the macOS candidate above. Keep this release **unpublished** until internal alpha QA is complete.

- Manual installer: `GeekBye-Setup-2.0.21.exe` includes x64 and ARM64. Separate `-x64.exe` and `-arm64.exe` installers are also provided.
- Windows applications and installers are signed with the existing **self-signed testing certificate** (`CN=GeekBye, O=AIESCU, C=US`, thumbprint `C4C25BE22A9D4558CE19B3A9A7DF6A16B0FBC6C9`). Windows does not trust this root by default and may show publisher/SmartScreen warnings. This is not production signing clearance.
- Build and typecheck passed. Lint passed with 87 warnings.
- Jest: 168 suites passed, 6 failed; 1,250 tests passed, 8 failed, 1 skipped. Failures concern Unix permission-mode assertions and slash-separated path expectations on Windows: `database`, `recordingFiles.security`, `accountMedia.security`, `installationStorage.progress`, `screenshotBoundary.security`, and `pdfExport.security`. These remain QA follow-up items; the suite is not fully green.
- Packaged native smoke checks passed on x64 (under Windows ARM emulation) and ARM64 with Electron 43.6.0: encrypted SQLite write/read, rejection of an unkeyed reopen, successful keyed reopen, and Sharp image generation.
- Real-device installation, account migration/switching, screen/audio capture, recording, update trust, and the existing macOS qualification items remain for internal QA.
- Windows asset hashes are in `SHA256SUMS-windows.txt`. The existing macOS ZIP and checksum file are preserved.


---

<a id="release-384019668"></a>

## v2.0.20

**Release title:** GeekBye 2.0.20

**Published:** 2026-09-07 11:01:33 UTC

﻿Windows draft build for GeekBye 2.0.20. Not published.

Source: aiescu/geek-bye commit 8a7c4064 (release/local-2.0.20), based on fetched main 2861c502. Built locally on Windows using scripts/release.js geekbye and Electron 38.8.6.

Includes account-isolated meeting analysis, stale-request guards, access-denied handling, and recoverable Drive credential handling.

Artifacts: Windows x64, ARM64, and combined NSIS installers; corresponding blockmaps; latest.yml. Installers are unsigned because Windows signing credentials are not configured.

Validation:
- Typecheck passed. Lint passed with 87 warnings, 0 errors.
- Jest: 124 suites passed, 4 failed; 927 tests passed, 5 failed. All four failing suites reproduce on the prior checkout: database.test.ts (Sentry Electron-version setup), auth.test.ts (missing Sentry.addBreadcrumb mock), useConnectionState.test.tsx (outdated reconnect expectation), discardFlow.test.tsx (removed dialog import). Changed account-isolation regression suites passed.
- Both packaged architectures passed version, native SQLite query, and OCR helper checks. x64 Sharp loads; ARM64 retains the existing unoptimized screenshot fallback.
- Installer sizes and SHA-512 hashes match latest.yml. Packaged archives contain no .env files.
- Interactive installation, sign-in, and live audio capture have not been tested in this run.

macOS 2.0.20 assets were not present in this repository when this Windows draft was prepared. The existing macOS security draft tagged v2.0.19 was left untouched. Keep this release as a draft pending macOS asset reconciliation and final acceptance.


---

<a id="release-377300098"></a>

## v2.0.19

**Release title:** 2.0.19

**Published:** 2026-08-26 17:43:03 UTC

_No release notes were provided._

---

<a id="release-376690324"></a>

## v2.0.18

**Release title:** 2.0.18

**Published:** 2026-08-25 20:34:47 UTC

_No release notes were provided._

---

<a id="release-369552836"></a>

## v2.0.17

**Release title:** 2.0.17

**Published:** 2026-08-12 22:23:48 UTC

_No release notes were provided._

---

<a id="release-362739632"></a>

## v2.0.16

**Release title:** 2.0.16

**Published:** 2026-07-30 22:22:06 UTC

_No release notes were provided._

---

<a id="release-362465249"></a>

## v2.0.15

**Release title:** 2.0.15

**Published:** 2026-07-30 13:58:28 UTC

_No release notes were provided._

---

<a id="release-361760150"></a>

## v2.0.14

**Release title:** 2.0.14

**Published:** 2026-07-29 13:10:42 UTC

_No release notes were provided._

---

<a id="release-352007909"></a>

## v2.0.12

**Release title:** 2.0.12

**Published:** 2026-07-10 09:52:17 UTC

_No release notes were provided._

---

<a id="release-348535785"></a>

## v2.0.11

**Release title:** 2.0.11

**Published:** 2026-07-03 10:00:50 UTC

_No release notes were provided._

---

<a id="release-348279865"></a>

## v2.0.10

**Release title:** 2.0.10

**Published:** 2026-07-02 20:38:31 UTC

_No release notes were provided._

---

<a id="release-348131581"></a>

## v2.0.9

**Release title:** 2.0.9

**Published:** 2026-07-02 15:26:52 UTC

_No release notes were provided._

---

<a id="release-348031927"></a>

## v2.0.8

**Release title:** 2.0.8

**Published:** 2026-07-02 12:36:45 UTC

_No release notes were provided._

---

<a id="release-347342267"></a>

## v2.0.7

**Release title:** 2.0.7

**Published:** 2026-07-01 09:11:43 UTC

_No release notes were provided._

---

<a id="release-346161597"></a>

## v2.0.6

**Release title:** 2.0.6

**Published:** 2026-06-29 09:09:26 UTC

_No release notes were provided._

---

<a id="release-343967417"></a>

## v2.0.5

**Release title:** 2.0.5

**Published:** 2026-06-24 08:28:33 UTC

_No release notes were provided._

---

<a id="release-341354966"></a>

## v2.0.4

**Release title:** 2.0.4

**Published:** 2026-06-18 11:23:59 UTC

_No release notes were provided._

---

<a id="release-340940829"></a>

## v2.0.3

**Release title:** 2.0.3

**Published:** 2026-06-17 17:23:33 UTC

_No release notes were provided._

---

<a id="release-340558225"></a>

## v2.0.2

**Release title:** 2.0.2

**Published:** 2026-06-17 06:14:33 UTC

_No release notes were provided._

---

<a id="release-340540154"></a>

## v2.0.1

**Release title:** 2.0.1

**Published:** 2026-06-17 05:28:41 UTC

_No release notes were provided._

---

<a id="release-340091688"></a>

## v2.0.0

**Release title:** 2.0.0

**Published:** 2026-06-16 11:04:02 UTC

_No release notes were provided._

---

<a id="release-334543654"></a>

## v1.9.0

**Release title:** 1.9.0

**Published:** 2026-06-04 18:58:58 UTC

_No release notes were provided._

---

<a id="release-309475415"></a>

## v1.8.20

**Release title:** 1.8.20

**Published:** 2026-04-15 17:18:07 UTC

_No release notes were provided._

---

<a id="release-307416883"></a>

## v1.8.19

**Release title:** 1.8.19

**Published:** 2026-04-10 07:08:02 UTC

_No release notes were provided._

---

<a id="release-307041942"></a>

## v1.8.18

**Release title:** 1.8.18

**Published:** 2026-04-09 12:10:19 UTC

_No release notes were provided._

---

<a id="release-306166033"></a>

## v1.8.17

**Release title:** 1.8.17

**Published:** 2026-04-07 15:41:53 UTC

_No release notes were provided._

---

<a id="release-306086467"></a>

## v1.8.16

**Release title:** 1.8.16

**Published:** 2026-04-07 12:57:44 UTC

_No release notes were provided._

---

<a id="release-305989857"></a>

## v1.8.15

**Release title:** 1.8.15

**Published:** 2026-04-07 08:52:57 UTC

_No release notes were provided._

---

<a id="release-304943653"></a>

## v1.8.14

**Release title:** 1.8.14

**Published:** 2026-04-03 04:50:28 UTC

_No release notes were provided._

---

<a id="release-304119608"></a>

## v1.8.13

**Release title:** 1.8.13

**Published:** 2026-04-01 10:22:31 UTC

_No release notes were provided._

---

<a id="release-301229207"></a>

## v1.8.12

**Release title:** 1.8.12

**Published:** 2026-03-25 13:59:59 UTC

_No release notes were provided._

---

<a id="release-299420614"></a>

## v1.8.11

**Release title:** 1.8.11

**Published:** 2026-03-20 13:27:37 UTC

_No release notes were provided._

---

<a id="release-299329254"></a>

## v1.8.10

**Release title:** 1.8.10

**Published:** 2026-03-20 09:37:41 UTC

_No release notes were provided._

---

<a id="release-296708415"></a>

## v1.8.9

**Release title:** 1.8.9

**Published:** 2026-03-13 13:53:29 UTC

_No release notes were provided._

---

<a id="release-293848513"></a>

## v1.8.8

**Release title:** 1.8.8

**Published:** 2026-03-06 09:04:12 UTC

_No release notes were provided._

---

<a id="release-292448267"></a>

## v1.8.6

**Release title:** 1.8.6

**Published:** 2026-03-03 09:37:38 UTC

_No release notes were provided._

---

<a id="release-290989238"></a>

## v1.8.5

**Release title:** 1.8.5

**Published:** 2026-02-26 16:02:33 UTC

_No release notes were provided._

---

<a id="release-289770485"></a>

## v1.8.4

**Release title:** 1.8.4

**Published:** 2026-02-24 09:31:00 UTC

_No release notes were provided._

---

<a id="release-289370406"></a>

## v1.8.3

**Release title:** 1.8.3

**Published:** 2026-02-23 11:13:58 UTC

_No release notes were provided._

---

<a id="release-285159172"></a>

## v1.8.2

**Release title:** 1.8.2

**Published:** 2026-02-11 09:27:48 UTC

_No release notes were provided._

---

<a id="release-283720651"></a>

## v1.8.1

**Release title:** 1.8.1

**Published:** 2026-02-06 11:48:38 UTC

_No release notes were provided._
