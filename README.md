# Experiment 5 – Android Notifications

## Student Information

**Name:** Yashas B Reddy
**USN:** 25MCAR0231

---

## Aim

To create an Android application to display notifications using the Android Notification API.

---

## Objective

The objective of this experiment is to understand how notifications are created and displayed in an Android application using notification channels, notification managers, and notification permissions.

---

## Concept / Technology Used

Android Notifications are messages displayed outside the application's main user interface. They are used to provide information, alerts, updates, or reminders to the user.

This experiment demonstrates the use of:

- Android Studio
- Kotlin
- XML
- Android SDK
- NotificationManager
- NotificationChannel
- NotificationCompat
- Runtime Notification Permission

---

## Scenario

A blue-themed Android application named **NotificationDemo** is developed to demonstrate the working of Android notifications.

The application displays the student's name and USN along with a notification message input field.

The user can enter a notification message and click the **SHOW NOTIFICATION** button. The application then creates and displays the notification in the Android notification panel.

This scenario demonstrates how an Android application can communicate information to the user through system notifications.

---

## Features

- Blue-themed user interface
- Student Name and USN display
- Notification message input field
- Show Notification button
- Android Notification Channel
- Runtime notification permission
- Custom notification message
- Notification displayed in the notification panel
- Simple and user-friendly interface

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Android Studio | Android application development |
| Kotlin | Programming language |
| XML | User interface design |
| Android SDK | Android application framework |
| NotificationManager | Managing notifications |
| NotificationChannel | Creating notification channels |
| NotificationCompat | Building notifications |
| Gradle | Project build and dependency management |

---

# Project Folder and File Structure

The project contains the following main folders and files:

```text
NotificationDemo/
│
├── .gradle/
├── .idea/
├── .kotlin/
│
├── app/
│   └── src/
│       └── main/
│           ├── AndroidManifest.xml
│           │
│           ├── java/
│           │   └── com.example.notificationdemo/
│           │       └── MainActivity.kt
│           │
│           └── res/
│               ├── drawable/
│               ├── layout/
│               │   └── activity_main.xml
│               ├── mipmap/
│               ├── values/
│               └── xml/
│
├── build/
├── gradle/
│
├── exp5_screenshots/
│   ├── 1.png
│   ├── 2.png
│   └── 3.png
│
├── .gitignore
├── build.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── local.properties
├── settings.gradle.kts
└── README.md