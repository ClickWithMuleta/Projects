# Android Quiz App

[![Java](https://img.shields.io/badge/Java-25%20LTS-ed8b00?style=flat-square&logo=openjdk&logoColor=white)](https://www.java.com/)
[![Android SDK](https://img.shields.io/badge/Android%20SDK-API%2021..32-3ddc84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com/)
[![SQLite](https://img.shields.io/badge/SQLite-Local%20DB-003b57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![AndroidX](https://img.shields.io/badge/AndroidX-AppCompat%20%7C%20Material%20%7C%20ConstraintLayout-3ddc84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com/jetpack/androidx)
[![Gradle](https://img.shields.io/badge/Gradle-7.4-02303a?style=flat-square&logo=gradle&logoColor=white)](https://gradle.org/)
[![AGP](https://img.shields.io/badge/AGP-7.3.1-3ddc84?style=flat-square&logo=androidstudio&logoColor=white)](https://developer.android.com/studio/releases/gradle-plugin)

An Android quiz application for practicing Android development knowledge. Students can register, sign in, choose a chapter, take a timed multiple-choice quiz, and view their score. An administrator can register or remove students and review quiz results.

## Features

- Student registration with name, student ID, gender, and department.
- Student sign-in using the registered first name and student ID.
- Four chapter selections, each with a multiple-choice quiz.
- One-minute quiz timer, answer feedback, and score summary.
- Local storage for student details and quiz results.
- Administrator tools for managing students and viewing results.

## Technology

- Java
- Android SDK (compile/target SDK 32; minimum SDK 21)
- SQLite for on-device data storage
- AndroidX AppCompat, Material Components, and ConstraintLayout
- Gradle 7.4 and Android Gradle Plugin 7.3.1

## Requirements

- Android Studio with Android SDK 32 and Android Build Tools 30.0.3 installed.
- JDK 11 for the Gradle 7.4 build.
- An Android device or emulator running Android 5.0 (API 21) or later.

## Getting started

1. Clone or download this repository.
2. Open the project directory in Android Studio.
3. Allow Android Studio to sync the Gradle project and install any missing SDK components.
4. Run the `app` configuration on an emulator or connected Android device.

To build a debug APK from a terminal in the project directory:

```shell
gradlew.bat assembleDebug
```

The APK is generated at `app/build/outputs/apk/debug/app-debug.apk`.

## Using the app

### Student

1. Ask the administrator to register your student ID.
2. On the login screen, enter your registered **first name** as the username and your **student ID** as the password.
3. Select one of the four chapters and start the quiz.
4. Answer each question before the one-minute timer expires. The results screen shows correct and incorrect answer counts.

### Administrator

The current administrator login is hard-coded in `LoginPage.java`:

| Username | Password |
| -------- | -------- |
| `user`   | `1234`   |

Use the administrator dashboard to register students, delete students, or review saved quiz results.

## Project structure

```text
AndroidQuizApp/
├── app/
│   ├── src/main/java/com/example/androidquizapp/  # Activities, quiz logic, and SQLite helper
│   ├── src/main/res/                              # Layouts, images, and app resources
│   └── build.gradle                               # App SDK settings and dependencies
├── gradle/wrapper/                                # Gradle wrapper configuration
├── build.gradle                                   # Android Gradle Plugin configuration
└── settings.gradle                                # Gradle project settings
```
