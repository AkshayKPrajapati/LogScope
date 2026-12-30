
# 🔍 LogScope

### Understand Errors. Capture Logs. Fix Faster.

**LogScope** is a Flutter-based Android debugging companion designed to capture, organize, analyze, and share application error reports with useful debugging information.

![Flutter](https://img.shields.io/badge/Flutter-Framework-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-Language-0175C2?logo=dart&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Android-green?logo=android)
![Minimum SDK](https://img.shields.io/badge/Android-10%2B-brightgreen)
![Status](https://img.shields.io/badge/Status-Under%20Development-orange)

![LogScope Logo](https://raw.githubusercontent.com/AkshayKPrajapati/LogScope/refs/heads/main/file_000000004cd492119062ff7bca9012ac.png)

---

## 📌 About LogScope

LogScope is an Android-focused debugging application built with Flutter.

It aims to help developers capture application errors, inspect stack traces, maintain local error history, and share screenshot-based reports for easier debugging.

The primary goal is to make error reporting simple, organized, and accessible without depending on cloud-based crash monitoring services.

> **Important:** LogScope currently focuses on errors that its own application can observe. Android does not allow ordinary applications unrestricted access to other apps' private crash logs.

---

## ✨ Features

### 🔍 Error Monitoring

- Capture Flutter framework errors.
- Capture unhandled Dart errors.
- Record exception messages and stack traces.
- Store error timestamps and source information.

### 📋 Error Management

- View recorded error history.
- Open individual error details.
- Store reports locally on the device.
- Maintain a limited local error history.

### 📸 Screenshot Reports

- Capture screenshots of error detail screens.
- Save reports in PNG format.
- Share screenshots using Android's share interface.

### 🔔 Notifications

- Local error notifications.
- In-app error dialogs for supported events.

### 🔐 Privacy & Security

- Local-first data storage.
- No Firebase crash monitoring.
- No third-party crash monitoring backend.
- No root access required.
- No Shizuku dependency.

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

## 📱 Application Workflow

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
      Error History  Notification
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

### Prerequisites

Make sure you have installed:

- Flutter SDK
- Dart SDK
- Android Studio
- Android SDK
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/AkshayKPrajapati/LogScope.git
```

### 2. Navigate to the Project

```bash
cd LogScope
```

### 3. Install Dependencies

```bash
flutter pub get
```

### 4. Check Flutter Environment

```bash
flutter doctor
```

### 5. Run the Application

```bash
flutter run
```

> These commands assume the Flutter source code and Android project files are committed to the repository.

---

## 🧪 Testing

Before a release, verify the following:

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
- [ ] Advanced debugging capabilities
- [ ] More device compatibility improvements

*Checklist items describe the current starter implementation and planned work. Device-level validation is still required.*

---

## 🔐 Privacy & Security

LogScope follows a local-first approach to data management.

- Error reports are stored locally.
- No cloud crash-reporting service is required.
- No root access is required.
- No Shizuku integration is required.
- Users control when and where they share reports.

LogScope does not claim unrestricted monitoring of other applications.

---

## 💖 Sponsorship & Support

### Help Us Build LogScope!

LogScope is an independent development project. Building and maintaining a useful debugging platform requires development resources, infrastructure, testing devices, and ongoing maintenance.

We welcome individuals, developers, companies, organizations, and technology partners who are interested in supporting the project.

Your sponsorship can help us improve LogScope, introduce new features, and make the application more reliable and accessible to developers.

### 🤝 Areas Where You Can Help

| Sponsorship Area | How Your Support Helps |
|---|---|
| 🗄️ Database | Database hosting, storage, and management infrastructure |
| 🌐 Domain | Domain registration and renewal |
| ☁️ Hosting | Cloud hosting, servers, and deployment infrastructure |
| 💰 Financial Support | Development costs, maintenance, and operational expenses |
| 🖥️ Infrastructure | Cloud resources, APIs, and development tools |
| 📱 Testing Devices | Android devices for compatibility and performance testing |
| 🔧 Development Tools | Software licenses, subscriptions, and developer tools |
| 🚀 Project Development | Supporting new features, improvements, and future releases |
| 📢 Marketing & Promotion | Helping increase project visibility and developer adoption |
| 🤝 Technical Collaboration | Development contributions, technical guidance, and partnerships |

### Why Sponsor LogScope?

- Support an independent developer project.
- Help improve Android debugging tools.
- Contribute to open development and innovation.
- Help maintain infrastructure and development resources.
- Become part of the project's growth journey.

### Interested in Sponsoring?

If you or your organization would like to sponsor LogScope through financial contributions, infrastructure, services, technical resources, or other forms of support, please contact us.

**Email:** [alkshayprajapatipro@gmail.com](mailto:alkshayprajapatipro@gmail.com)

We appreciate every contribution, whether financial, technical, or through resources and services.

> Every bit of support helps us build something better for the developer community. ❤️

---

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome.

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

When reporting a bug, please include:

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
- Email: [alkshayprajapatipro@gmail.com](mailto:alkshayprajapatipro@gmail.com)

---

## ⭐ Support the Project

If you find LogScope useful:

- ⭐ Star this repository.
- 🐛 Report bugs and suggest improvements.
- 📢 Share the project with other developers.
- 🤝 Contribute to development.
- 💖 Consider sponsoring the project.

Every star, contribution, and sponsorship helps LogScope grow.

---

## 📄 License

The project license has not yet been finalized.

Until a license is added to this repository, do not assume that unrestricted reuse, redistribution, or modification is permitted.

---

**LogScope — Made for developers who want to understand errors and debug better.**
