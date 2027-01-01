# Doctor–Patient Appointment System

An Android app built with Kotlin and Jetpack Compose. Patients can find a doctor, choose an available time, confirm a booking, and message their doctor in the same app.

## Features

- **Account access** — Create an account and sign in with email and password.
- **Doctor search** — Browse doctors by category or use the search bar.
- **Appointments** — Choose a date and time, review the confirmation, and view booked appointments.
- **Messaging** — Chat in real time, see who is active, and check unread message counts.

## Technology

| Component | Implementation |
| --- | --- |
| Language | Kotlin |
| User interface | Jetpack Compose and Material 3 |
| Navigation | Navigation Compose with `NavController` |
| Authentication | Firebase Authentication |
| Local storage | Room |
| Dependency injection | Hilt |

## Run the app locally

### 1. Get the source code

```bash
git clone https://github.com/rdivakar31/DoctorPatientAppointmentSystem.git
cd DoctorPatientAppointmentSystem
```

Open the folder containing `settings.gradle.kts` in Android Studio. If you downloaded a ZIP, extract it and open that folder directly.

### 2. Configure Firebase

1. Find the Android application ID in the app module’s Gradle configuration.
2. Register the app with that ID in a Firebase project you control.
3. Download the configuration file for the registered app and save it as `app/google-services.json`.
4. Enable **Email/Password** in Firebase Authentication. If you plan to use Google or Facebook sign-in, configure those providers as well.

### 3. Launch the app

Sync the project with Gradle, select the `app` run configuration, choose an emulator or connected Android device, and click **Run**.
