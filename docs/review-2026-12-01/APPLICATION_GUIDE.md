# PersonallyControlledCameras: application guide

Review date: 1 December 2026 · repository: `terrillcallum/PersonallyControlledCameras` · base branch: `main`.

Code snapshot: [`5c12221f47b3107328c262b46383384e8321914d`](https://github.com/terrillcallum/PersonallyControlledCameras/commit/5c12221f47b3107328c262b46383384e8321914d). This is code-derived documentation; deployed behavior and production configuration have not been verified.

## Purpose and implementation status

Django camera-management server and Raspberry Pi capture/detection client with servo control, MQTT and alert integrations.

## Start with these source files

- [dissitation/CamSystem/CamSystem/urls.py](https://github.com/terrillcallum/PersonallyControlledCameras/blob/5c12221f47b3107328c262b46383384e8321914d/dissitation/CamSystem/CamSystem/urls.py)
- [dissitation/CamSystem/webcamstreams/views.py](https://github.com/terrillcallum/PersonallyControlledCameras/blob/5c12221f47b3107328c262b46383384e8321914d/dissitation/CamSystem/webcamstreams/views.py)
- [dissitation/HomeCamera/Pi-CamSystem.py](https://github.com/terrillcallum/PersonallyControlledCameras/blob/5c12221f47b3107328c262b46383384e8321914d/dissitation/HomeCamera/Pi-CamSystem.py)

## Local development

This repository does not contain a Node application manifest. Use the native manifests below to establish the runtime and working directory; no unverified universal start command is assumed.

- [dissitation/reqiurements.txt](https://github.com/terrillcallum/PersonallyControlledCameras/blob/5c12221f47b3107328c262b46383384e8321914d/dissitation/reqiurements.txt)

The Django server entry is `dissitation/CamSystem/manage.py`; the dependency file is `dissitation/reqiurements.txt` (spelling as committed). Use a dedicated Python environment, inspect those legacy dependency requirements and configure a local test database before running `python manage.py check` from the server directory. The Raspberry Pi client is a separate hardware deployment; review GPIO wiring and stub camera/alert integrations before running it. No working cross-platform dependency lock or tested server/device bootstrap is asserted.

## Architecture and repository map

| Area | Evidence in this snapshot |
| --- | --- |
| First-party source/config templates | 50 source-like files; 2,156 available lines |
| Database change history | 8 migration files |
| Supabase handlers | 0 named function directories |
| Test inventory | 0 test/support files (not a pass count) |
| CI workflows | 0 tracked workflow files |

| Source area | Files |
| --- | ---: |
| `dissitation/CamSystem` | 45 |
| `dissitation/HomeCamera` | 5 |

### Routes found in source

These declarations identify navigation/API surfaces. A route declaration alone does not prove authorization, completion or a working user journey. TanStack underscore path segments may be pathless layouts rather than public URL segments.

No supported automatic route declarations were extracted. Inspect the entry points above for native commands, framework routing or embedded pages.

## Configuration and data boundaries

No supported environment-variable reads were extracted. Review the listed manifests and entry points for framework configuration or hardcoded deployment settings.

## Documentation review and maintenance

README explains detection features but lacks a reproducible server/device setup, endpoint authorization model and configuration boundary. requirements is misspelled reqiurements.txt. Live camera and external notification behavior was not exercised.

Existing documentation index:

- [README.md](https://github.com/terrillcallum/PersonallyControlledCameras/blob/5c12221f47b3107328c262b46383384e8321914d/README.md)

## Verification and operation

See [the code review](CODE_REVIEW.md) for verified defects, exact check results and limits. This snapshot contains 0 test/support paths and 0 CI workflow definitions. Their presence is not evidence of a successful run.


For a release, verify startup, sign-in and role/tenant isolation; exercise a representative create/read/update workflow plus empty/error/retry states; verify stored data and file access with a second identity; and record the exact build and environment. For hardware, financial, email or external integration workflows, use mocks or an isolated test environment first.

## Change and deployment workflow

Work locally in Git. This review is proposed on `codex/code-and-documentation-review-2026-12-01`; it does not change the default branch. After review and merge, the connected application can pick up the approved default-branch change. Per repository-owner instructions, use Lovable only for publishing and migration/edge-function updates. No publishing, migration, edge-function deployment or production data changes were performed for this review.

When implementation changes, update this guide together with route/contract changes. Keep design proposals, automated test results and deployed verification evidence distinguishable.
