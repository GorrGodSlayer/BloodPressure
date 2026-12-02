# Pression Tracker

An Android app, written in Flutter, that records blood pressure readings from
photos of a home blood pressure monitor. You photograph the monitor's display,
the app reads the systolic, diastolic and pulse values, and you confirm or
correct them before they are saved. The interface is in English and Italian.

Everything runs on the phone. Readings are stored in SQLite and photos in the
app's private storage; nothing is uploaded.

The app is not a medical device. Categories are shown for information only.

## Features

- Readings from a photo (camera or gallery) or entered by hand. The values
  read from a photo are always shown for review before saving.
- History of all readings with their ACC/AHA 2017 category and the change
  from the previous reading.
- Trends over 7, 30 or 90 days or all time: a chart of systolic, diastolic
  and pulse, averages compared with the previous period, and a breakdown by
  category.
- Several local profiles on one phone, each with its own readings and an
  optional PIN (stored as a salted SHA-256 hash).
- English and Italian, following the system language or chosen in the app.

## How the photo reading works

Most home monitors use seven-segment LCD digits. General-purpose OCR handles
these poorly because the segments of a digit are not connected, and it often
drops a digit ("23" for "123"). The app therefore runs two readers in
parallel on each photo (`lib/services/ocr_service.dart`):

1. **Seven-segment reader** (`lib/services/seven_segment.dart`), run in a
   background isolate. It works directly on the pixels:
   - converts to grayscale, denoises, and estimates the local background with
     a morphological closing (for dark digits) or opening (for backlit
     displays), so shadows and uneven lighting do not matter;
   - thresholds against that background with hysteresis, first strictly and
     then more loosely for faint segments;
   - grows the foreground so each digit's segments join into one shape, keeps
     shapes with digit-like size, aspect ratio and fill, and groups them into
     rows;
   - decodes each shape by measuring stroke thickness and looking for long
     horizontal and vertical runs where each of the seven segments should be,
     tolerating one misread segment when the result is unambiguous;
   - if a row is incomplete, retries after correcting tilt (estimated from the
     slope of each row) and italic slant, and zooms in when the digits are
     small in the frame.
2. **ML Kit text recognition**, which covers monitors that print their
   values in an ordinary font.

Both produce positioned number tokens. `lib/services/bp_parser.dart` picks
the systolic, diastolic and pulse values from them: it ignores dates and
times, maps common misreads (`O` to `0`, `l` to `1`, `B` to `8`), and scores
every top-to-bottom combination of plausible values, preferring larger
digits. The seven-segment result wins when it is complete; the ML Kit result
can fill in a missing pulse.

## Building

Requires the Flutter SDK (Dart 3.13 or later) and the Android SDK.

```sh
flutter pub get
flutter test
flutter run                   # on a connected device or emulator
flutter build apk --release   # APK in build/app/outputs/flutter-apk/
```

`flutter run -d web-server` starts the UI in a browser for quick previews.
The browser build keeps data in memory and cannot read values from photos.

Release builds are currently signed with the debug key. Add a release
keystore and signing config in `android/app/build.gradle.kts` before
publishing to the Play Store.

Strings are defined in `lib/l10n/app_en.arb` and `lib/l10n/app_it.arb`.
`flutter gen-l10n`, which also runs during the build, regenerates the Dart
localization classes from them.

To check the seven-segment reader against about 130 variants of the test
photo and synthetic displays (rotated, blurred, noisy, shadowed, backlit,
italic, far away):

```sh
dart run tool/ocr_probe.dart            # all cases
dart run tool/ocr_probe.dart italic v   # matching cases, with a debug log and mask images
```

## Project layout

| Path | Contents |
| --- | --- |
| `lib/services/seven_segment.dart` | Seven-segment LCD digit reader |
| `lib/services/bp_parser.dart` | Chooses SYS/DIA/pulse from recognised numbers |
| `lib/services/ocr_service.dart` | Runs ML Kit and the segment reader and merges the results |
| `lib/services/stats.dart` | Period filters and averages for the trends view |
| `lib/data/` | SQLite store, profiles, settings, in-memory store for the browser |
| `lib/screens/` | UI |
| `tool/ocr_probe.dart` | Stress test for the segment reader |
| `test/` | Reader tests on a real photo and synthetic displays, parser, statistics, profile and localization tests |

## Install

Download the APK from the latest [release](../../releases) and open it on the
phone. Android will ask you to allow installs from this source.
