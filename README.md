# B5 – NeutriFIT: Calorie Counter & Diet Planner

NeutriFIT is a Flutter-based calorie counter and diet planner designed to help users track their daily calorie intake, log meals, plan vegetarian diets, monitor water consumption, and track nutrition progress. It features a modern interface built with Flutter and Material Design 3.

## 🔗 Important Links

- 🌐 **Live Web App:** [Open NeutriFIT](https://neutrifit-e4cec.web.app/)
- 📱 **Android APK:** [Download NeutriFIT APK](https://github.com/HarshKumar-404/FLUTTER-PROJECT-B5---Calorie-Counter-Diet-Planner/releases/download/v1.0.0/NeutriFIT.apk)
- 📦 **GitHub Repository:** [B5 – Calorie Counter & Diet Planner](https://github.com/HarshKumar-404/FLUTTER-PROJECT-B5---Calorie-Counter-Diet-Planner)
- 🔥 **Firebase Project Console:** [Open Firebase Console](https://console.firebase.google.com/project/neutrifit-e4cec/overview)

## ✨ Features

- **Calorie Tracking** – Track daily calorie intake.
- **Food Logging** – Record food items and daily meals.
- **Diet Planning** – Plan meals with vegetarian food options.
- **Progress Tracking** – Monitor nutrition and progress over time.
- **Water Tracking** – Keep track of daily water intake.
- **Modern UI** – User interface built with Flutter and Material Design 3.
- **Local Data Storage** – Store app data using SharedPreferences.
- **Cross-Platform Project** – Flutter project includes platform folders for Android, iOS, web, Windows, Linux, and macOS. Support depends on platform configuration and testing.

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Frontend | Flutter |
| Programming Language | Dart |
| UI Framework | Material Design 3 |
| Local Storage | SharedPreferences |
| Web Hosting | Firebase Hosting |
| Version Control | Git and GitHub |
| Android Build | Flutter APK |

## 📂 Project Structure

```text
FLUTTER-PROJECT-B5---Calorie-Counter-Diet-Planner/
├── android/                    # Android platform files
├── ios/                        # iOS platform files
├── lib/                        # Main Dart source code
├── test/                       # Test files
├── web/                        # Web application files
├── windows/                    # Windows platform files
├── linux/                      # Linux platform files
├── macos/                       # macOS platform files
├── pubspec.yaml                # Dependencies and configuration
├── pubspec.lock                # Locked dependency versions
├── firebase.json               # Firebase Hosting configuration
├── .firebaserc                 # Firebase project configuration
├── analysis_options.yaml       # Dart analysis rules
├── .gitignore                  # Git ignored files
└── README.md                   # Project documentation
```

## 🚀 Getting Started

### Prerequisites

Install the following tools to run the project locally:

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- [Dart SDK](https://dart.dev/get-dart)
- [Android Studio](https://developer.android.com/studio) or [Visual Studio Code](https://code.visualstudio.com/)
- An Android emulator, compatible physical device, or configured web browser

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/HarshKumar-404/FLUTTER-PROJECT-B5---Calorie-Counter-Diet-Planner.git
```

**2. Navigate to the project directory**

```bash
cd FLUTTER-PROJECT-B5---Calorie-Counter-Diet-Planner
```

**3. Install dependencies**

```bash
flutter pub get
```

**4. Run the application**

```bash
flutter run
```

To run the application in Chrome:

```bash
flutter run -d chrome
```

## 🌐 Run the Web Application Locally

Build the Flutter web application:

```bash
flutter build web
```

The generated web files will be available in the `build/web` directory.

To test the production build locally, serve the contents of `build/web` using a local HTTP server.

## 📱 Build the Android APK

To generate a release APK locally, run:

```bash
flutter build apk --release
```

The generated APK will be available at:

```text
build/app/outputs/flutter-apk/app-release.apk
```

You can install this APK on a compatible Android device.

### Download the Ready-to-Install APK

You can download the prebuilt NeutriFIT Android APK directly:

**[📥 Download NeutriFIT – Android APK](https://github.com/HarshKumar-404/FLUTTER-PROJECT-B5---Calorie-Counter-Diet-Planner/releases/download/v1.0.0/NeutriFIT.apk)**

## 🔥 Firebase Hosting Deployment

The project uses Firebase Hosting for its deployed web application.

### Prerequisites

- Install the [Firebase CLI](https://firebase.google.com/docs/cli).
- Sign in using a Google account that has access to the Firebase project.
- Ensure the Firebase project and Hosting configuration are correct.

### Deployment Steps

**1. Sign in to Firebase**

```bash
firebase login
```

**2. Select the Firebase project**

```bash
firebase use neutrifit-e4cec
```

**3. Build the Flutter web application**

```bash
flutter build web
```

**4. Deploy the application**

```bash
firebase deploy
```

After successful deployment, open the live application:

**[https://neutrifit-e4cec.web.app/](https://neutrifit-e4cec.web.app/)**

### Firebase Project Console

[Open NeutriFIT Firebase Console](https://console.firebase.google.com/project/neutrifit-e4cec/overview)

**Note:** Firebase Console access requires appropriate Google account permissions. Never upload private credentials, service-account keys, or secrets to a public repository.

## 🎯 Try NeutriFIT

Explore the application directly through your browser or download the Android APK.

| Platform | Link |
|---|---|
| 🌐 Web Application | [Launch NeutriFIT](https://neutrifit-e4cec.web.app/) |
| 📱 Android Application | [Download APK](https://github.com/HarshKumar-404/FLUTTER-PROJECT-B5---Calorie-Counter-Diet-Planner/releases/download/v1.0.0/NeutriFIT.apk) |
| 💻 Source Code | [View GitHub Repository](https://github.com/HarshKumar-404/FLUTTER-PROJECT-B5---Calorie-Counter-Diet-Planner) |

## 🔮 Future Improvements

- Detailed nutritional breakdowns
- Weekly and monthly nutrition reports
- Personalized meal recommendations
- Enhanced progress visualizations
- Expanded food database and nutrition information
- Additional meal planning options

## 👨‍💻 Author

**GitHub:** [@HarshKumar-404](https://github.com/HarshKumar-404)

## 📄 License

This project is available for educational and development purposes. A formal open-source license can be added to specify permissions for use, modification, and distribution.

---

**NeutriFIT – Track your food. Plan your nutrition. Monitor your progress.**
