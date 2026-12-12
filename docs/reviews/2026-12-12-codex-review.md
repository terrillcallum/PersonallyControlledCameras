# PersonallyControlledCameras review, 12 December 2026

Reviewed `main` at `5c12221f47b3107328c262b46383384e8321914d`. Paths below are relative to `dissitation/CamSystem/` unless marked otherwise. Commit `224ba82` changed settings handling and removed the webcam test file. The latest cleanup (`5c12221`) removed several scripts. The remaining `accounts/tests.py` is a placeholder.

## Verified findings

1. **Invalid submissions lose their errors.** In `webcamstreams/views.py:69–76`, every POST returns home, including a failed add. Lines 161–168 and 182–189 replace invalid settings forms with fresh forms. Users cannot tell what to correct. Bind on POST even for an empty submission, redirect only after a successful save, and render the bound form on failure. For settings, preserve the management page and selected panel so users can resubmit.
   - **Accept when** empty and invalid adds show errors, both settings panels retain invalid input and errors, and a valid correction saves once and redirects. Use an existing settings fixture and verify invalid edits leave its values unchanged.

2. **Older responses can replace newer images.** In `webcamstreams/templates/webcamstream.html:95–112,123–127`, each Pi tile starts a request every 100 ms regardless of outstanding work. Every success updates the image and failures only reach the console. Schedule the next request after completion, with a finite timeout and capped retry delay.
   - **Accept when** fake timers and a delayed response show at most one outstanding request per tile. A timeout shows a visible warning, retries slow down, and the next success clears the warning.

3. **Image and details share an ID.** In the same template (lines 88–90, 106, 127, 130), Pi tiles give both elements the camera ID. The details toggle can target the image. Prefix IDs with `frame-` and `details-` and update both selectors.
   - **Accept when** two synthetic Pi tiles have unique IDs, clicking one toggles only its details, and a mock refresh changes only its image.

4. **Setup instructions point to missing files.** Root `README.md:179–184,213–217` refers to `requirements.txt` and `py-CamSystem.py`. The tracked paths are `dissitation/reqiurements.txt` and `dissitation/HomeCamera/Pi-CamSystem.py`. Document exact paths from the repository root, including the server working directory.
   - **Accept when** a case-sensitive file existence check resolves each documented path without executing any device code.

## Feature candidates and open question

- Give signed-in users with no cameras an empty list message and an Add camera link. Test zero and one camera in `webcamstreams/templates/ManageCam.html`.
- Show the last received frame time separately from the last successful fetch. `retrieve_photo` (views.py:52–61) returns stored data. A stopped source might still look current if polling succeeds. Verify with a frozen fixture before choosing a stale threshold. Repeated reads of the same stored frame should leave its receipt time unchanged.

## Offline checks and limits

Executed the three isolated Python view functions with fake requests and invalid mock forms. All discarded the bound form without calling its save method. Ran the extracted JavaScript updater in Node with stubbed AJAX and image writes. Completing two requests in reverse order wrote the newer value followed by the older one. Checked duplicate template IDs and README paths against the pinned tree.

Django was unavailable. These checks cover control flow and static markup only. Full framework, database and browser behavior remain unverified. No devices, notification services or running application were contacted.
