# Task-automater ("Task Automator" — record a website once, replay it by itself)

> **For any AI assistant reading this:** this file is the map. Read it fully, then go straight to the file named in the tables. Do NOT scan the whole repo to "figure out what this is" — it is 7 Java files. **This is the most reused repo of the family: its code is copied into two other apps at build time by scripts that depend on exact file names, class names and even exact lines of text.** Read "Contract with the host apps" before changing anything.

Last verified: 2026-12-10, by reading the source, both merge scripts and CI. Nothing was built or run in that pass. All 7 text anchors listed in the contract were checked against the current `BrowserActivity.java` and all still match.

## What this is
A native Android app (Java, AppCompat + Material 3, no Kotlin, no Compose, no JS framework). You give it a website address, it opens the site in a built-in browser (a WebView) and **records** what you tap and type. Later it **replays** those steps by itself in a brand-new browser session (no cookies, no login). Downloads that the site starts are caught and saved to the phone's Downloads folder.

The owner uses it to automate a third-party "Apple Music downloader" website for the Music Finder feature. The recorded steps live in a `.task.json` file inside the music-finder-app repo; only the song link changes per run.

## Who uses this repo (3 consumers)
| Consumer | How it uses Task-automater | Glue code (NOT in this repo) |
|---|---|---|
| **This repo, standalone** | Builds as its own APK ("Task Automator", `com.taskautomator`) | `.github/workflows/build.yml` here |
| **music-finder-app** (Capacitor app) | Workflow checks this repo out as `task-automater/`; `merge_automator.py` copies its Java + layouts into the generated Android project | `native/merge_automator.py`, `native/TaskAutomatorPlugin.java` in music-finder-app |
| **Super-listener** (builds Music Plus, React Native) | Workflow checks this repo out as `old-automator`; `link-finder.js` copies it in; `link-runui.js` PATCHES `BrowserActivity.java` to add an animated download screen | `link-finder.js`, `link-runui.js`, `native-finder/TaskAutomatorModule.java`, `TaskAutomatorPackage.java`, `RunOverlay.java`, `runloop.html` in Super-listener |
Both hosts check this repo out by name (`aditya20490/Task-automater`, and `${{ github.repository_owner }}/Task-automater`). Renaming, deleting or privatising this repo breaks both builds. The source here is never modified by them (they edit copies).

## The Music Plus family
Owner GitHub: `aditya20490`. Music Plus (APK `com.mymusic.plus`) is built ONLY by the Super-listener repo's GitHub Action, which checks the others out by name.

| Repo | What it is | Stack | Role in Music Plus |
|---|---|---|---|
| my-music-app | The music player | RN (Expo 54) + Kotlin | Base app: `App.js` becomes `MusicApp.js`, `src/` copied, then patched |
| Super-listener | Music Plus build repo | JS build scripts + RN screens + Kotlin/Java | Assembles everything; the only repo that outputs Music Plus |
| music-finder-app | Standalone Music Finder | Capacitor (HTML/JS) + Java | Only reused: `www/task/apple-music.task.json`, `COUNTRY_LIST` in `www/index.html` |
| **Task-automater** (this) | Browser-step recorder/replayer | Native Android, Java | Whole engine copied in (layouts renamed `ta_*`), wrapped by `TaskAutomatorModule` |
| VocalSplitter | Vocal/instrumental splitter | Kotlin + Compose + ONNX | Engine copied as-is, UI replaced; also powers Karaoke |
| voice-studio | Voice cloner (Chatterbox) | Kotlin + Compose + ONNX | Engine copied as-is, two UI files replaced |
| audio-tag-editor | Tag editor web page | HTML/JS | Packed into a JS string in Music Plus |

## Repo layout (every file)
```
.github/workflows/build.yml     CI (standalone APK only; runs on every push to main AND on "Run workflow")
build.gradle                    AGP 8.1.4, Google + Maven Central
settings.gradle                 rootProject "TaskAutomator", includes ':app'
gradle.properties               AndroidX on, nonTransitiveRClass, 2 GB heap
app/build.gradle                namespace/appId com.taskautomator, compileSdk/targetSdk 34, minSdk 24, v1.0 (code 1),
                                deps: appcompat 1.6.1, material 1.11.0, recyclerview 1.3.2
app/src/main/AndroidManifest.xml  Permissions, 4 activities, FileProvider
app/src/main/java/com/taskautomator/
  MainActivity.java      Home: project list, New project, Import, Downloads button
  ProjectActivity.java   One project: step list, Run / Re-record / Edit / Export / Delete
  BrowserActivity.java   The WebView screen, two modes: "record" and "run" (the heart of the app)
  RecorderBridge.java    JavaScript <-> Java bridge + the injected recorder/replayer script
  DownloadsActivity.java The in-app Downloads list
  ProjectFile.java       Project <-> shareable .task.json
  Data.java              7 helper classes: Project, ProjectStore, DownloadItem, DownloadStore, FileSaver, Downloader, UiUtil
app/src/main/res/layout/   activity_main, activity_project, activity_browser, activity_downloads, item_project, item_step, item_download
app/src/main/res/values/   themes.xml (colors ta_* + style Theme.TaskAutomator), strings.xml (only app_name)
app/src/main/res/xml/file_paths.xml  FileProvider path: external Download/
app/src/main/res/drawable/ic_launcher.xml  vector icon
README.md                This file
```
No Kotlin, no tests, no linter, no Gradle wrapper (CI installs Gradle 8.4 itself). About 1,950 lines of Java.

## How the standalone build works (`.github/workflows/build.yml`)
Triggers: **every push to `main`** and manual "Run workflow". JDK 17, Android SDK (platform 34, build-tools 34.0.0), Gradle 8.4, `gradle assembleDebug --no-daemon`. Uploads the APK as workflow artifact `TaskAutomator-APK` and publishes a GitHub Release tagged `build-<run number>` with `app-debug.apk` (a debug build, no signing secrets). Because it triggers on push, each commit creates a release.
Host apps do NOT use this build; they only take the source files.

## Screens and what the user can do
1. **Home (`MainActivity`)**: list of saved projects (name, URL, step count, date). Buttons: New project (dialog asks name + website URL, then opens the browser in record mode), Import (pick a `.task.json`, max 10 MB), Downloads.
2. **Project (`ProjectActivity`)**: every step shown as readable text with its selector and delay. Per step: delete (X); tap a "type" step to edit the typed text (not for password steps). Buttons: Run, Re-record (replaces all steps once the new recording is finished), Edit (name/URL), Export (writes `<name>.task.json` into the phone's Downloads), Delete, Back.
3. **Browser (`BrowserActivity`)**: top bar with project name and a badge (`● REC` or `▶ RUN`), progress bar, status line, the WebView, bottom buttons. Record mode: "Finish & save" / "Cancel" (asks before discarding). Run mode: "Stop", which becomes "Close" when done. The screen stays on while open. Back button goes back in the page, otherwise acts like Cancel/Stop/Close.
4. **Downloads (`DownloadsActivity`)**: list with live progress (refreshes every 700 ms). Tap a finished file to open it; X to remove from the list or delete the file too; "Clear" removes finished and failed entries (files stay).

## Where is feature X?
| Feature | File | Notes |
|---|---|---|
| Open site in record/run mode, intent extras | `BrowserActivity.onCreate` | Extras: `mode` (`"record"` or `"run"`), `projectId`; record also takes `name`, `url` for a new project. Missing/empty project URL gives toast "Project not found" and closes. |
| WebView settings, popup windows, file chooser | `BrowserActivity.setupWebView` | JS + DOM storage on; user agent has `; wv` removed so sites treat it like normal Chrome; `onCreateWindow` keeps popups inside the app and loads their http(s) URL into the main view. |
| Clean session on every start | `BrowserActivity.cleanSession` | Removes all cookies, WebStorage, cache, history, form data, then loads the URL. |
| Download handling | `BrowserActivity.startDownload` (called by the WebView download listener) | `blob:` via an injected XHR then `AndroidBridge.saveDataUrl`; `data:` URLs decoded directly; everything else `Downloader.http`. |
| Saving files to Downloads | `Data.java` `FileSaver` | Android 10+: MediaStore Downloads (no permission). Older: public Downloads folder + FileProvider, `" (n)"` appended if the name exists. |
| The HTTP downloader + its list entries | `Data.java` `Downloader`, `DownloadItem`, `DownloadStore` | Own `HttpURLConnection` loop (no Android DownloadManager), follows up to 6 redirects by hand re-reading cookies each hop, sends cookie/User-Agent/Referer. No resume. Status `downloading` / `done` / `failed`. |
| Finish / cancel recording | `BrowserActivity.finishRecording`, `confirmCancelRecording` | Zero steps recorded: toast "Nothing recorded yet" and keeps recording. New project then opens `ProjectActivity`. |
| Replay engine (Java side) | `BrowserActivity.startReplay`, `scheduleNext`, `runNext`, `runStepNow`, `stopReplay` | See "How replay works". |
| Recording + replay JavaScript | `RecorderBridge.injectScript()` | One big JS string. Defines `window.__TA_do(step)` and the capture-phase recording listeners. |
| JS-callable methods | `RecorderBridge` `@JavascriptInterface`, exposed as `AndroidBridge` | `isRecording`, `onAction`, `stepActing`, `stepDone`, `saveDataUrl`, `tapAt`. |
| Project save/load | `Data.java` `Project`, `ProjectStore` | SharedPreferences file `projects`, key `list`, one JSON array string. |
| Task file import/export | `ProjectFile.java` | See "Task file format". |
| Add/edit project dialogs, URL normalising | `Data.java` `UiUtil` | `normalizeUrl` adds `https://`; needs a valid host. |
| Colors / theme | `res/values/themes.xml` | Dark. Colors `ta_bg`, `ta_card`, `ta_stroke`, `ta_text`, `ta_sub`, `ta_accent`, `ta_danger`, `ta_rec`. |

## The task file format (a `.task.json`)
Produced by `ProjectFile.toBytes`, read by `ProjectFile.parse`:
```
{ "format": "task-automator", "version": 1, "exported": <ms>,
  "project": { "id", "name", "url", "created", "steps": [ ...step objects... ] } }
```
`parse` also accepts a bare project object. It requires a non-empty `url` and a `steps` array (else "Not a task file") and ALWAYS assigns a new random `id`. The file `www/task/apple-music.task.json` in music-finder-app is exactly this format.

Step objects (`type` decides the rest; every step also has `wait` in ms):
| type | fields | what replay does |
|---|---|---|
| `click` | `selector`, `tag`, `text`, `xr`, `yr`, `sy` | Finds the element, waits until it is visible and still, scrolls it to the middle, then sends ONE real finger tap (a synthetic touch event through the WebView). `xr`, `yr`, `sy` (click position and scroll) are recorded but NOT used by replay. |
| `type` | `selector`, `value`, `label`, `secret` | Focuses the field, sets its value through the native value setter, fires `input` and `change` events. |
| `select` | `selector`, `value` | Sets the value, fires `change`. |
| `key` | `key` (only `Enter`), `selector` | Submits the field's form (`requestSubmit`), or dispatches Enter key events if there is no form. |
| `file` | `paths`, `names` | Not a real step: a marker. When the page opens a file chooser during replay, the next unused `file` step's saved files are handed to it. `paths` are app-private paths on the recording phone, so exported tasks with `file` steps do not work on another phone. |

## How recording works
`RecorderBridge.injectScript()` adds capture-phase listeners for `click`, `input`, `change`, `keydown` (Enter) to the page. Each calls `AndroidBridge.onAction(json)`; the step list lives in Java (`RecorderBridge.steps`), not in the page, so it survives page loads. The script is re-injected on every `onPageFinished` (guarded by `window.__TA_ATTACHED`).
- Selector (`sel()`): walks up to 8 levels; stops early at an element with an `id` (ids containing 4+ digits are ignored); otherwise tag plus one attribute from `data-testid, data-test, data-id, name, aria-label, placeholder, title` or a "good" class (short, no 3+ digit run, not starting `active/focus/hover/open/show/selected/ng-/js-/is-/has-`) plus `:nth-of-type`. Joined with ` > `.
- Also stored: element `tag` and visible `text` (innerText/value/aria-label/title/placeholder, whitespace collapsed, 50 chars) for a fallback lookup.
- `wait` = time since the previous action, clamped to 300 ms to 30 s. Typing fires many events, so consecutive `type` steps on the same selector collapse into one (latest value, first wait).
- **Password fields: the typed value IS stored in plain text** in the step (`secret: true` only hides it in the Project screen). Exported `.task.json` files therefore contain it.

## How replay works
1. `onCreate` (run mode): `cleanSession`, load the project URL, `startReplay()`, first step scheduled after 3 s.
2. `runNext` waits while a page is loading (up to 30 s; the code comment says 15), then takes the next step, shows "Running step N of M", resets the "acted" flag and calls `runStepNow` which injects the script and calls `window.__TA_do(step)`.
3. In the page, `__TA_do` looks for the element every 500 ms, up to 80 tries (about 40 s). Lookup = `document.querySelector(selector)`, else first element of the same `tag` whose text equals the recorded `text`. It must be enabled and visible, and must keep the same position for 800 ms. For clicks it then scrolls to center, waits 1 s, checks nothing covers it (`elementFromPoint`), and taps through `AndroidBridge.tapAt`. If something keeps covering it, it retries and only on the very last try falls back to a plain `el.click()`.
4. Step finished: `stepDone(ok)` (or `tapAt` calls the listener itself) then Java schedules the next step after **at least 4 s** (`STEP_GAP_MS = 4000`): `max(4000, min(next step's wait, 30000))`. So the recorded `wait` can only make a gap LONGER than 4 s.
5. If the page navigates while a step has not acted yet (`stepActing` not called), `onPageFinished` re-runs that step on the new page. A 60 s watchdog per step marks it failed and moves on.
6. End: "Done · all N steps ran" or a warning with the count of steps that could not find their element; button becomes "Close". Stop button: "Stopped by you."
Limits: only the top document is searched (no iframes, no shadow DOM); no CAPTCHA solving (a person must do it in the open browser screen); no conditionals or loops.

## Contract with the host apps (do not break without asking)
Both merge scripts live in OTHER repos and copy this source into a generated Android project. If this repo changes in a way they do not expect, that app's build fails (Music Finder, and Music Plus's Finder step is a hard failure: `link-finder.js` is "hard", see Super-listener README).

**A. What the scripts copy (so keep to it)**
- Java: only `*.java` files directly inside `app/src/main/java/com/taskautomator/` (no sub-folders, no Kotlin). The first line must stay `package com.taskautomator;` (they insert `import <hostPackage>.R;` after it). Every `R.layout.<name>` is rewritten to `R.layout.ta_<name>`, so layout names must be written as plain `R.layout.xxx` literals.
- Resources: ONLY `res/layout/*.xml` (copied as `ta_<name>.xml`) and `res/values/themes.xml` (copied as `ta_themes.xml`). Nothing else is copied: no `strings.xml`, `file_paths.xml`, drawables, menus, dimens, new value files. **Today the layouts use hard-coded text and no `@string/@drawable` references; keep it that way**, or a host build fails with "resource not found".
- `R.color.ta_*` and the style `Theme.TaskAutomator` must stay defined in `themes.xml` (hosts' manifest entries reference `@style/Theme.TaskAutomator`).
- The four activities `com.taskautomator.MainActivity`, `ProjectActivity`, `DownloadsActivity`, `BrowserActivity` are written into each host manifest BY NAME inside the merge scripts. A new Activity here is NOT registered in the hosts and would crash there (`ActivityNotFoundException`) until both scripts are updated. `BrowserActivity` needs `windowSoftInputMode=adjustResize` and the `configChanges` list (kept in the scripts).
- Libraries: hosts get `material:1.11.0` and `recyclerview:1.3.2` (Music Plus also `appcompat:1.6.1`). A new dependency here must be added to both scripts.
- Permissions: INTERNET, and `WRITE_EXTERNAL_STORAGE` with `maxSdkVersion=28`. The FileProvider authority `${applicationId}.fileprovider` is used by `FileSaver` on Android 9 and older; Music Plus always writes its own `ta_file_paths.xml` (Download/) and adds a provider only if the manifest has none; music-finder-app relies on Capacitor's own provider.
- Do not add Application-class code or `AndroidManifest` meta-data that the scripts cannot copy.

**B. Package-private / internal API the host bridges call** (`TaskAutomatorPlugin.java` in music-finder-app, `TaskAutomatorModule.java` in Super-listener; they live in package `com.taskautomator` on purpose)
- `ProjectFile.parse(String)` returns a `Project`; `Project.id` (String) and `Project.steps` (a `JSONArray` of `JSONObject`) must stay writable fields; `Project.steps.length()`.
- `new ProjectStore(Context).save(Project)`.
- `BrowserActivity` started with extras `mode="run"` and `projectId`. The bridges use the fixed id `music-finder-run`.
- Classes `MainActivity` (home) and `DownloadsActivity` started by class.
- Step JSON field names `type`, `selector`, `value`, `secret` (bridges look for the `type` step whose `selector` is `#id_url`, else the first non-secret `type` step, and overwrite its `value`).
- Music Plus's `RunOverlay.java` also reads `DownloadStore.all(Context)` and `DownloadItem` fields `time`, `name`, `status` (`"done"`, `"failed"`, anything else = running), `size`, `done`.

**C. Text anchors that Super-listener's `link-runui.js` searches for in `BrowserActivity.java`** (exact text, including spaces and line breaks). If any is missing the script prints "could not be linked" and Music Plus keeps the plain run screen (the build does NOT fail, but the animation is lost):
1. `private int failedSteps = 0;`
2. `bridge = new RecorderBridge(webView);`
3. a line matching `statusText.setText("Starting…");` (any text starting "Starting")
4. `statusText.setText("Running step " + shown + " of " + total);`
5. `            secondaryBtn.setText("Close");` then `            return;` then `        }` then a blank line then `        // wait while a page is still loading` (inside `runNext`, the "all steps done" branch)
6. `        statusText.setText(msg);` then `        secondaryBtn.setText("Close");` (inside `stopReplay`)
7. `    protected void onDestroy() {` then `        handler.removeCallbacksAndMessages(null);`
The injected code also uses these names: `project`, `recordMode`, `secondaryBtn`, `failedSteps`, `shown`, `total`, `msg`, `handler`. Keep them. (The animation screen has 7 labelled stages but the recorded task has 5 steps; that mismatch is in Super-listener and is harmless.)

**D. Music Plus extras**: `link-finder.js` also inserts `TaInsets.apply(this);` after every `setContentView(R.layout.ta_xxx);` line (pads the screen for the status bar and keyboard on newer Android). Keep `setContentView(R.layout.xxx);` as a single statement on one line in each activity. Music Finder's merge does not do this.

## Gotchas / fragile points
- **Every session wipes app-wide WebView data.** `cleanSession` calls the global `CookieManager` and `WebStorage`, so in a host app it also clears cookies/local storage of the host's own WebViews (Capacitor's page, Music Plus's tag editor if it uses storage). Fine today; keep in mind before adding features that rely on WebView storage in a host.
- **Typed passwords are saved and exported in plain text** (see recording). Tell the owner not to record logins into shared task files.
- `AndroidBridge` is exposed to every page the WebView loads, including third-party sites; it can save files to Downloads (`saveDataUrl`). Acceptable for this use, but do not add more powerful methods to it lightly.
- Speed: a task takes roughly 3 s + (4 s or more per step) + page loading. Lowering `STEP_GAP_MS` makes it faster but less reliable; it also affects Music Plus.
- The Apple Music downloader task depends on a third-party site's element ids; if that site changes, re-record and replace `www/task/apple-music.task.json` in music-finder-app (see its README).
- Because the host bridges save the run under the fixed id `music-finder-run`, that project shows up in the Task Automator home list in the host app under the task's own name, and each run overwrites it.
- `Downloader` has no resume or retry. A download killed with the app stays "downloading" until the Downloads screen is next opened, which then marks it `failed` with "Interrupted".
- Standalone manifest has `usesCleartextTraffic="true"` (plain http sites work); the host apps' manifests are not changed by the merge scripts, so use https URLs for tasks that must run in a host.
- `strings.xml` only holds `app_name` and is not even used by the manifest (it uses a literal label). Safe to ignore.
- No tests exist. Any change can only be verified by running the GitHub Action and installing the APK.

## Safe-change recipes
- **Change wording/colors of the standalone screens:** edit the layout XML or `themes.xml` (keep hard-coded text, no new resource types).
- **Make steps faster/slower:** `STEP_GAP_MS` (and the 3000 start delay in `startReplay`) in `BrowserActivity.java`.
- **Make element lookup more or less patient:** `MAX = 80`, `GAP = 500` inside the JS string in `RecorderBridge.injectScript()`.
- **Add a new step type:** record it in the `injectScript` listeners, replay it in `act()` inside `__TA_do`, add a label in `ProjectActivity.titleOf`. Existing task files stay valid because unknown fields are ignored.
- **Anything that adds a file type, Activity, dependency or resource type:** also update `merge_automator.py` (music-finder-app) and `link-finder.js` (Super-listener), and check anchors in section C.

## Working with the owner
Aditya (GitHub `aditya20490`) builds only through GitHub Actions and installs APKs from Releases. He is a student with no coding background who builds these apps by prompting AI, so: name the repo and the exact file path for every change, give the COMPLETE file (not snippets) written out in the chat, never send files as attachments, and explain what changed in plain English. For manual steps (buttons to press, settings to change), give short, casual, step-by-step instructions. Before any change here, say plainly whether it can affect Music Finder or Music Plus (see the contract). Never paste secrets or API keys from any repo into chats or docs.
