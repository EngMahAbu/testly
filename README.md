# 📝 Exam App – Online Examination Application

<h3 align="center">A Smart and Interactive Examination Experience Built with Flutter 🎓</h3>

<p align="center">
  A Flutter-based examination application designed to provide users with a simple and efficient way to take exams, answer questions, and review their results.
</p>

<p align="center">
  <b>Built with Flutter • Dart • BLoC • Clean Architecture</b>
</p>

---

## 📱 App Screenshots

Explore the application through the following screenshots:

<!-- Replace the image URLs with your actual GitHub screenshot links -->

<table>
  <tr>
    <td align="center">
      <b>Login Screen</b><br/>
      <img src="https://github.com/EngMahAbu/testly/blob/exam-version-0.0.1/assets/screenshots/Screenshot%202026-12-07%20154255.png" width="300" alt="Login Screen"/>
    </td>
    <td align="center">
      <b>Login Screen</b><br/>
      <img src="https://github.com/EngMahAbu/testly/blob/exam-version-0.0.1/assets/screenshots/Screenshot%202026-12-07%20154337.png" width="300" alt="Login Screen"/>
    </td>
    <td align="center">
      <b>Login Screen</b><br/>
      <img src="https://github.com/EngMahAbu/testly/blob/exam-version-0.0.1/assets/screenshots/Screenshot%202026-12-07%20154354.png" width="300" alt="Forget Password Screen"/>
    </td>
    <td align="center">
      <b>Home Screen</b><br/>
      <img src="https://github.com/EngMahAbu/testly/blob/exam-version-0.0.1/assets/screenshots/Screenshot%202026-12-07%20154507.png" width="300" alt="Exam Screen"/>
    </td>
    <td align="center">
      <b>Home Screen</b><br/>
      <img src="https://github.com/EngMahAbu/testly/blob/exam-version-0.0.1/assets/screenshots/Screenshot%202026-12-07%20154446.png" width="300" alt="Profile Screen"/>
    </td>
    <td align="center">
      <b>Exams Screen</b><br/>
      <img src="https://github.com/EngMahAbu/testly/blob/exam-version-0.0.1/assets/screenshots/Screenshot%202026-12-07%20160601.png" width="300" alt="Result Exam Screen"/>
    </td>
  </tr>
 
</table>

---

## 📖 About The Project

**Exam App** is a mobile examination application developed using Flutter and Dart.

The application aims to simplify the online examination process by providing an interactive environment where users can access exams, answer questions, submit their responses, and view their results.

The project focuses on clean code, scalable architecture, efficient state management, REST API integration, and a smooth user experience.

## ✨ Features

- 🔐 **Authentication:** User login and authentication.
- 🏠 **Home:** Access the main application features.
- 📚 **Exams:** Browse and access available examinations.
- ❓ **Questions:** Answer exam questions through an interactive interface.
- ⏱️ **Exam Experience:** Navigate through exam questions and complete examinations.
- 📊 **Results:** View examination results and performance.
- 👤 **Profile:** Access and manage user information.
- 🔒 **Secure Storage:** Store sensitive authentication data securely.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Framework | Flutter |
| Programming Language | Dart |
| State Management | BLoC / Cubit |
| Architecture | Clean Architecture |
| Design Principles | SOLID Principles |
| Design Patterns | Repository Pattern |
| Dependency Injection | GetIt, Injectable |
| Networking | Dio, Retrofit |
| Navigation | GoRouter |
| Local Storage | Hive |
| Secure Storage | Flutter Secure Storage |
| Backend Communication | REST APIs |
| Version Control | Git & GitHub |

## 🏗️ Project Architecture

The application follows **Clean Architecture**, ensuring separation of concerns, maintainability, testability, and scalability.

The codebase is divided into three main layers:

### 1. Presentation Layer

Responsible for the user interface and application interaction.

- Screens and reusable widgets.
- Cubits and states.
- UI state management.
- User interaction handling.

### 2. Domain Layer

Contains the core business logic of the application.

- Entities.
- Use Cases.
- Repository Contracts.

### 3. Data Layer

Responsible for data management and external communication.

- Data Sources.
- API Services.
- Data Models.
- Repository Implementations.
- JSON Serialization.

## 🔌 Backend Integration

The application communicates with backend services through RESTful APIs.

Key technologies and practices include:

- Dio for HTTP requests.
- Retrofit for API service generation.
- JSON serialization and deserialization.
- Repository Pattern for data handling.
- Authentication and secure token management.
- Centralized network configuration and error handling.

## 🧠 State Management

BLoC and Cubit are used to manage application states and separate business logic from the user interface.

This approach helps provide:

- Predictable state transitions.
- Separation of UI and business logic.
- Reusable state management components.
- Easier testing and maintenance.

## 💾 Local Data Storage

The application uses local storage solutions to manage application data.

- **Hive:** Local data persistence.
- **Flutter Secure Storage:** Secure storage for sensitive information such as authentication tokens.

## 💉 Dependency Injection

GetIt and Injectable are used to manage dependencies and provide a scalable dependency injection setup.

This helps reduce tight coupling and makes application components easier to test and maintain.

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Flutter SDK
- Dart SDK
- Android Studio or Visual Studio Code
- Git

### Installation

**1. Clone the repository**

```bash
git clone <repository-url>
```

**2. Navigate to the project directory**

```bash
cd <project-folder>
```

**3. Install dependencies**

```bash
flutter pub get
```

**4. Generate required files**

```bash
dart run build_runner build --delete-conflicting-outputs
```

**5. Run the application**

```bash
flutter run
```

## 👨‍💻 My Contributions

As a Flutter Developer, my contributions included:

- Developing responsive and reusable Flutter UI components.
- Implementing application features using BLoC and Cubit.
- Applying Clean Architecture principles and SOLID concepts.
- Integrating REST APIs using Dio and Retrofit.
- Implementing dependency injection using GetIt and Injectable.
- Managing local data using Hive.
- Implementing secure local storage.
- Collaborating with team members using Git and GitHub.

## 👥 Team Members

- Add team member names here.

## 📂 Project Structure

```text
lib/
├── config/
│   ├── di/
│   ├── routes/
│   └── theme/
│
├── core/
│   ├── api/
│   ├── base/
│   ├── constants/
│   ├── errors/
│   ├── storage/
│   └── utils/
│
├── features/
│   ├── auth/
│   ├── home/
│   ├── exams/
│   ├── questions/
│   ├── results/
│   └── profile/
│
└── main.dart
```

*Note: Adjust the structure above to match the actual repository folders and features.*

## 📌 Project Status

Developed as a Flutter application project.

---

<p align="center">
  <b>Made with ❤️ using Flutter & Dart</b>
</p>
