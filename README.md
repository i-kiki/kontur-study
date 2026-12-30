<p align="center">
  <img src="assets/kontur-banner.svg" alt="Kontur: a personal cryptography study companion" width="100%">
</p>

<p align="center"><b>An offline study companion for a cryptography exam.</b><br>Built as a personal learning project, one lesson at a time.</p>

<p align="center">✦ &nbsp; STUDY &nbsp; / &nbsp; PRACTICE &nbsp; / &nbsp; REPEAT &nbsp; ✦</p>

## `> ABOUT_`

**Kontur** is a Russian-language study app created for personal exam preparation. It brings lessons, practice questions and exam rehearsal into one place, with a dark interface designed for focused study.

The content and study schedule reflect a particular course and exam. They are intended as learning aids and may need to be adapted or verified for another syllabus.

## `> WHAT'S INSIDE_`

- **Study dashboard** — see progress and find the next step.
- **15 courses and a daily plan** — work through topics in a structured order.
- **Review** — return to mistakes and practise explaining answers aloud.
- **Practice tickets** — try 12 study variants with answer checking.
- **Exam rehearsal** — practise with a timed mock exam and review the results.
- **Achievements** — keep track of learning milestones.
- **Data backup** — export and restore progress from the app's data section.

## `> GET STARTED_`

The interface and learning materials are in Russian. Choose the version that works for you:

### `01 / macOS app`

**Requirements:** a Mac with Apple Silicon and macOS 13 or later, as specified in the original app bundle. This build has not yet been tested for this release.

1. Open the **Releases** section of this repository.
2. Under **Assets**, download **`Kontur-Mac.zip`**. If the file is not there yet, the macOS release has not been published.
3. In Finder, double-click the ZIP to extract it.
4. Open **`Контур.app`**, then choose **«План по дням»** to start studying.

macOS may show a security warning depending on the app's signing and notarization status. If the app does not open, you can use the browser edition below.

### `02 / Browser edition`

1. At the top of this repository, select **Code → Download ZIP**.
2. Extract the ZIP on your computer.
3. Open the extracted folder and double-click **`index.html`** to open it in a browser.
4. Choose **«План по дням»** to start studying.

The browser edition is a standalone HTML file intended to run locally without an internet connection or a build step. Browser behaviour still needs hands-on testing. On GitHub, `index.html` is shown as source code; download it to use the app locally.

## `> YOUR PROGRESS_`

The macOS app and browser edition keep progress separately. Browser data may be lost if it is cleared, and it is not automatically shared between browsers or devices.

To back up or transfer progress:

1. In the version you currently use, open **«Мои данные» → «Скачать копию»**.
2. Save the downloaded backup file.
3. In the other version, open **«Мои данные» → «Восстановить»** and select that file.

Restoring a backup replaces the current progress in the destination. The transfer process is described by the app but has not yet been tested for this release.

The repository contains the standalone HTML edition; the macOS wrapper's source code was not included in the supplied project.

## `> BUILT WITH_`

`HTML` &nbsp; `CSS` &nbsp; `JavaScript` &nbsp; `Browser local storage`

## `> TESTING_`

See [TESTING.md](TESTING.md) for completed static checks and a manual test plan. Browser and macOS behaviour still need hands-on verification.

## `> PROJECT NOTE_`

This is a personal study project created with AI assistance. It is not a substitute for official course materials or professional cryptographic software.

<p align="center"><sub>Made for learning, curiosity and one more attempt. ✦</sub></p>
