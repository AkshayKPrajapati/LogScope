# LogScope — Technical Requirements Document (TRD)

**Document:** TRD  
**Product:** LogScope  
**Version:** 1.0 (V1 technical baseline)  
**Platform:** Android 10 and above  
**Primary stack:** Flutter, Dart, Kotlin, Android SDK  
**Owner:** Akshay Prajapati  
**Repository:** https://github.com/AkshayKPrajapati/LogScope  
**Status:** Technical plan — validate package versions and implementation during development

---

## 1. Purpose

This document defines the proposed technical architecture, modules, data model, error-capture strategy, native Android integration, reporting, privacy, and testing requirements for LogScope V1.

## 2. Technical Principles

1. **Self-monitoring first:** reliably capture errors observable inside LogScope.
2. **Offline-first:** persist data locally; no automatic cloud upload.
3. **Native APIs only for system information:** no Shizuku, LogFox, root, or third-party debugging service.
4. **Honest capability reporting:** do not claim access to other apps' private logs or complete stack traces.
5. **User-controlled sharing:** generate and preview a report before sharing.
6. **Modular design:** separate UI, domain logic, persistence, and platform integration.

## 3. Platform and Technology

| Layer | Technology |
|---|---|
| UI | Flutter |
| Main application language | Dart |
| Android native layer | Kotlin |
| Android APIs | Android SDK |
| Flutter/native communication | MethodChannel or EventChannel as required |
| Local persistence | SQLite through a maintained Flutter database package |
| Report generation | Flutter rendering to PNG |
| Notifications | Flutter notification integration backed by Android notification APIs |
| File sharing | Android-compatible share mechanism |

Minimum Android support: Android 10 (API 29).

Use current stable Flutter/Dart and compatible package versions at implementation time. Pin versions in `pubspec.yaml` and commit the lockfile for reproducible builds.

## 4. High-level Architecture

```text
Flutter Presentation Layer
  ├── Dashboard
  ├── Error History
  ├── Error Details
  ├── Report Center
  └── Settings
          |
          v
Application / Domain Layer
  ├── Error Capture Coordinator
  ├── Event Normalizer
  ├── Monitoring State
  └── Report Service
          |
          +----------------------+
          |                      |
          v                      v
Data Layer                 Platform Layer
  ├── Event Repository       ├── Kotlin Native Bridge
  ├── SQLite Database        ├── Supported Exit Information
  └── Report Repository      └── Android Notifications / Sharing
```

### 4.1 Suggested source structure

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
│   │   ├── app.dart
│   │   └── routes.dart
│   ├── core/
│   │   ├── constants/
│   │   ├── errors/
│   │   ├── services/
│   │   └── utils/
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

The package name and exact Kotlin directory must match the Android application ID.

## 5. Error Capture Design

### 5.1 Flutter framework errors

Register `FlutterError.onError` during application initialization. Preserve appropriate framework error reporting behavior while forwarding a normalized event to the LogScope capture service.

Conceptual example:

```dart
FlutterError.onError = (details) {
  // Preserve the normal Flutter error presentation/reporting behavior.
  FlutterError.presentError(details);

  // Send details.exception and details.stack to a guarded capture service.
};
```

### 5.2 Uncaught asynchronous/platform-dispatcher errors

Use `PlatformDispatcher.instance.onError` where appropriate. Return the correct handled status and avoid swallowing errors unintentionally.

### 5.3 Guarded zones

`runZonedGuarded` may be used for errors occurring within the guarded zone. Ensure initialization, framework handlers, and zone handling do not duplicate the same event without an intentional deduplication policy.

### 5.4 Capture safety

- The capture path must be guarded against its own failures.
- Avoid performing expensive synchronous database or image work in the error callback.
- Queue or schedule persistence safely.
- Prevent recursive error capture if storage or notification code fails.
- Keep the original stack trace where available.
- Do not claim that every native process failure can be caught by Dart handlers.

## 6. Event Normalization

Normalize captured information into a common event model.

Suggested Dart model:

```dart
class ErrorEvent {
  final String id;
  final String errorType;
  final String errorMessage;
  final String? stackTrace;
  final String source; // self or system
  final String? packageName;
  final DateTime timestamp;
  final Map<String, Object?>? deviceInfo;
  final String? reportPath;

  const ErrorEvent({
    required this.id,
    required this.errorType,
    required this.errorMessage,
    required this.source,
    required this.timestamp,
    this.stackTrace,
    this.packageName,
    this.deviceInfo,
    this.reportPath,
  });
}
```

Implementation may use immutable models and explicit serialization. Validate all data received from the native bridge.

## 7. Native Android System Monitoring

### 7.1 Objective

Expose only system-level information that Android officially makes available to a normal application.

### 7.2 Android API behavior

- Android 11 / API 30 and later: investigate `ActivityManager.getHistoricalProcessExitReasons(...)` and `ApplicationExitInfo` for historical process-exit information.
- Android 10 / API 29: `ApplicationExitInfo` is unavailable. Do not promise equivalent system monitoring.
- Returned information can be limited by Android version, package visibility, retention, permissions, and platform behavior.
- Historical exit information is not equivalent to unrestricted live logcat access.
- A full stack trace for another app must not be promised.

### 7.3 Kotlin bridge

Use a Flutter `MethodChannel` for request/response operations, such as querying supported historical exit information. An `EventChannel` is only needed if a real stream of native events is implemented and supported.

The native layer should:
1. Check Android API level.
2. Return a capability/status response.
3. Query only supported official APIs.
4. Convert results into a stable, documented data structure.
5. Handle null or unavailable fields.
6. Return explicit errors for unsupported or failed operations.

Suggested response shape:

```json
{
  "supported": true,
  "source": "android_application_exit_info",
  "events": [
    {
      "packageName": "example.package",
      "reason": "platform_reason_value",
      "timestamp": 0,
      "description": null,
      "traceAvailable": false
    }
  ]
}
```

This is an illustrative contract, not a claim that every field is always returned. Actual values and available fields must be derived from the Android API response.

### 7.4 Source labeling

Every event must identify its source:
- `self`: captured within LogScope.
- `system`: returned by a supported Android system API.

Do not merge system events with self errors in a way that confuses their origin.

## 8. Local Database

Use SQLite through a maintained Flutter database package. Choose the exact package after checking current compatibility and maintenance status.

### 8.1 `error_events`

| Column | Type | Notes |
|---|---|---|
| id | TEXT | Primary key |
| error_type | TEXT | Required |
| error_message | TEXT | Required |
| stack_trace | TEXT | Nullable |
| source | TEXT | `self` or `system` |
| package_name | TEXT | Nullable |
| timestamp | TEXT / INTEGER | Consistent UTC representation |
| device_info | TEXT | Nullable serialized metadata |
| report_path | TEXT | Nullable |

### 8.2 `reports`

| Column | Type | Notes |
|---|---|---|
| id | TEXT | Primary key |
| error_event_id | TEXT | Related event |
| file_path | TEXT | Generated PNG location |
| created_at | TEXT / INTEGER | Creation time |
| format | TEXT | `png` for V1 |
| file_size | INTEGER | Bytes, if available |

### 8.3 Database requirements

- Use schema versioning and migrations.
- Add indexes for timestamp, source, and error type as needed.
- Use parameterized database operations.
- Handle database errors without recursive logging.
- Define a retention/storage policy before release.
- Delete report files when the app's deletion policy requires it.

## 9. Repository and Service Responsibilities

Suggested responsibilities:
- `ErrorCaptureService`: accepts and normalizes errors.
- `ErrorEventRepository`: stores, queries, and deletes events.
- `LocalDatabase`: schema, migrations, and database access.
- `SystemMonitorService`: calls native bridge and maps results.
- `NotificationService`: displays user notifications.
- `ReportService`: renders event details into PNG.
- `ShareService`: invokes Android sharing for a user-selected report.

Keep UI widgets separate from persistence and platform-specific code.

## 10. Notifications and In-app Alerts

- Respect Android notification permission requirements, including runtime permission behavior on supported Android versions.
- Provide a user setting to enable/disable notifications.
- Avoid notification storms if multiple errors occur quickly.
- In-app alerts must not interrupt the error-capture path.
- A notification or alert failure must not cause an infinite error loop.

## 11. PNG Report Generation

### 11.1 Required contents

- LogScope/app identification.
- Report ID.
- Source classification.
- Error type and message.
- Timestamp.
- Available stack trace.
- Available device and Android version information.
- Explicit unavailable labels for missing information.

### 11.2 Implementation requirements

- Render a dedicated report widget or layout to an image.
- Ensure long stack traces remain readable; use deliberate pagination or multiple report images if necessary.
- Write PNG to an app-managed location.
- Preview before sharing.
- Share through Android's standard share mechanism with appropriate URI permissions.
- Handle storage, rendering, and sharing failures gracefully.

PDF export is outside V1.

## 12. UI Modules

1. **Dashboard:** summary, recent events, monitoring status.
2. **Error History:** list, search, filter, delete.
3. **Error Details:** message, type, stack trace, timestamp, source, copy action.
4. **Report Center:** generate, preview, share, saved reports.
5. **Settings:** notifications, monitoring preferences, local-data controls, app information.

Every screen should include loading, empty, and failure states where applicable.

## 13. Permissions and Privacy

- Do not request root access.
- Do not request Shizuku access.
- Do not use accessibility services to obtain unrelated app data.
- Do not use broad storage access unless a separately justified feature requires it.
- Use app-private storage for local data and reports where practical.
- Use Android's share mechanism for user-initiated export.
- Request notification permission when required.
- Explain what is captured and what is not.
- Do not automatically upload diagnostic data.

Logs may contain tokens, email addresses, paths, or other sensitive information. Consider redaction options in a future enhancement; at minimum, warn users to inspect reports before sharing.

## 14. Error Handling and Observability

- Capture-service failures must be isolated from the original application error.
- Native bridge failures must return structured errors.
- Unsupported API levels must return a clear unsupported status.
- Database corruption or write failure must not crash the UI.
- Avoid logging sensitive report contents into secondary logs.

## 15. Testing Strategy

### Unit tests
- Event normalization.
- Model serialization/deserialization.
- Repository behavior.
- Filtering and search.
- Report metadata formatting.

### Widget tests
- Dashboard empty and populated states.
- Error history rendering.
- Error detail rendering.
- Report preview states.
- Settings interactions.

### Integration/device tests
- Trigger a controlled Flutter exception.
- Trigger a controlled uncaught asynchronous error in a test build.
- Verify stack trace and timestamp persistence.
- Verify notification behavior under permission granted/denied states.
- Generate and preview PNG.
- Share a PNG.
- Verify deletion and database migration behavior.
- Verify API-level handling on Android 10 and Android 11+.
- Verify system events are labelled separately from self events.

### Release checks
- Build release APK/AAB.
- Verify app startup and crash behavior.
- Check permission declarations.
- Check privacy disclosures.
- Test on more than one device/API level where possible.

## 16. Build and Configuration

The project should use a documented Flutter SDK version and compatible Android Gradle/Kotlin configuration. Exact versions must be selected and tested at implementation time rather than copied blindly from an outdated template.

Typical developer commands:

```bash
flutter doctor
flutter pub get
flutter analyze
flutter test
flutter run
flutter build apk --release
flutter build appbundle --release
```

Do not commit signing keys, passwords, tokens, or private keystore files.

## 17. Technical Risks

| Risk | Technical response |
|---|---|
| Restricted cross-app data | Use official APIs only; clearly document limits. |
| API-level differences | Gate native calls by SDK version. |
| Handler recursion | Guard capture and notification paths. |
| Large stack traces | Store safely and render with pagination/scrolling. |
| Sensitive log contents | Local-first design and user preview before sharing. |
| Storage growth | Define retention and cleanup. |
| Plugin incompatibility | Pin and test dependencies. |

## 18. Definition of Done

A V1 feature is done only when:
- Its code is implemented.
- Relevant tests pass.
- Android-version behavior is verified.
- Failure states are handled.
- Privacy implications are documented.
- User-facing claims match actual behavior.

## 19. Open Technical Decisions

- Final state-management library or pattern.
- Final SQLite package.
- Event retention limits.
- Report layout and long-trace pagination.
- Exact native bridge method names and response schema.
- Exact supported system-monitoring fields by API level.
- Optional log redaction behavior.

## 20. Ownership

**Project owner:** Akshay Prajapati  
**Repository:** https://github.com/AkshayKPrajapati/LogScope  
**Contact:** infotechdeveloperswork@gmail.com

---

**Document note:** This TRD is a proposed technical baseline. It does not assert that the described code or features already exist in the repository. Verify implementation and tests before marking any feature complete.
