<div align="center">

<img
  src="https://raw.githubusercontent.com/AkshayKPrajapati/LogScope/refs/heads/main/file_000000004cd492119062ff7bca9012ac.png"
  alt="LogScope Logo"
  width="180"
/>

<br/>

# LogScope

**Understand Errors. Capture Logs. Fix Faster.**

An Android developer utility for capturing, inspecting, and sharing available application error information.

</div>

---

## About

LogScope is an Android developer tool designed to make error investigation easier. It focuses on capturing errors observable inside the LogScope application, storing diagnostic information locally, and generating shareable PNG reports.

The project also explores limited system-level application exit information through supported native Android APIs. Android restricts access to other applications' private logs and complete crash traces, so LogScope does not promise universal cross-app crash monitoring.

## Project Goals

- Capture Flutter and Dart errors observable inside LogScope.
- Preserve exception type, message, timestamp, and available stack trace.
- Maintain offline error history.
- Show notifications and in-app alerts for captured errors.
- Generate readable PNG error reports.
- Let users preview and manually share reports.
- Explore supported native Android system-exit information with clear limitations.

## Features — V1 Plan

| Feature | Description |
|---|---|
| Self error monitoring | Capture observable Flutter/Dart errors inside LogScope. |
| Error details | Show message, exception type, timestamp, and available stack trace. |
| Local history | Store and browse events offline. |
| Notifications | Notify users about captured errors, subject to Android permission and settings. |
| In-app alerts | Show an alert while LogScope is in use. |
| PNG reports | Generate a readable screenshot-style report. |
| Share reports | Preview and share reports using Android sharing. |
| Limited system monitoring | Display supported historical system exit information where available. |

> **Important Android limitation:** A normal Android app cannot freely read other apps' private logs or guarantee complete stack traces. `ApplicationExitInfo` is available from Android 11 (API 30), subject to platform restrictions. Android 10 does not provide this API. System monitoring is therefore limited and version-dependent.

## Technology Stack

- **Flutter** — application UI.
- **Dart** — application logic and self-error capture.
- **Kotlin** — native Android integration.
- **Android SDK** — supported system APIs, notifications, and sharing.
- **SQLite** — planned local persistence.

Exact dependency versions will be selected and tested during implementation.

## Application Overview

Planned screens:

1. **Dashboard** — error summary, recent events, and monitoring status.
2. **Error History** — captured events with search and filters.
3. **Error Details** — message, exception type, stack trace, timestamp, and source.
4. **Report Center** — generate, preview, and share PNG reports.
5. **Settings** — monitoring preferences, notifications, and local-data management.

## Project Structure

Proposed structure:

```text
LogScope/
├── android/
│   └── app/src/main/kotlin/<package>/
│       ├── MainActivity.kt
│       └── monitoring/
│           └── SystemMonitor.kt
├── lib/
│   ├── main.dart
│   ├── app/
│   ├── core/
│   ├── features/
│   │   ├── dashboard/
│   │   ├── monitoring/
│   │   ├── error_history/
│   │   ├── error_details/
│   │   ├── reports/
│   │   └── settings/
│   ├── data/
│   │   ├── database/
│   │   ├── models/
│   │   └── repositories/
│   └── widgets/
├── test/
├── assets/
├── BRD.md
├── TRD.md
├── README.md
└── pubspec.yaml
```

The actual package path and files may differ as implementation evolves.

## Requirements

- Android 10 (API 29) or newer.
- Flutter SDK and compatible Dart SDK.
- Android Studio or another supported Flutter development environment for building the app.
- A physical Android device or emulator for testing.

## Installation and Setup

> These instructions apply once the Flutter project source has been added to this repository.

1. Install Flutter and configure the Android toolchain.
2. Clone the repository:

   ```bash
   git clone https://github.com/AkshayKPrajapati/LogScope.git
   cd LogScope
   ```

3. Check the development environment:

   ```bash
   flutter doctor
   ```

4. Install project dependencies:

   ```bash
   flutter pub get
   ```

5. Run static analysis and tests:

   ```bash
   flutter analyze
   flutter test
   ```

6. Run on a connected Android device or emulator:

   ```bash
   flutter run
   ```

If the repository does not yet contain a complete Flutter application, these commands will not work until the project source and configuration are committed.

## Testing

Planned test coverage:

- Flutter framework error capture.
- Uncaught Dart error capture.
- Stack trace and timestamp persistence.
- Error history, search, and filtering.
- Notification permission states.
- PNG generation, preview, and sharing.
- Local data deletion.
- Android 10 behavior and Android 11+ system API behavior.
- Unsupported API and native bridge failure handling.

## Roadmap

- [ ] Finalize BRD, TRD, and UI/UX specification.
- [ ] Set up Flutter Android project.
- [ ] Implement self-error capture.
- [ ] Implement local database and error history.
- [ ] Implement error detail screen.
- [ ] Add notifications and in-app alerts.
- [ ] Implement PNG report generation and sharing.
- [ ] Add limited native system-exit information where supported.
- [ ] Complete device testing and release preparation.

Checkboxes represent the planned roadmap, not verified implementation status.

## Privacy

LogScope is planned as an offline-first application:

- Diagnostic data is stored locally.
- No automatic cloud upload is planned.
- Reports are shared only when the user chooses to share them.
- Users should preview reports before sharing because diagnostic information may contain sensitive data.
- Local data deletion controls are part of the V1 requirements.

## Contribution

Contributions, bug reports, documentation improvements, and feature discussions are welcome.

Suggested workflow:

1. Open an issue describing the bug or proposed change.
2. Discuss substantial changes before starting implementation.
3. Fork the repository and create a focused branch.
4. Make the change and add or update tests.
5. Run `flutter analyze` and `flutter test` where applicable.
6. Submit a pull request with a clear description and testing notes.

Please keep pull requests focused and avoid including secrets, signing keys, or personal diagnostic data.

## Bug Reports

When reporting a bug, include as much of the following as possible:

- LogScope version or commit.
- Android version and device model.
- Steps to reproduce.
- Expected behavior.
- Actual behavior.
- Error message and relevant stack trace, after checking for sensitive information.
- Screenshot or PNG report, if available.

Do not publish passwords, access tokens, private keys, or personal data in issues.

## Developer

**Akshay Prajapati**

- GitHub: https://github.com/AkshayKPrajapati
- Email: infotechdeveloperswork@gmail.com

## Support

For questions, suggestions, or project-related discussions, open a GitHub issue or contact the developer by email.

## License

A license has not been specified in this document. Reuse, modification, and redistribution permissions depend on the license file present in the repository. Add and review a `LICENSE` file before describing the project as MIT-licensed or granting specific reuse rights.

---

<div align="center">

**LogScope — Understand Errors. Capture Logs. Fix Faster.**

</div>
