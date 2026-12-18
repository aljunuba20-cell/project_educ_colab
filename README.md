# Subject–Verb Adventure

An offline-first Flutter learning game for Android students and a separate Windows teacher dashboard. Learners create a profile, complete a grammar checkpoint, and explore seven worlds through lessons, interactive questions, feedback, XP, stars, badges, and targeted review. Teachers manage classes, create versioned activities, import student progress, inspect skill mastery and answers, and export reports/backups. Both applications share assignments and results through files and built-in Bluetooth.

## Install the apps

The new pixel-inspired **Grammar Quest teacher dashboard** is a source-only update with session monitoring, learner profiles, analytics, CSV/PDF reports, validated JSON/CSV imports, and local preferences. See [GRAMMAR_QUEST_TEACHER_DASHBOARD.md](docs/GRAMMAR_QUEST_TEACHER_DASHBOARD.md) for its preview, curriculum mapping, run instructions, data contract, checks, and limitations. Existing installers contain the preceding dashboard UI; no APK or installer was generated for this update.

The preceding cleaner dashboard is included in `dist/SubjectVerbTeacher-Setup.exe` (October 9, 2026). Close the dashboard and run that installer to install that version while retaining classroom data. See [TEACHER_UI_ENHANCEMENT.md](docs/TEACHER_UI_ENHANCEMENT.md) for that earlier preview and package checks.

Session 2 — **Understanding the Verb** adds the same twelve states, a multi-select Action Word Hunt and independent saved progress. It unlocks after Session 1. See [SESSION_TWO.md](docs/SESSION_TWO.md) and [the Session 2 preview gallery](docs/previews/session-two/index.html). Both session updates are source only.

Session 1 — **Understanding the Subject** now includes all five stages and twelve interactive states, saved attempts, replay-safe rewards and a mastery assessment. Open its menu from Home or Adventure Map. See [SESSION_ONE.md](docs/SESSION_ONE.md) for behavior and [the twelve-screen preview gallery](docs/previews/session-one/index.html). Missing reference artwork uses documented pixel-drawn fallbacks. This update is source only; no APK or AAB was generated.

The latest reference-based UI enhancement is **source only**. See [UI_ENHANCEMENT.md](docs/UI_ENHANCEMENT.md) for changed files, previews, checks, and debug instructions. Existing installers in `dist/` predate these additional screen changes; no APK or AAB was built for this enhancement.

The student home screen follows the supplied forest-adventure reference with offline artwork and live controls. See [HOME_DESIGN.md](docs/HOME_DESIGN.md) for design decisions, generated assets, and verification.

The complete offline Windows installer is `dist/SubjectVerbTeacher-Setup.exe`; the updated Android app is `dist/SubjectVerbAdventure-Student.apk`. The installer bundles the standalone WebView2 runtime installer and all rendering/font resources. See [TEACHER_GUIDE.md](docs/TEACHER_GUIDE.md) for installation, classroom workflow, backups, and Bluetooth pairing. Teacher entry point: `lib/main_teacher.dart`. Student entry point: `lib/main.dart`.

## Run and verify

Validated environment: Flutter 3.41.7, Dart 3.11.5. Use a compatible Flutter stable SDK, Android SDK, and JDK 17; dependencies are locked in `pubspec.lock`.

```sh
flutter pub get
flutter analyze
flutter test
flutter run
flutter build apk --debug
```

Connect an Android phone/tablet or start an emulator before `flutter run`. Debug APK output: `build/app/outputs/flutter-apk/app-debug.apk`. Release signing still uses the original starter's debug configuration; configure an application ID and release signing before distribution.

This workspace's Windows launcher required a local environment workaround, recorded in [IMPLEMENTATION.md](docs/IMPLEMENTATION.md). The app itself requires no network, Firebase, login service, or remote database. Dependencies and development tools need downloading only during development.

## Dependencies

- `sqflite`: maintained SQLite storage for Android; `path`: database filename construction.
- Flutter Material and the existing `cupertino_icons` dependency for UI.
- `sqflite_common_ffi` and `path_provider`: persistent SQLite storage on Windows/Linux, in the application's support directory.
- `sembast` and `sembast_web`: persistent IndexedDB storage for browser previews.
- `flutter_test` and `flutter_lints`: test tooling, including real SQLite and browser restart tests.
- Native Android method channels implement document import/export, offline text-to-speech, and short feedback tones. No file, audio, or Bluetooth plugin is tightly coupled to the game.

## Organization

```text
lib/
  main.dart                     small entry point
  app/                          application, startup, routes, theme
  core/
    constants/                  rewards, limits, skills, asset paths
    database/                   LocalStore, SQLite, explicit test store
    models/                     learner/settings, questions, worlds, results,
                                achievements, teacher activities, transfers
    repositories/               learner aggregate and serial saved mutations
    services/                   rewards, mastery, progression, answers,
                                import validation/versioning, export, audio,
                                replaceable file/Bluetooth transports
    utils/                      stable random IDs, UTC timestamps
    widgets/                    shared page/cards, world cards, safe assets
  features/
    profile/                    onboarding and immutable learner ID editing
    home/                       main menu and continued/recommended mission
    adventure_map/              responsive seven-world map
    worlds/                     reusable world mission list
    missions/                   lesson/question/feedback/result engine
    progress/                   mastery, review, worlds, learning history
    achievements/               earned and locked badges
    teacher_activities/         New / In Progress / Completed activities
    data_transfer/              preview/accept file transfers and history
    settings/                   accessibility, audio, hints, difficulty, reset
  data/                         compact curriculum and mission generation
assets/                         optional illustrations/audio and placeholders
docs/                           package format, Bluetooth, teacher guide, checks
test/                           non-UI, SQLite, and learner flow verification
```

The old starter paths under `screens/`, `models/`, `state/`, `theme/`, and `widgets/` are compatibility exports. Their implementation now lives in the feature/core/app folders. Shared world rendering avoids seven duplicated screens.

## Local data and startup

Startup opens `subject_verb_adventure.db` in Android's application database directory, loads settings/profile/progress, and seeds the curriculum. New profiles lead to the ten-question checkpoint; returning learners resume their main menu. There is no artificial loading delay. Initialization errors show a retry screen; production never silently substitutes an in-memory database.

Storage is selected for the running platform. Android retains its existing SQLite database path. Browser previews use IndexedDB with the same document collections and transactional saves; Windows/Linux use SQLite FFI. Browser data belongs to the URL's origin, so keep the same hostname and port between runs (`flutter run -d chrome --web-port 7357`). Clearing browser site data removes that browser's progress. Browser/native document picker and voice support remain separate platform work; Android provides those features.

After updating dependencies, stop and fully restart the app rather than using hot reload. Run browser storage regression tests with `flutter test --platform chrome test/browser_storage_test.dart`.

`LocalStore` is the replaceable data-access boundary. SQLite schema version 1 uses a document table with a composite collection/ID key and JSON payloads. Curriculum records contain lessons and questions. A transactional learner aggregate stores the profile, settings, all question-answer results, diagnostics, best mission stars, world reward flags, XP, mission streak, achievements/timestamps, imported activities, resumable sessions, package IDs, and transfer history. Derived mastery, world completion, and levels use these persisted records and are included in exports.

Mutations are serialized; a failed transaction rolls state back before notifying the UI. Database calls finish before the learner sees a successful save. This document-oriented schema suits the small single-learner offline app; future migrations can normalize tables or replace `LocalStore` without changing screens. Timestamp strings use UTC ISO 8601. Learner IDs include random entropy to avoid separate devices generating the same student ID; IDs remain stable during profile edits. One local learner is supported per installation.

## Worlds and missions

The seven worlds are School Town, Home Village, Sports Arena, Song World, Drama Story, Grammar Puzzle, and Bonus World. The compact question bank expands into 46 named missions with stable world/mission/question IDs. Each world includes a final boss quiz. School Town starts unlocked; completing every mission in the preceding world unlocks the next. Change this policy in `ProgressService`.

Mission flow: introduction → mini lesson → example/instructions → practice/challenge questions → immediate explanation/retry → result → saved progress. `QuestionInput` implements choice, subject/verb choice, matching, free-text or choice blanks, tapped word/phrase arrangement, true/false, listening/read-aloud, and story/dialogue choice. Incorrect practice answers can be retried; first-attempt performance determines stars and mastery. Diagnostic questions are answered once. Sessions save on mission start and between questions, so interrupted activities resume at the saved question; an unconfirmed current answer may need to be repeated.

The Sports Arena timed challenge offers an optional 60-second timer. After time expires, practice continues without punishment. Song World uses read-aloud/text and rhythm-themed content; recorded songs and background music are explicitly TODO. Mission labels use a shared engine; they do not claim separate unimplemented minigames.

Question content belongs in models/data, not screen widgets. Each question carries `questionId`, `activityId`, `worldId`, `skillId`, `type`, prompt/choices/correct answer, explanation/hint, difficulty, XP reward, and metadata. Teacher questions use the exact same model. Preferred difficulty influences the suggested unfinished mission when suitable content exists; all missions remain accessible according to progression. Hints can be switched off.

## Rewards, mastery, and review

`GameConfig` centralizes rules: correct first attempt +10 XP by default, mission completion +25, perfect +20, boss +30, world completion +100. Levels advance every 150 XP. A mission always earns one completion star; 60% earns two and 90% earns three. Best stars never decrease.

Replay rewards equal the positive difference between the current potential reward and XP already awarded for that activity ID. Repeating the same result earns zero XP; improving a result earns only the difference. World bonuses are granted once and tracked separately. Teacher activity updates retain the same reward cap across versions.

Mastery uses the latest recorded first-attempt answer for each activity/question, grouped by grammar skill. It does not use XP. Subject, verb, singular/plural, pronoun, agreement, and sentence construction mastery each show a percentage and classification: 80% Mastered, 60% Developing, below 60% Needs Practice. An unattempted skill starts at 0%. Diagnostic accuracy suggests Beginner / Intermediate / Advanced, which learners can change in Settings. Grammar Rescue recommends a mission for the weakest skill. Twelve achievements record their first unlock time. Streak counts successive missions completed with at least one first-attempt correct answer; it is not a daily attendance streak.

My Progress includes levels/XP, stars, badges, mission/world completion, overall first-attempt accuracy, mastery bars, teacher completions, and the most recent 30 results. All historical records remain saved and exported.

## Teacher activities and manual files

Copy [garden_grammar.sva](docs/samples/garden_grammar.sva) to an Android device, open Data Transfer → Import teacher activity, choose it, review the preview, and accept. It includes choice, arrangement, and matching examples. Teacher Activities groups assignments as New, In Progress, or Completed. Results include the activity version and first-attempt answers/retry counts; updating an activity preserves old results and starts a new unfinished version.

Export uses Android's system Save As dialog to create a UTF-8 JSON `.sva` progress package at the selected location. A suggested filename is `SVA_<learnerID>_Progress_YYYY-MM-DD.sva`. Canceling a picker is recorded as cancellation, not success. Selected documents are read/written on a native worker thread; the app does not request broad storage permission.

The [shared package contract](docs/PACKAGE_FORMAT.md) describes fields and version/duplicate handling. Imports validate content rather than the filename extension, reject malformed/oversized data, enforce valid question answers and target learner IDs, and cannot execute scripts. An older version or earlier update timestamp cannot overwrite newer local data. Preview/accept is always required. Transfer history records direction, transport, type, package ID, timestamps, status, and available source/target IDs. The native package limit is 2 MB.

The separate Windows Teacher Dashboard generates `teacher_activity` packages and consumes `student_progress` packages. It merges results by stable `resultId`, retains activity versions, deduplicates packages by `exportId`, and never sums XP from repeated reports. Authoring remains in the teacher application.

## Bluetooth sharing

`DataTransferService` has native Android and Windows Bluetooth Classic RFCOMM adapters. Pair devices through system settings, start the teacher's send/receive action, then select the corresponding student action and paired computer. Android requests Nearby devices permission on Android 12+. Both adapters use a shared UUID, bounded framing, SHA-256 integrity checks, partial-read handling, cancellation, and a two-minute timeout. Incoming packages still require preview/acceptance and validation before saving. See [BLUETOOTH.md](docs/BLUETOOTH.md).

The Windows desktop host uses the compiled Flutter dashboard with local WebView2 content, persistent IndexedDB, native file dialogs, and native Windows Bluetooth sockets. It blocks external web requests. **Physical Windows ↔ Android Bluetooth transfer still requires device acceptance testing:** this development machine reports no available Bluetooth adapter, and no Android device is connected.

## Assets and accessibility

Optional original/licensed artwork goes under `assets/images/characters/` and `assets/images/worlds/`; future audio goes under `assets/audio/music/`, `sfx/`, and `voice/`. `GameAssets` centralizes paths, and `SafeGameImage` falls back to a mascot when an image is absent. The current theme/world cards use safe emoji/icon placeholders. Music is visibly disabled until assets and a player exist. Android voice requires an installed offline English voice; readable text and a friendly error keep learning available without it.

Layouts scroll and respond to phone/tablet width and orientation. Settings support larger text, reduced motion, hints, preferred difficulty, voice, and sound. Reset requires an explicit confirmation dialog and removes learning results/rewards while retaining the profile, imported activities, and transfer history.

## Verification and remaining device checks

Tests cover XP/stars/levels, mastery, unlock policy, diagnostics, serialization and malformed inputs, version/duplicate protection, learner identity, reset, save rollback, real SQLite close/reopen, onboarding-to-home, mission retry, preview/accept/cancel/export, and navigation at phone/tablet sizes with enlarged text.

No Android device was connected for native Bluetooth, file-picker, or offline voice testing. After installation, follow [TEACHER_GUIDE.md](docs/TEACHER_GUIDE.md) and the device acceptance sequence in [IMPLEMENTATION.md](docs/IMPLEMENTATION.md), including Bluetooth in both directions, airplane mode, canceled picker, duplicate/newer/older imports, restart persistence, and unavailable voice behavior. Final illustrations and recorded songs/music remain documented TODOs.
