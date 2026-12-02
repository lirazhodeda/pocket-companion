# Pocket Companion — build brief for Codex

> **How to use this file:** give it to Codex (OpenAI Codex, in the cloud or the local CLI, since it can create files and run the build) and say:
> *"Build these apps for me, following this brief. Start with Phase 1 and check in with me after each phase."*
>
> **Note on where Codex runs:** Codex cloud works on a GitHub repo, so create a repo first and paste or upload this brief into it (for example as `BRIEF.md`). The local Codex CLI can instead work directly on files in a folder on your Mac, with no repo needed.
>
> It describes two personal apps for the **Pocket AI recorder** (heypocketai.com): an **Android phone app** and a **Mac app**, sharing one codebase. Everything runs on your own devices. There is no server to host. No GitHub is needed with the local CLI; Codex cloud needs a repo.

---

## 1. What you're building (the short version)

A private companion for your Pocket recorder, on the phone and the Mac:

- **Every meeting in one place.** Summary, transcript (speakers and times), action items and audio, grouped by day and searchable.
- **Ask your meetings.** Ask any question ("what did we agree with X?", "what's still open from last week?") and ChatGPT or Claude answers from your meetings, with numbered sources you can tap.
- **Tasks.** Every action item from every meeting, plus your **Google Tasks** list side by side. Send items to Google, tick them off, add notes.
- **Calendar.** Today's meetings, which ones were recorded, and a "brief me" button before each one.
- **Control the Pocket.** Start and stop recording on the Pocket device from the app, a widget or the Mac (over Bluetooth).
- **Record on the Mac.** Record a Zoom, Meet or Teams call (your mic plus the Mac's sound). The app notices when a call starts and offers to record.
- **Dashboard** home screen and **home-screen widgets** on Android.
- **Two languages, two themes.** English and Hebrew (or any right-to-left language), light and dark.

---

## 2. What the owner needs before starting

| Need | Why | Where |
|---|---|---|
| A Mac with **Android Studio** | Builds both apps. Its bundled Java (JBR) is enough. | developer.android.com/studio |
| An **Android phone** with USB debugging (or just copy the APK) | Install the phone app | Phone Settings › Developer options |
| **Pocket API key** (read access) | Reads recordings, transcripts and summaries | Pocket app › Settings › Developer. Reading works on the free plan; *uploading* needs a write key, which is a paid plan. |
| **AI provider**, at least one | Answers questions | ChatGPT sign-in (uses a Plus/Pro plan), or an **OpenAI API key**, or a **Claude API key** (console.anthropic.com, pay-per-use; a Claude Pro subscription can't be used by other apps) |
| A **Google Cloud project** (free) | Google Tasks, Calendar and Drive sync | console.cloud.google.com (setup in §9) |
| *(Optional)* **Xcode Command Line Tools** | The Mac recorder helper (Swift) | `xcode-select --install` |
| *(Optional)* The Pocket's **16-character Bluetooth session key** | Start/stop the device from the apps | See §8. Skip this feature if you don't have it. |

**Secrets go in a `.env` file next to the project** (never in code, never committed):
```
POCKET_API_KEY=...
POCKET_DEVICE_KEY=...           # optional, Bluetooth
GOOGLE_DESKTOP_CLIENT_ID=...    # Mac app Google sign-in
GOOGLE_DESKTOP_CLIENT_SECRET=...
```
The build reads `.env` into generated config (Android `BuildConfig` / a generated Kotlin object for the Mac). Settings screens can override any of these at runtime. On Android, store keys encrypted (Android Keystore).

---

## 3. Tech stack and project layout

- **Language:** Kotlin everywhere.
- **Android:** Jetpack Compose + Material 3, Navigation Compose, WorkManager (background sync), Glance (widgets), OkHttp + kotlinx.serialization, minSdk 26+.
- **Mac:** Compose Multiplatform for Desktop. Package with `jpackage` into a real `.app` with a Gradle task that installs it into `/Applications`.
- **Mac recorder helper:** a small Swift command-line tool (`pc-recorder`) built with `xcrun swiftc` during the Gradle build and bundled as an app resource.
- **Shared code:** the Mac module compiles a list of files straight from the Android module's source folders (data models, Pocket API, AI clients, retrieval, Google Tasks, sync engine, voice-command detection). Keep those files free of Android imports.

```
PocketCompanion/
  app/                      # Android app
    src/main/java/<pkg>/
      data/   Models, PocketApi, Repository, GoogleTasks, CalendarLink, LabelStore, SettingsStore, PocketDevice (BLE)
      ai/     AiService, LlmClients (OpenAI / ChatGPT sign-in / Claude), Retrieval, Transcriber
      sync/   SyncEngine (merge), DriveSync, SyncWorker
      record/ PhoneRecorder, PocketControl
      agent/  VoiceCommands (optional agent)
      ui/     screens + theme
      widget/ Glance widgets
  desktop/                  # Mac app (Compose Desktop)
    src/main/kotlin/<pkg>/desktop/  Main, screens, MacRecorder, MeetingWatcher, GlassPrompt, FloatingRecorder, Store
    recorder/main.swift     # pc-recorder helper
  signing/                  # Android release keystore — BACK THIS UP
  .env                      # secrets (git-ignored)
```

**Signing:** create one release keystore in `signing/` and sign every build with it, so new APKs install over old ones and keep data. Losing it means uninstalling and losing local data.

---

## 4. Data model (shared)

```kotlin
@Serializable data class Recording(
  val id: String, val title: String, val durationSec: Int, val state: String,   // "completed" when ready
  val language: String?, val recordingAt: String?, val createdAt: String?, val updatedAt: String?,
  val tags: List<String> = emptyList(), val folderId: String? = null,
  val summaryMarkdown: String? = null, val actionItems: List<ActionItem> = emptyList(),
  val segments: List<Segment> = emptyList(),             // transcript lines: speaker, start, end, text
  val detailVersion: String? = null,                     // when details were last fetched
)
@Serializable data class ActionItem(val title: String, val dueDate: String? = null, val done: Boolean = false)
@Serializable data class Segment(val speaker: String?, val start: Double, val end: Double, val text: String)
```

Local-only state (kept by the app, since Pocket's API is read-only for these):
- **Edits:** renamed titles, hidden (trash), archived, "this is a voice command" or "this is a meeting" overrides.
- **Ticks:** which action items you've marked done (key = `recordingId|itemTitle`).
- **Labels:** built-ins Work and Personal, plus your own, per recording.
- **Google mapping:** action-item key → Google task id, so ticks sync both ways.
- **Local recordings:** phone and Mac recordings, and imported past meetings. Use ids prefixed `local:` so they never clash with Pocket ids.

---

## 5. Pocket public API

Docs: https://docs.heypocketai.com/docs/api. Base: `https://public.heypocketai.com/api/v1`, header `Authorization: Bearer <POCKET_API_KEY>`.

| Call | Use |
|---|---|
| `GET /public/recordings?page=&limit=100` | List (paginate until empty) |
| `GET /public/recordings/{id}?include_transcript=true&include_summarizations=true` | Details: summary, action items, transcript |
| `GET /public/recordings/{id}/audio-url?expires_in=3600` | Signed audio URL for the player |
| `GET /public/folders` | Folders (nested) |
| `POST /public/recordings/upload-url` then PUT the file | Upload audio (needs a **write** key, a paid plan; handle 403 with a clear message) |

**Polling, no webhooks** (webhooks would need a public server):
- every 30 s while the app is open
- every 15 min in the background (WorkManager)
- every minute while a recording is still processing

Notify when a new summary is ready. Only fetch details when `updatedAt` changed.

> Pocket also offers its own MCP connector for Claude and ChatGPT. That's separate from these apps.

---

## 6. Features: phone app (Android)

**Navigation:** bottom tabs Home (dashboard) · Recordings · Ask · Actions · Calendar · Settings. A floating Record button lives on the Recordings tab.

1. **Dashboard (Home)**
   - Greeting, Pocket battery and date, and a Record/Stop pill (Bluetooth).
   - Stats strip: meetings today, recordings this week, open tasks, minutes to the next meeting.
   - Ask box with suggestion chips.
   - **Up next:** next calendar meeting with a countdown, "Last time: …" from the latest matching recording, and an **Open meeting brief** button that asks the AI to prepare you.
   - Today's schedule, marked Recorded / Not recorded / Brief.
   - **Tasks:** your chosen Google Tasks list (whole list), about 5 rows visible with the rest scrolling inside. Tick off, or add a task.
   - **Recent recordings:** about 5 visible, scrolling, with label dot, time, 2-line summary and action count.
2. **Recordings**
   - Grouped by day, with search across titles, summaries and transcripts, label filters, trash and archive.
   - **Swipe right → label Work, swipe left → label Personal.** Physical direction, so it works the same in RTL. The other label is removed and custom labels stay.
3. **Recording detail:** summary (rendered markdown), transcript with speakers and times, action items (tick, send to Google Tasks), audio player, share, rename, labels, "Ask about this meeting".
4. **Ask**
   - Chat threads; scope: all / last 7 days / 30 days / one meeting.
   - Answers in the question's language, with numbered sources `[n]` that open the meeting. See §7 for how context is built.
5. **Actions**
   - Every action item, grouped by meeting or date.
   - A Google Tasks section: pick the list, add, edit (title, notes, due), complete, delete.
   - Opening a task from a widget lands here with its editor open.
6. **Calendar**
   - Device calendars through CalendarContract (no Google API needed on Android). Pick which calendars to show.
   - Views: day (the default), week and month. Swipe left or right between days and months.
   - Each event links to its recording when one exists.
7. **Phone recording:** record with the phone mic and transcribe (OpenAI Whisper with an API key, or upload to Pocket with a write key).
8. **Widgets (Glance)**
   - **Pocket Record:** transparent. Taps start and stop the Pocket over Bluetooth.
   - **Latest summary:** the newest meeting.
   - **Dashboard**, resizable (default 4×5):
     - header with a Record pill
     - next meeting card
     - Google Tasks list, about 5 rows visible with the rest scrolling. Tick a task done (if Google can't be reached in the background, queue it and finish it when the app next opens). Tap a task to open it in the app. A **+** opens a small sheet over the home screen to add a task.
     - recent recordings, scrolling
9. **Settings:**
   - Pocket key, AI provider and model, answer language, app language (English or Hebrew), theme (Classic or V2, light or dark)
   - Google account and task list, calendars, Bluetooth device key, Drive sync on/off

**Hebrew/RTL:** follow the system layout direction. In text fields and task notes use `TextDirection.ContentOrRtl` / `ContentOrLtr`, so each line follows what's typed in it. An empty field starts on the side of the task's language.

---

## 7. Ask: how the AI gets context (important)

A meeting library grows into the hundreds, so don't just send "the latest N":

1. **Index of every meeting in scope:** one line each, `[n] yyyy-mm-dd — title`, numbered newest first. The model then knows everything exists.
2. **Summaries and action items**, ranked by relevance:
   - Keywords: title matches weigh most, then summary and action items, then transcript hits.
   - If the question names a year or a month, in English or Hebrew, meetings from then get a boost.
   - Fill about 75% of the budget, best matches first, then the newest.
3. **Transcripts** (or excerpts around keyword hits) for the best matches, until the budget is used (about 140k characters for all meetings, more for a single meeting).
4. **System prompt:** answer only from the provided meetings, cite `[n]`, say when it isn't there, reply in the question's language.

**Providers:**
- OpenAI Chat Completions with an API key.
- **ChatGPT sign-in:** OAuth into the user's ChatGPT plan, as the Codex CLI does. Optional, and more fragile.
- **Anthropic Messages API** with a Claude API key.

Let the user pick the model.

---

## 8. Pocket device over Bluetooth (optional, unofficial)

The Pocket accepts a few ASCII commands over BLE. **This is reverse-engineered and unofficial: only ever send these commands.** Anything touching firmware, Wi-Fi or storage could brick the device.

- Service `001120a0-2233-4455-6677-889912345678`. Write commands to characteristic `001120a2-…-889912345678`; replies are notifications on `001120a3-…-889912345678` (enable CCCD `00002902-0000-1000-8000-00805f9b34fb`).
- Handshake: `APP&SK&<16-char session key>` → reply `MCU&SK`.
- Start `APP&STA` → `MCU&STA` · Stop `APP&STO` → `MCU&STO` · Battery `APP&BAT` → `MCU&BAT…` · Firmware `APP&FW` → `MCU&FW…`.
- **Android:** BluetoothGatt, with runtime BLUETOOTH_SCAN/CONNECT permissions. Scan for the device, connect, handshake, command, disconnect. Time out after about 15–20 s.
- **Mac:** CoreBluetooth inside the Swift helper (`pc-recorder pocket start|stop <key>`), with `NSBluetoothAlwaysUsageDescription` in Info.plist.
- Only one device can hold the Pocket at a time. If the phone's official Pocket app is connected, the Mac may not reach it, so always time out with a friendly message.
- The **session key** is specific to each device. If you can't obtain it, skip this whole section; everything else works without it.

---

## 9. Google setup (one time, about 10 minutes, free)

In console.cloud.google.com:
1. Create a project and enable the **Google Tasks API**, **Google Calendar API** and **Google Drive API** (the Gmail API only if you add the optional agent).
2. **OAuth consent screen:** External, in Testing mode. Add your own Gmail as a test user (no Google review is needed for yourself).
3. **Credentials:**
   - **Android OAuth client:** your package name plus the SHA-1 of the release key in `signing/` (`keytool -list -v -keystore signing/release.jks`). Android signs in through Google Identity `AuthorizationClient`, with no client secret.
   - **Desktop app OAuth client** for the Mac: put its ID and secret in `.env`. The Mac signs in with a loopback redirect (`http://127.0.0.1:<port>`) in the browser and stores the refresh token.
4. Scopes: `https://www.googleapis.com/auth/tasks`, Calendar read-only, and `drive.file` (only files the app creates).

---

## 10. Sync between phone and Mac (through Google Drive)

- The app creates a Drive folder (for example "Pocket Companion Sync"). Each device writes **one JSON file** (`android-<id>.json`, `mac-<id>.json`) holding its local state: edits, ticks, labels, Google mapping, local recordings, settings that should follow you.
- Merge on read: each value carries an update timestamp and the newest wins. Lists of objects with an `id` merge per entry, and lists of plain values merge as sets.
- Sync when the app opens, after changes (debounced), and every 15 minutes in the background.

---

## 11. Features: Mac app

**Window:** a left sidebar (or a V2 top bar) with tabs Home · Recordings · Instinct/Commands (optional) · Ask · Tasks · Calendar · Settings. Panels can collapse, and **⌘+ / ⌘− / ⌘0** zoom.

1. **Home dashboard:** greeting, Ask box, Up next with meeting brief, a Google Tasks panel (whole chosen list, scrolling inside, list picker, add) and recent recordings.
2. **Recordings:** list plus detail, with filters (date range, label, has action items, source).
3. **Ask:** same as the phone.
4. **Tasks:**
   - **"From meetings" and "Google Tasks" side by side.**
   - **Drag and drop** between them. Meeting → Google sends it to the shown list. Google → meetings returns it to its meeting, or makes a manual task and deletes it from Google.
   - Click a Google task to **open it in place:**
     - editable title
     - a large **notes** box (the task body), autosaving about 0.8 s after you stop typing and again on close
     - due date (quick chips plus a month calendar)
     - an "Open meeting" link when the task came from one
     - Mark done (⌘↩) and Delete with a confirmation
     - Esc closes
     - RTL when the task is in Hebrew, with a button to flip the notes' writing direction
5. **Calendar:** Google Calendar API (read-only), day and week views.
6. **Recording on the Mac** (`MacRecorder` + Swift helper):
   - The helper records **mic + system audio** (ScreenCaptureKit for system audio, AVAudioEngine for the mic), mixes them and exports `.m4a`.
   - It talks to the app over stdout: `ready mic=1 system=1`, `level <mic> <sys>` (5 a second), `warn …`, `error …`, `done <seconds>`. The app sends `stop` on stdin.
   - **Keep the sound levels in their own state flow, separate from the recording state.** Putting levels into the main state redraws the whole app 5 times a second and can make it stop responding.
   - **Timeouts everywhere:**
     - starting: give up after 25 s
     - Bluetooth commands: 20 s
     - saving: 45 s
   - **A "Turn off" control must work in every state:** starting, recording, saving, stuck. Turning off keeps whatever was recorded.
   - Fallback: Java Sound mic-only recording when the helper isn't installed.
   - After recording, either upload to Pocket (needs a write key) or transcribe with OpenAI and summarize with the chosen AI.
   - Alternatively, a "Record with Pocket device" option sends start/stop over Bluetooth instead of recording on the Mac.
7. **Meeting detection** (`MeetingWatcher`):
   - **Calendar:** shortly before or at an event's start, offer to record.
   - **Microphone:** the helper's `watch` mode reports which apps use the mic (CoreAudio process list). When a call app turns it on (Zoom, Meet in a browser, Teams, FaceTime, Slack, WhatsApp, etc.), offer to record. When the call ends, offer Stop & save.
   - The offer is a floating **"liquid glass" pill** at the top of the screen: a transparent, undecorated, always-on-top, non-focusable window with Record / Not now / Turn off.
   - Settings: Off / Ask / Auto. A menu-bar checkbox: "Offer to record meetings & calls".
8. **Floating recorder:** a small draggable glass pill at the top right while recording, with timer, level meter and Stop (Turn off while starting or saving). It can optionally show permanently as a Record button.
9. **macOS permissions:**
   - Info.plist needs `NSMicrophoneUsageDescription`, `NSScreenCaptureUsageDescription` and `NSBluetoothAlwaysUsageDescription`.
   - **Sign the app with a stable self-signed identity** (a script creates "<Name> Local" in the keychain; `installMac` runs `codesign`). With ad-hoc signing, macOS forgets permissions after every build and asks again forever.
   - Add a "Reset permissions" button (`tccutil reset …`).
10. **Logging:** write errors and key events to `~/Library/Application Support/<App>/app.log`, add a window-level exception handler, and log recorder timeouts.

---

## 12. Optional extras the original has

- **Voice commands to an AI agent:** a short Pocket recording starting with a trigger word ("Agent, …") is treated as a command, not a meeting. It's listed separately and emailed to an email-driven agent through the Gmail API. Skip it unless you use such an agent.
- **Importing past meetings** from notes (for example Obsidian or Fireflies exports):
  - A one-off script turns the markdown notes into `Recording` JSON: summary, action items, `local:` ids, duplicates removed.
  - The Mac app merges the file on start, and Drive sync carries it to the phone.
  - Ask then covers years of history.

---

## 13. Design

- **Classic theme:** Material-style.
- **"V2" theme:**
  - background `#F5F6F8`, surface `#FFFFFF`, elevated `#EEF0F4`, lines `#E3E6EE`
  - text `#11131A` / `#525866` / `#8A91A0`, accent `#2546F0` (soft `#EEF2FF`)
  - green `#0E8A55`, amber `#C26D0A`, red `#DC3545`
  - fonts: Inter (UI), Rubik (Hebrew), JetBrains Mono (numbers and times), Newsreader (greeting headline)
  - plus a dark variant
- A floating tab bar on mobile in V2. Rounded cards (12–18 dp), thin borders, little shadow.
- Toggle the theme in Settings (and with ⇧⌘L on the Mac).

---

## 14. Build and run

```bash
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
./gradlew assembleRelease            # → app/build/outputs/apk/release/app-release.apk
~/Library/Android/sdk/platform-tools/adb install -r app/build/outputs/apk/release/app-release.apk
./gradlew :desktop:run               # try the Mac app
./gradlew :desktop:installMac        # build "Pocket Companion.app" into /Applications
```

---

## 15. Suggested build order (one phase at a time)

1. **Phase 1, phone basics:** project setup, `.env` config, Pocket API, Recordings list and detail, settings, background polling and notifications.
2. **Phase 2, Ask:** AI clients and the retrieval described in §7.
3. **Phase 3, tasks and calendar:** action items with local ticks, Google sign-in, Google Tasks list and editor, Calendar tab, Dashboard.
4. **Phase 4, Mac app:** shared code, the same screens, Google desktop sign-in, Drive sync between phone and Mac.
5. **Phase 5, Mac recording:** Swift helper, MacRecorder (with the timeouts and Turn off from §11), meeting detection, glass prompt, floating recorder, signing.
6. **Phase 6, extras:** widgets, Bluetooth Pocket control, labels and swipe, Hebrew/RTL polish, V2 theme.

**Ground rules for Codex:**
- Never put keys in code or logs.
- Ask before anything that sends email, deletes data in Google, or uploads to Pocket.
- Keep the Bluetooth command list exactly as in §8.
- Test each phase on the device before moving on.
