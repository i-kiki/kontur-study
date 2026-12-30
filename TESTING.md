# `> TESTING LOG_`

This document records checks and a manual test plan for the standalone browser edition of **Kontur**. It separates completed checks from tests that still need to be run.

## `> SCOPE_`

- **File:** `index.html`
- **Version checked:** SHA-256 `871b01aa5098e8dbd9d23d37f3dc381bcc6381f7bb40fcedb09a72caa6410e1e`
- **Date:** 30 December 2026
- **Approach:** static inspection and JavaScript syntax validation, performed with AI assistance.
- **Out of scope:** the packaged macOS application and validation of the course content or mathematical answers.

## `> CHECKS COMPLETED_`

| ID | Check | Result | Evidence and limitation |
|:--|:--|:--|:--|
| S01 | Parse the HTML and inspect the script tags | Pass | One inline script was found; no external script source was found. This is not a full HTML validation. |
| S02 | Check JavaScript syntax | Pass | The inline script compiled using `new Function` in JavaScriptCore. The app itself was not executed by this check. |
| S03 | Check for external stylesheet links | Pass | No stylesheet link starting with `http:` or `https:` was found in the HTML. This alone does not prove that every feature works offline. |
| S04 | Check for a mobile viewport declaration | Pass | A viewport meta tag with `width=device-width,initial-scale=1` is present. Actual mobile rendering was not checked. |
| S05 | Check for key interface and storage markers | Pass | The HTML contains labels for the study plan, tickets, exam, export and restore, plus a `localStorage.setItem` call. Presence does not prove those features work. |
| S06 | Check project archive | Pass | The ZIP was created with `README.md`, `index.html`, `assets/kontur-banner.svg` and `TESTING.md`; its entries passed an archive integrity check. |

## `> MANUAL TEST PLAN_`

The cases below are **not yet executed**. After running each case, record the browser, version, date, actual result and status. Do not mark a case as passed until it has been checked.

| ID | Scenario | Steps | Expected result | Status |
|:--|:--|:--|:--|:--|
| M01 | First launch | Open `index.html` in a browser. | The dashboard appears without a blocking error. | Not run |
| M02 | Navigation | Open each section from the menu. | The selected section opens and its contents are visible. | Not run |
| M03 | Lesson and answer | Open a lesson, submit an answer and follow the next step. | Feedback appears and the app responds to the answer. | Not run |
| M04 | Review | Submit an incorrect lesson answer, then open «Повторение». | The mistake is available for review. | Not run |
| M05 | Progress persistence | Complete a step, reload the same file in the same browser profile. | The saved progress is still visible. | Not run |
| M06 | Backup and restore | Export a copy in «Мои данные», change a test value, then restore the copy. | Backup downloads and restoring it replaces the current saved progress. | Not run |
| M07 | Practice ticket | Open a ticket, complete its fields and submit it. | Results and feedback appear after submission. | Not run |
| M08 | Exam timer | Start a mock exam, leave and return, then inspect the timer. | The elapsed time is reflected when returning. | Not run |
| M09 | Offline use | With the file already saved locally, disconnect the network and open it. | The interface and study content load without network access. | Not run |
| M10 | Narrow display | Open the app on a phone or use browser responsive mode. | Navigation and content remain usable without hidden controls or unintended horizontal overflow. | Not run |

## `> RESULT RECORD_`

For each manual test, record: **test ID, date, device, OS, browser and version, actual result, status, and any screenshot or issue link**. Use a copy of progress data for restore tests because restoration replaces current data.

## `> LIMITATIONS_`

The completed checks establish only the specific facts recorded above. They do not demonstrate successful operation in a browser, accessibility compliance, security, correctness of educational content, or macOS application behaviour.
