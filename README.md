# Doctor–Patient Appointment System

An Android app built with Kotlin and Jetpack Compose. Patients can find a doctor, choose an available time, confirm a booking, and message their doctor in the same app.

## Features

- **Account access** — Create an account and sign in with email and password.
- **Doctor search** — Browse doctors by category or use the search bar.
- **Appointments** — Choose a date and time, review the confirmation, and view booked appointments.
- **Messaging** — Chat in real time, see who is active, and check unread message counts.

## Screenshots

### Find a doctor

| Home | Doctor directory | Search |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/86be0045-7a59-4d93-be5a-9148ca88c820" alt="Home dashboard with doctor categories" width="240"> | <img src="https://github.com/user-attachments/assets/54deb36e-4943-4613-8ab7-df718fd8b671" alt="List of doctors" width="240"> | <img src="https://github.com/user-attachments/assets/5a83c1f3-755d-4ff3-b49d-f106b4aa9b91" alt="Doctor search screen" width="240"> |

### Book an appointment

| Select a time | Booking confirmation | My appointments |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/2c9b9984-bf4b-4ae7-899f-c38e82e14158" alt="Appointment date and time selection" width="240"> | <img src="https://github.com/user-attachments/assets/e60d3202-7fc8-4cdd-b26d-79244b28703c" alt="Confirmed appointment" width="240"> | <img src="https://github.com/user-attachments/assets/d7ccfd2b-f411-4966-91da-7298eb730416" alt="List of booked appointments" width="240"> |

<details>
<summary>View messaging and account screens</summary>

### Messaging

| Chats | Conversation | Conversation detail |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/63fa2855-e8a4-41c2-98d2-4780f7b0a62c" alt="List of conversations" width="240"> | <img src="https://github.com/user-attachments/assets/89b2eb3b-058d-44a3-9bd9-8b474f0547fe" alt="Chat with a doctor" width="240"> | <img src="https://github.com/user-attachments/assets/ba620f32-7bee-4f3f-b625-50866acf2506" alt="Second view of a chat with a doctor" width="240"> |

### Account access

| Sign in | Create an account |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/08534e41-4b85-49b6-b235-f6fabe0708c4" alt="Sign-in form" width="240"> | <img src="https://github.com/user-attachments/assets/5c1e4d9a-e080-44da-a24e-3b1628b17f13" alt="Account registration form" width="240"> |

</details>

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
git clone https://github.com/rdivakar31/AppointmentSystem.git
cd AppointmentSystem
```

Open the folder containing `settings.gradle.kts` in Android Studio. If you downloaded a ZIP, extract it and open that folder directly.

### 2. Configure Firebase

1. Find the Android application ID in the app module’s Gradle configuration.
2. Register the app with that ID in a Firebase project you control.
3. Download the configuration file for the registered app and save it as `app/google-services.json`.
4. Enable **Email/Password** in Firebase Authentication. If you plan to use Google or Facebook sign-in, configure those providers as well.

### 3. Launch the app

Sync the project with Gradle, select the `app` run configuration, choose an emulator or connected Android device, and click **Run**.
