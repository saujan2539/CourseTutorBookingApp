# Course Tutor Booking App (캠퍼스 튜터 예약 시스템)

**Final Native Android Application Project**  
**Course:** Native Android App Development Using AI  
**Professor:** Prof. Seo Yeon-kyeong (서연경 교수)  
**Institution:** Incheon Jaeneung University (JEI University), Dept. of AI Software & Computer Information  
**Developer:** Saujan Ngyasur (Student ID: 2025621070)  
**GitHub Repository:** [https://github.com/saujan2539/CourseTutorBookingApp](https://github.com/saujan2539/CourseTutorBookingApp)

---

## 📱 Project Overview

**Course Tutor Booking App** is a native Android application developed with Kotlin, Jetpack Navigation, and Room SQLite Database. It allows university students to browse academic subjects, view verified course professors and tutors, schedule 1-on-1 tutoring sessions with real-time date and time validation, and manage their reservations offline.

### Key Highlights
* **6 Main Flow Screens:** Home ➔ Course Selection ➔ Tutor Selection ➔ Booking Form ➔ Booking Confirmation ➔ My Bookings History.
* **Real Academic Curriculum:** Features 6 real university subjects (Front-end Framework, Full Stack Application, Kubernetes, Capstone, AI App, Deep Learning Framework Advanced) taught by JEIU faculty.
* **Persistent Local Storage:** Uses Android Architecture Components (Room Database v2) with DAO and Entity models to persist booking records.
* **Smart Validation:** DatePicker and TimePicker dialogs with automated past-date rejection and dynamic duration calculations (30 minutes to 3 hours).

---

## 🛠️ Technology Stack & Dependencies

| Category | Technology / Library | Version / Detail |
|---|---|---|
| **Language** | Kotlin | 1.9.x (Target JVM 11) |
| **Minimum SDK** | Android SDK 24 (Android 7.0 Nougat) | Compatible with 95%+ devices |
| **Target / Compile SDK** | Android SDK 34 / 35 | Modern Android Standards |
| **Architecture** | Single-Activity MVVM + Jetpack Navigation | Clean separation of concerns |
| **UI Components** | Jetpack ViewBinding, Material Components 3 | Responsive CardViews, Floating Action Buttons |
| **Local Database** | Room Database (SQLite Engine) | Version 2 with automated migrations |
| **Concurrency** | Kotlin Coroutines (`Dispatchers.IO`, `lifecycleScope`) | Thread-safe background DB access |
| **Build Tool** | Gradle Kotlin DSL (`build.gradle.kts`) | AGP 8.x |

---

## 📂 Project Directory Structure

```text
CourseTutorBookingApp/
├── app/
│   ├── src/main/
│   │   ├── AndroidManifest.xml
│   │   ├── java/com/campustutor/app/
│   │   │   ├── MainActivity.kt               # Single host activity managing NavHostFragment
│   │   │   ├── adapter/                      # RecyclerView Adapters
│   │   │   │   ├── CourseAdapter.kt          # Course list card adapter
│   │   │   │   ├── TutorAdapter.kt           # Tutor profile list adapter
│   │   │   │   └── BookingListAdapter.kt     # "My Bookings" list adapter with delete actions
│   │   │   ├── data/                         # Data layer & Local Database
│   │   │   │   ├── CourseRepository.kt       # In-memory repository with real JEIU courses/faculty
│   │   │   │   └── local/
│   │   │   │       ├── AppDatabase.kt        # Room database singleton (Version 2)
│   │   │   │       ├── BookingDao.kt         # Room DAO for CRUD queries
│   │   │   │       ├── BookingEntity.kt      # Bookings table schema
│   │   │   │       ├── CourseEntity.kt       # Courses table schema
│   │   │   │       └── TutorEntity.kt        # Tutors table schema
│   │   │   ├── model/                        # Domain models (Course, Tutor)
│   │   │   ├── ui/                           # UI Fragments
│   │   │   │   ├── home/HomeFragment.kt
│   │   │   │   ├── list/CourseListFragment.kt
│   │   │   │   ├── tutor/TutorListFragment.kt
│   │   │   │   ├── booking/BookingFragment.kt
│   │   │   │   ├── complete/CompleteFragment.kt
│   │   │   │   └── bookings/BookingListFragment.kt
│   │   │   └── util/NavKeys.kt               # Bundle argument navigation keys
│   │   └── res/
│   │       ├── layout/                       # Clean XML layouts with ViewBinding
│   │       ├── navigation/nav_graph.xml      # Jetpack Navigation component graph
│   │       └── values/                       # colors.xml, strings.xml, themes.xml
├── build.gradle.kts                          # Project-level build configuration
├── settings.gradle.kts                       # Module include settings
└── README.md                                 # Technical documentation
```

---

## 🚀 How to Install and Run the Project

### Prerequisites
1. **Android Studio:** Ladybug (2024.2.1) or newer.
2. **JDK:** Java Development Kit 11 or 17.
3. **Android Device / Emulator:** API Level 24+ with Google APIs.

### Steps to Run
1. **Clone or Open the Repository:**
   * Open Android Studio.
   * Select **File ➔ Open...** and navigate to `CourseTutorBookingApp`.
2. **Sync Gradle:**
   * Allow Android Studio to download dependencies and index the project.
   * If prompted, click **Sync Project with Gradle Files**.
3. **Build the Project:**
   * Go to **Build ➔ Rebuild Project** or run `./gradlew assembleDebug` in the terminal.
4. **Launch on Emulator / Device:**
   * Select your target device from the top device dropdown (e.g. Pixel 8 API 34).
   * Click **Run (▶ / Shift + F10)**.

---

## 💾 Database Schema (`AppDatabase` - Room v2)

### Table: `bookings`
| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER PRIMARY KEY AUTOINCREMENT` | Unique reservation identifier |
| `tutorId` | `INTEGER` | Identifier of the selected tutor/professor |
| `studentName` | `TEXT` | Name of the student booking the session |
| `topic` | `TEXT` | Subject and discussion topic |
| `bookingDate` | `TEXT` | Session date (Format: `YYYY-MM-DD`) |
| `bookingTime` | `TEXT` | Session start time (Format: `HH:MM`) |
| `bookingDays` | `INTEGER` | Session duration in minutes (e.g. 60, 120 min) |
| `status` | `TEXT` | Reservation state (`Confirmed`, `Pending`, `Completed`) |

---

## 🎯 Screen & Feature Flow

1. **Home Screen (`HomeFragment`):**
   * Displays welcome banner, quick stats, and navigation cards to start a new booking or view existing bookings.
2. **Course Selection Screen (`CourseListFragment`):**
   * Displays 6 real university courses with course codes and icons. Clicking a course filters available tutors.
3. **Tutor Selection Screen (`TutorListFragment`):**
   * Shows professor profiles, department names, hourly rates, and bios.
4. **Booking Form (`BookingFragment`):**
   * Allows student to select Date (with past-date validation), Start Time (via TimePicker), Duration in hours/minutes, and enter Student Name and Study Topic.
5. **Confirmation Screen (`CompleteFragment`):**
   * Summarizes the booked session, displays a confirmation badge, and provides direct links to return Home or check saved bookings.
6. **My Bookings (`BookingListFragment`):**
   * Reads from Room Database and lists all active reservations. Includes options to view full details or delete/cancel bookings.
