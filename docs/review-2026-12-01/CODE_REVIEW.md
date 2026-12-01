# PersonallyControlledCameras: code review

Date: 1 December 2026 · repository: `terrillcallum/PersonallyControlledCameras` · base: `main` · snapshot: [`5c12221f47b3107328c262b46383384e8321914d`](https://github.com/terrillcallum/PersonallyControlledCameras/commit/5c12221f47b3107328c262b46383384e8321914d).

## Code review scope

Repository-wide source/configuration/documentation inventory, syntax checks described below, and manual static examination of the entry points and risk areas cited in this report. The snapshot has 85 tracked files and 50 first-party source-like files. This is a broad static review, not a claim that every execution path has been exhaustively audited.

Manually examined anchors:

- [dissitation/CamSystem/CamSystem/urls.py](https://github.com/terrillcallum/PersonallyControlledCameras/blob/5c12221f47b3107328c262b46383384e8321914d/dissitation/CamSystem/CamSystem/urls.py)
- [dissitation/CamSystem/webcamstreams/views.py](https://github.com/terrillcallum/PersonallyControlledCameras/blob/5c12221f47b3107328c262b46383384e8321914d/dissitation/CamSystem/webcamstreams/views.py)
- [dissitation/HomeCamera/Pi-CamSystem.py](https://github.com/terrillcallum/PersonallyControlledCameras/blob/5c12221f47b3107328c262b46383384e8321914d/dissitation/HomeCamera/Pi-CamSystem.py)

## Findings

Priorities: **P1** high impact or release-blocking under the stated trigger; **P2** actionable correctness/reliability/security gap; **P3** lower-impact improvement. Findings below are confirmed from source unless stated otherwise. Production exploitability and deployment state are not asserted.

### 1. [P1] Camera reads and settings writes bypass authentication

**Evidence:** [dissitation/CamSystem/webcamstreams/views.py:129](https://github.com/terrillcallum/PersonallyControlledCameras/blob/5c12221f47b3107328c262b46383384e8321914d/dissitation/CamSystem/webcamstreams/views.py#L129).

settings, edit_settings_by_ip and edit_coms_settings_by_ip accept camera IPs without checking the user or camera ownership. settings returns the configured Discord webhook; edit endpoints persist submitted settings. urls.py exposes them directly. Authentication on the management page does not protect these endpoints.

**Recommended change:** Require authenticated object-level permissions for user actions and separate per-device credentials for camera APIs; avoid returning integration secrets to devices unnecessarily.

**Regression check:** Use anonymous and unrelated-user clients to verify all camera/settings routes reject reads and writes.

### 2. [P1] Anonymous image upload can replace camera frames

**Evidence:** [dissitation/CamSystem/webcamstreams/views.py:26](https://github.com/terrillcallum/PersonallyControlledCameras/blob/5c12221f47b3107328c262b46383384e8321914d/dissitation/CamSystem/webcamstreams/views.py#L26).

update_photo is CSRF-exempt and uses caller-provided Device to find and update a camera, with no device credential, image-size limit or ownership check.

**Recommended change:** Authenticate devices, bind credentials to camera identity, bound payload size and validate decoding before processing.

**Regression check:** Verify an unauthenticated POST and a device credential for another camera cannot change photoString.

## Documentation review

README explains detection features but lacks a reproducible server/device setup, endpoint authorization model and configuration boundary. requirements is misspelled reqiurements.txt. Live camera and external notification behavior was not exercised.

The accompanying [application guide](APPLICATION_GUIDE.md) adds snapshot identity, entry points, source/route inventory, declared commands, configuration names, database/function inventory where present, existing-document links and the owner-approved development workflow. Existing documents are retained so the review does not erase requirements or historical evidence.

## Checks performed

- Tracked-file and manifest inventory: completed against `5c12221f47b3107328c262b46383384e8321914d`.
- Python AST parsing: 30 available first-party Python files checked without importing or executing them.
- Strict JSON parsing: 0 available JSON files checked (files over 3 MB, binaries and absent sparse assets excluded).
- Source inspection: findings traced to the cited implementation; no live exploit requests or real credentials were used.

The Python/JSON parsing checks above found no syntax error in the checked files. This says nothing about JavaScript/TypeScript compilation, SQL validity, dependency compatibility or runtime behavior.

Application dependencies were not installed and a full build/lint/test suite was not run for this repository. Declared test commands are inventoried in the guide; they are not reported as passing.

## Coverage limits and follow-up

- Review inputs are the Git snapshot and tracked documentation, not deployed databases, secret stores or current infrastructure.
- Large media/model binaries, generated build outputs and vendored dependency implementations were not reviewed. Dependency vulnerability advisories and license compliance were not audited.
- Database migrations were inspected as source inventory, not applied or replayed; effective policies, grants, triggers and cross-tenant behavior need isolated database tests.
- Browser/native-device UX, accessibility, performance and complete end-to-end workflows were not exercised unless an explicit check above says otherwise.
- Prioritize the findings above, add their regression checks and then run the project build/lint/test suite on the documented supported runtime. Retest external workflows using fixtures or approved test services.

## Branch contents

Documentation only: `docs/review-2026-12-01/APPLICATION_GUIDE.md` and `docs/review-2026-12-01/CODE_REVIEW.md`. No runtime fixes are included. This lets the review findings and proposed documentation be assessed independently before implementation changes.
