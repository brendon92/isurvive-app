# ISurVive 🛡️

**Offline-First Survival Guide & Crisis Management App**

ISurVive is a comprehensive mobile application designed to provide critical information and tools during emergencies, even without an internet connection. Built with **Flutter**, it combines a robust local knowledge base with AI-assisted features to help users navigate crises effectively.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Offline First](https://img.shields.io/badge/Offline-First-green?style=for-the-badge)

## 🚀 Features

- **📚 Offline Knowledge Base**: Access critical survival guides, first aid manuals, and military strategies (based on public reports) anywhere.
- **🗺️ Emergency Maps**: Integrated map tools for locating shelters and safe zones (requires initial cache or local data).
- **🤖 AI Assistant (Local/Hybrid)**: Intelligent search and summarization of survival protocols using local LLM integration (planned).
- **🚨 Crisis Tools**: Built-in SOS signaling, flashlight, and Morse code utilities.

## 🏗️ Architecture

The app follows **Clean Architecture** principles to ensure scalability and testability:

- **Presentation Layer**: Flutter UI with Riverpod for state management.
- **Domain Layer**: Business logic and use cases (e.g., `GetSurvivalGuide`, `CalculateRoute`).
- **Data Layer**: Repositories handling local storage (Isar/Hive) and optional remote sync.

## 🛠️ Tech Stack

- **Framework**: Flutter & Dart
- **State Management**: Riverpod
- **Local Database**: Isar / Hive
- **Maps**: flutter_map (OpenStreetMap)
- **AI Integration**: LangChain (Dart) / Local LLM bindings

## 🏁 Quick Start

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/brendon92/portfolio.git
    cd portfolio/flutter/ISurVive
    ```

2.  **Install dependencies**:
    ```bash
    flutter pub get
    ```

3.  **Run the app**:
    ```bash
    flutter run
    ```

## 📸 Screenshots

*(Placeholders for future screenshots)*

| Home Screen | Survival Guide | Map View |
|:-----------:|:--------------:|:--------:|
| ![Home](docs/home_placeholder.png) | ![Guide](docs/guide_placeholder.png) | ![Map](docs/map_placeholder.png) |

## 🤝 Contributing

Contributions are welcome! Please read our [Contributing Guidelines](../../CONTRIBUTING.md) before submitting a PR.
