# Simple HIIT Timer

[![License: MIT](https://img.shields.io/github/license/apoorvsingh090/simplehiittimer)](LICENSE)

A minimal, offline-first Android HIIT interval timer. Set work and rest durations and a
round count, then follow a full-screen countdown that beeps at phase changes.

## Screenshots

Run the app and capture with Android Studio's **Logcat → screenshot** tool or
`adb exec-out screencap -p > shot.png`, then drop PNGs into `docs/screenshots/` and
reference them here.

| Screen | What it shows |
| --- | --- |
| Setup | Work/rest/rounds steppers, six quick presets, Start Delay and Voice Coach toggles |
| Timer | Full-screen phase label, big monospace countdown, round counter, PAUSE/STOP |

## Features

- Configurable work seconds, rest seconds and number of rounds.
- 5-second "GET READY" countdown, then automatic WORK → REST → next round.
- Full-screen interval display, tap to pause/resume, STOP to exit.
- Sound beeps at phase transitions (3-2-1 and on finish).
- Optional voice coach ("work" / "rest" / workout complete) via TextToSpeech.
- Timer pauses automatically when the app is backgrounded; progress survives rotation/recreation.

## Architecture

A deliberately tiny two-activity app — no DI framework, no domain layers, no database.
Settings live in a single `SharedPreferences` file (`HiitTimerPrefs`).

```text
app/src/main/java/com/example/hiittimer/
    MainActivity.kt     # configuration screen; persists work/rest/rounds/toggles, starts the timer
    TimerActivity.kt    # countdown engine (pause/resume/lifecycle, TTS, ToneGenerator, vibration)
    TimerLogic.kt       # pure session state machine (unit-tested, no Android imports)
.github/workflows/      # CI: unit tests + assembleDebug on push
```

`TimerActivity` holds the one mutable source of truth (`RoundState`) and a
`CountDownTimer`; lifecycle-safe state is saved/restored in `onSaveInstanceState`.
All phase math lives in the pure `TimerLogic` object, which is why it is unit-tested
without Robolectric:

```text
GET_READY ──> (WORK ──> REST) x (rounds-1) ──> WORK ──> DONE
```

## Privacy

- **No `INTERNET` permission** is declared in `app/src/main/AndroidManifest.xml`, so the
  app cannot make network requests. The only permission is `VIBRATE` (a normal
  permission — no runtime prompt).
- `android:allowBackup="false"` — settings are not swept into device backups.
- The only stored state is a handful of timer settings in `SharedPreferences`; nothing
  is uploaded and there is no analytics or ad SDK.

## Accessibility

- **TalkBack**: the phase label is an accessibility *live region*
  (`accessibilityLiveRegion="polite"` in `activity_timer.xml`), so TalkBack
  announces every phase change. The countdown itself is deliberately *not* a
  live region (it would announce every second). PAUSE/RESUME and STOP carry
  content descriptions that stay in sync with the button state
  ("Pause timer" ⇄ "Resume timer"). All colours are high-contrast
  white-on-phase-colour.
- **Sound**: `ToneGenerator` beeps on the 3-2-1 countdown, at each phase change, and on
  finish. The optional **Voice Coach** speaks "work" / "rest" / "workout complete" via
  `TextToSpeech`.
- **Haptics**: the phone vibrates on every phase change (including the final "workout
  complete"), so the timer is usable with the screen face-down or with sound off.
  Applications only need the normal `VIBRATE` permission.

## Build

Standard Gradle Android project (Android SDK 34, Java 17, Kotlin, ViewBinding):

```bash
./gradlew assembleDebug       # app/build/outputs/apk/debug/app-debug.apk
./gradlew testDebugUnitTest   # unit tests
```

## Contents

```text
app/src/main/java/com/example/hiittimer/
    MainActivity.kt     # configuration screen
    TimerActivity.kt    # countdown engine (pause/resume/lifecycle, TTS, ToneGenerator)
    TimerLogic.kt       # pure session state machine (unit-tested)
.github/workflows/      # CI: unit tests + assembleDebug on push
```

Requires Android 7.0+ (minSdk 21). MIT licensed.
