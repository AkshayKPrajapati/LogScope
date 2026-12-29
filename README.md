<div align="center">

<img
  src="https://raw.githubusercontent.com/AkshayKPrajapati/LogScope/refs/heads/main/file_000000004cd492119062ff7bca9012ac.png"
  alt="LogScope Logo"
  width="180"
/>

<br/>

</div>
<div align="center">

# 🔍 LogScope

### Understand Errors. Capture Logs. Fix Faster.

**A Flutter-based Android debugging companion designed to capture, organize and share error reports with useful debugging information.**

<br/>

![Flutter](https://img.shields.io/badge/Flutter-Framework-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-Language-0175C2?logo=dart&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Android-green?logo=android)
![Minimum SDK](https://img.shields.io/badge/Android-10%2B-brightgreen)
![Status](https://img.shields.io/badge/Status-Under%20Development-orange)

</div>

---

## 📌 About LogScope

LogScope is an Android-focused debugging application built with Flutter.

It aims to help developers capture application errors, inspect stack traces, maintain local error history and share screenshot-based reports for easier debugging.

The goal is to make error reporting simple, organized and accessible — without depending on cloud-based crash monitoring services.

> **Note:** LogScope currently focuses on errors that its own application can observe. Android does not allow ordinary apps unrestricted access to other apps' private crash logs.

---

## ✨ Features

### Error Monitoring
- Capture Flutter framework errors.
- Capture unhandled Dart errors.
- Record exception messages and stack traces.
- Store error timestamps and source information.

### Error Management
- View recorded error history.
- Open individual error details.
- Store reports locally on the device.
- Maintain a limited local error history.

### Screenshot Reports
- Capture a screenshot of the error details screen.
- Save reports in PNG format.
- Share screenshots using Android's share interface.

### Notifications
- Local error notifications.
- In-app error dialog for supported events.

### Privacy
- Local-first data storage.
- No Firebase crash monitoring.
- No third-party crash monitoring backend.
- No root or Shizuku dependency.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Application UI |
| Dart | Application logic |
| Android | Target platform |
| Local JSON Storage | Error report storage |
| Flutter Local Notifications | Notifications |
| Path Provider | Local file access |
| Share Plus | Sharing reports |

---

## 📱 Application Overview

The planned LogScope workflow:

```text
        Application Error
               |
               ▼
       Error Capture Layer
               |
               ▼
       Error Information
       ├── Exception Type
       ├── Error Message
       ├── Stack Trace
       ├── Timestamp
       └── Source Details
               |
               ▼
        Local Storage
               |
        ┌──────┴──────┐
        ▼             ▼
   Error History   Notification
        |
        ▼
   Error Details
        |
        ▼
   Screenshot Report
        |
        ▼
       Share
```

---

## 📂 Project Structure

```text
LogScope/
│
├── android/
│
├── lib/
│   ├── main.dart
│   │
│   └── src/
│       ├── crash_store.dart
│       ├── notification_service.dart
│       └── logscope_app.dart
│
├── test/
│
├── pubspec.yaml
├── analysis_options.yaml
├── README.md
└── LICENSE
```

---

## ⚙️ Installation & Setup

### 1. Requirements

Install the following tools:

- Flutter SDK
- Dart SDK
- Android Studio
- Android SDK
- Git

### 2. Clone Repository

```bash
git clone https://github.com/AkshayKPrajapati/LogScope.git
```

### 3. Open Project

```bash
cd LogScope
```

### 4. Install Dependencies

```bash
flutter pub get
```

### 5. Check Flutter Environment

```bash
flutter doctor
```

### 6. Run Application

```bash
flutter run
```

**Note:** These commands assume the Flutter source code and Android project files have been committed to the repository.

---

## 🧪 Testing

Before a release, verify:

- [ ] Flutter framework error capture
- [ ] Unhandled Dart error capture
- [ ] Stack trace recording
- [ ] Local report persistence
- [ ] Notification delivery
- [ ] Error details screen
- [ ] PNG screenshot generation
- [ ] Screenshot sharing
- [ ] Android 10+ compatibility

---

## 🗺️ Roadmap

### Version 1 — Core Foundation

- [x] Flutter application foundation
- [x] Basic error capture implementation
- [x] Local JSON report storage
- [x] Error history interface
- [x] Error details interface
- [x] PNG screenshot sharing implementation

### Future Improvements

- [ ] Advanced error filtering
- [ ] Search error reports
- [ ] Improved screenshot capture for long reports
- [ ] Export reports as PDF
- [ ] Improved notification navigation
- [ ] More Android system-level diagnostic information
- [ ] Additional device compatibility testing

*Checklist items describe the current starter implementation and planned work; device-level validation is still required.*

---

## 🔐 Privacy & Security

LogScope is designed with a local-first approach.

- Error reports are stored locally.
- No cloud crash-reporting service is required.
- No root access is required.
- No Shizuku integration is required.
- Users can share reports when they choose.

LogScope does not claim unrestricted monitoring of other applications.

---

## 🤝 Contributing

Contributions, suggestions and bug reports are welcome.

### How to Contribute

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Test your changes.
5. Submit a Pull Request.

```bash
git checkout -b feature/your-feature
git add .
git commit -m "Add your feature"
git push origin feature/your-feature
```

---

## 🐛 Report a Bug

Found a problem or have an idea?

Please open an issue:

[Create a GitHub Issue](https://github.com/AkshayKPrajapati/LogScope/issues)

Include:
- Android version
- Device model
- Steps to reproduce
- Expected behaviour
- Actual behaviour
- Error screenshot or stack trace, if available

---

## 👨‍💻 Developer

**Akshay Prajapati**

- GitHub: [@AkshayKPrajapati](https://github.com/AkshayKPrajapati)
- Email: infotechdeveloperswork@gmail.com

---

## ⭐ Support the Project

If you find LogScope useful:

- Give the repository a ⭐ Star.
- Report bugs and suggest improvements.
- Share the project with developers.
- Contribute to the project.

---

## 📄 License

The project license has not yet been finalized.

Until a license is added to this repository, do not assume that unrestricted reuse, redistribution or modification is permitted.

---

<div align="center">

### LogScope

**Made for developers who want to understand errors and debug better.**

⭐ Star the repository if you support the project.

</div>
