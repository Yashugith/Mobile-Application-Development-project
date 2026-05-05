# ನಲ್ಲ ನುಡಿ — Nalla-Nudi

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white"/>
  <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white"/>
  <img src="https://img.shields.io/badge/Architecture-MVVM-1565C0?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Database-Room%20DB-FF6F00?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Works-100%25%20Offline-2E7D32?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Min%20SDK-API%2024-red?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Target%20SDK-API%2034-blue?style=for-the-badge"/>
</p>

<p align="center">
  <b>A Technical Bridge Dictionary for Kannada-Medium Students</b><br/>
  <i>ಕನ್ನಡ ಮಾಧ್ಯಮ ವಿದ್ಯಾರ್ಥಿಗಳಿಗಾಗಿ ತಾಂತ್ರಿಕ ಪದ ನಿಘಂಟು</i>
</p>

---

## 📖 About The Project

Students from Kannada-medium schools often face a challenge when transitioning to English for higher education. They understand the **concepts** but struggle with **Technical Vocabulary** — terms like Photosynthesis, Trigonometry, Depreciation.

Standard dictionaries are too broad and don't help with specific subjects.

**Nalla-Nudi** is a bridge dictionary built for this transition phase. A student can:
- Search an English scientific or mathematical term
- Get a clear, contextual explanation in simple Kannada
- Hear how to pronounce the English word correctly
- Save difficult words and revise them with Flashcards

> *"ನಲ್ಲ ನುಡಿ" = "Good Word / Right Word" in Kannada*

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔍 **Instant Search** | Search in English or ಕನ್ನಡ — results under 200ms via Room DB |
| 📚 **Subject Filters** | Filter terms by Science, Math, or Commerce |
| 🔊 **Voice Guide** | Tap to hear the correct English pronunciation (Android TTS) |
| 📌 **My List** | Save difficult words for daily revision |
| 🃏 **Flashcards** | Flip-card style revision with 3D animation |
| 📖 **Word of the Day** | Random technical term shown on the home screen |
| 📴 **100% Offline** | No internet needed — Room DB pre-loaded on first install |

---

## 📱 App Screenshots

> _Add your screenshots here after building and running the app_

| Home Screen | Search Screen | My List | Flashcard |
|---|---|---|---|
| Word of Day + Quick Actions | Filter & Search Terms | Saved Words | Flip to Reveal Meaning |

---

## 🏗️ Architecture

This project follows **MVVM (Model-View-ViewModel)** with the **Repository Pattern** — the industry standard for modern Android development.

```
UI Layer  ──────────────────────────────────────────
  SplashActivity → MainActivity
  Fragments: Home | Search | MyList | Flashcard
         │
         ▼
ViewModel Layer ────────────────────────────────────
  GlossaryViewModel
  (LiveData + switchMap + Coroutines)
         │
         ▼
Repository Layer ───────────────────────────────────
  GlossaryRepository
  (Single source of truth)
         │
         ▼
Data Layer ─────────────────────────────────────────
  GlossaryDao  ──►  Room DB (SQLite)
  GlossaryDataProvider (seed data on first install)
```

---

## 🛠️ Tech Stack

### Language & Core
| Tech | Version | Purpose |
|---|---|---|
| **Kotlin** | 1.9.10 | 100% Kotlin — no Java |
| **KSP** (Kotlin Symbol Processing) | 1.9.10-1.0.13 | Room annotation processing (faster than KAPT) |
| **Coroutines** | 1.7.3 | Background DB operations, non-blocking |

### Android Jetpack
| Library | Version | Purpose |
|---|---|---|
| **Room DB** | 2.6.1 | Local SQLite with ORM — instant offline search |
| **ViewModel** | 2.7.0 | UI state holder, survives configuration changes |
| **LiveData** | 2.7.0 | Reactive data streams to update UI automatically |
| **Navigation Component** | 2.7.7 | Fragment navigation + back stack management |
| **ViewBinding** | — | Type-safe XML view references, no `findViewById` |

### UI & Design
| Library | Version | Purpose |
|---|---|---|
| **Material Design 3** | 1.11.0 | Cards, Chips, Buttons, Bottom Navigation |
| **ConstraintLayout** | 2.1.4 | Responsive and flexible layouts |
| **RecyclerView + ListAdapter** | 1.3.2 | Efficient scrollable term list with DiffUtil |
| **CardView** | 1.0.0 | Term result cards and Flashcard UI |
| **ChipGroup** | — | Subject filter buttons (Science / Math / Commerce) |
| **ObjectAnimator** | — | 3D flip animation on Flashcards |
| **Vector Drawables** | — | All icons as SVG vectors — no PNG files needed |

### Utilities
| Tech | Purpose |
|---|---|
| **Android TTS** | Built-in Text-To-Speech for English pronunciation — no extra library |
| **SharedPreferences** | Word of the Day persistent local storage |
| **Gson** | 2.10.1 — JSON utilities |
| **Noto Sans Kannada** | Unicode font for correct Kannada script rendering |

### Build Configuration
| Config | Value |
|---|---|
| **Android Gradle Plugin** | 8.2.2 |
| **KSP Plugin** | 1.9.10-1.0.13 |
| **Kotlin** | 1.9.10 |
| **Compile SDK** | 34 (Android 14) |
| **Min SDK** | 24 (Android 7.0 Nougat) |
| **Target SDK** | 34 (Android 14) |
| **Java Compatibility** | Java 17 |

---

## 📁 Project Structure

```
NallaNudi_clean/
├── build.gradle                          # Root build config (AGP 8.2.2)
├── settings.gradle                       # KSP plugin + module include
├── gradle.properties
├── gradle/wrapper/
│   └── gradle-wrapper.properties
│
└── app/
    ├── build.gradle                      # App dependencies (Room, Nav, Material)
    ├── proguard-rules.pro
    └── src/main/
        ├── AndroidManifest.xml           # SplashActivity (launcher) + MainActivity
        │
        ├── java/com/nallanudi/app/
        │   ├── data/
        │   │   ├── model/
        │   │   │   └── GlossaryTerm.kt       # Room @Entity — 8 fields incl. isSaved
        │   │   ├── db/
        │   │   │   ├── AppDatabase.kt        # Room singleton + DB seed callback
        │   │   │   └── GlossaryDao.kt        # search, filter, save, random, count
        │   │   └── repository/
        │   │       └── GlossaryRepository.kt # ViewModel's single data access layer
        │   │
        │   ├── ui/
        │   │   ├── GlossaryViewModel.kt      # Shared ViewModel — switchMap LiveData
        │   │   ├── MainActivity.kt           # NavHostFragment + BottomNavigationView
        │   │   ├── SplashActivity.kt         # 2s splash → MainActivity
        │   │   ├── home/
        │   │   │   └── HomeFragment.kt       # Word of Day, TTS speak, save, refresh
        │   │   ├── search/
        │   │   │   ├── SearchFragment.kt     # Live search + ChipGroup subject filter
        │   │   │   └── TermAdapter.kt        # ListAdapter with DiffUtil
        │   │   ├── mylist/
        │   │   │   └── MyListFragment.kt     # Saved words list + Flashcard launch
        │   │   └── flashcard/
        │   │       └── FlashcardFragment.kt  # 3D flip, prev/next navigation, TTS
        │   │
        │   └── utils/
        │       ├── GlossaryDataProvider.kt   # 50+ pre-loaded seed terms (Science/Math/Commerce)
        │       ├── TTSHelper.kt              # Android TTS wrapper (en-US)
        │       └── PrefsHelper.kt            # SharedPreferences wrapper
        │
        └── res/
            ├── layout/
            │   ├── activity_splash.xml
            │   ├── activity_main.xml         # NavHostFragment + BottomNav
            │   ├── fragment_home.xml
            │   ├── fragment_search.xml
            │   ├── fragment_mylist.xml
            │   ├── fragment_flashcard.xml
            │   └── item_term.xml             # RecyclerView term card row
            ├── navigation/
            │   └── nav_graph.xml             # 4 fragments + navigation actions
            ├── menu/
            │   └── bottom_nav_menu.xml       # Home / Search / My List tabs
            ├── animator/
            │   ├── flip_in.xml               # -90° → 0° with 200ms offset
            │   └── flip_out.xml              # 0° → 90°
            ├── drawable/                     # Vector icons + shape backgrounds
            ├── color/                        # Chip selector, bottom nav selector
            ├── font/
            │   └── noto_sans_kannada.xml     # Font family reference
            └── values/
                ├── colors.xml                # Brand colors + subject badge colors
                ├── strings.xml               # Bilingual Kannada/English strings
                └── themes.xml                # Material3 theme + Splash theme
```

---

## 🗄️ Database — Pre-loaded Glossary

The Room DB is auto-seeded on first install via `AppDatabase.Callback → GlossaryDataProvider`.

**50+ terms** across 3 subjects, each containing:

| Field | Example Value |
|---|---|
| `englishTerm` | Photosynthesis |
| `kannadaTerm` | ದ್ಯುತಿಸಂಶ್ಲೇಷಣೆ |
| `kannadaExplanation` | ಸಸ್ಯಗಳು ಸೂರ್ಯನ ಬೆಳಕನ್ನು ಬಳಸಿ ಆಹಾರವನ್ನು ತಯಾರಿಸುವ ಪ್ರಕ್ರಿಯೆ |
| `pronunciation` | Fo-to-sin-the-sis |
| `subject` | Science / Math / Commerce |
| `example` | ಮರಗಳು ಸೂರ್ಯನ ಬೆಳಕಿನಿಂದ ಆಹಾರ ತಯಾರಿಸುತ್ತವೆ |
| `isSaved` | false (toggled by user bookmark) |

### Sample Terms by Subject

| 🔬 Science | 📐 Math | 💹 Commerce |
|---|---|---|
| Photosynthesis | Trigonometry | Depreciation |
| Gravity | Algebra | Inflation |
| Osmosis | Logarithm | Liability |
| Mitosis | Calculus | Balance Sheet |
| Ecosystem | Polynomial | Dividend |
| Refraction | Matrix | Monopoly |
| Chromosome | Gradient | Subsidy |
| Electrolysis | Rational Number | Debit / Credit |

---

## 🚀 Getting Started

### Prerequisites
- **Android Studio** Hedgehog 2023.1.1 or newer
- **JDK 17**
- Android device or emulator running **API 24+**

### Step 1 — Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/NallaNudi.git
cd NallaNudi
```

### Step 2 — Add the Kannada Font *(required)*
1. Download **Noto Sans Kannada** from Google Fonts:
   👉 https://fonts.google.com/noto/specimen/Noto+Sans+Kannada
2. Rename the file to `noto_sans_kannada_regular.ttf`
3. Place it here:
```
app/src/main/res/font/noto_sans_kannada_regular.ttf
```

### Step 3 — Open in Android Studio
```
File → Open → select the NallaNudi folder
Wait for Gradle sync to complete
```

### Step 4 — Build & Run
```bash
# Run directly on connected device
./gradlew installDebug

# Or build the APK only
./gradlew assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```

> **Windows users:** use `gradlew.bat` instead of `./gradlew`

---

## ✅ Success Criteria — All Met

| Requirement | Status | How |
|---|---|---|
| Search under 200ms | ✅ | Room DB indexed SQL query |
| 100% offline | ✅ | No network calls — all data pre-loaded |
| My List with Flashcard revision | ✅ | Saved terms → FlashcardFragment |
| Voice pronunciation | ✅ | Android TTS (en-US locale) |
| Subject-wise filtering | ✅ | ChipGroup → `getBySubject()` DAO query |
| Word of the Day | ✅ | `ORDER BY RANDOM() LIMIT 1` query |

---

## 🎯 Impact Goals

- **Equitable Education** — Remove the language barrier for rural STEM students
- **Skill Readiness** — Prepare students for technical interviews and exams
- **Linguistic Pride** — Use mother tongue as a ladder to learn global languages
- **Confidence Building** — Students know the concept; now they know the word too

---

## 🤝 Contributing

Want to help grow the glossary or add features?

```bash
# Fork the repo, then:
git checkout -b feature/add-geography-terms
# Add your terms in:
# app/src/main/java/com/nallanudi/app/utils/GlossaryDataProvider.kt
git commit -m "feat: Add Geography terms to glossary"
git push origin feature/add-geography-terms
# Open a Pull Request on GitHub
```

**Ideas for contributions:**
- Add more terms — Geography, Computer Science, Biology, Physics
- Support other languages — Telugu, Tamil, Hindi
- Dark mode
- Quiz / test mode for students

---

## 📄 License

```
MIT License — free to use, modify, and distribute with attribution
```

---

## 👨‍💻 Project Info

> **Project #40** — Android App Development using GenAI
>
> Built to bridge the language gap for Kannada-medium students
> entering English higher education in Science, Math, and Commerce.

---

<p align="center">
  <b>ಕನ್ನಡದಲ್ಲಿ ಕಲಿಯಿರಿ, ಇಂಗ್ಲಿಷ್‌ನಲ್ಲಿ ಮುನ್ನಡೆಯಿರಿ</b><br/>
  <i>Learn in Kannada, Excel in English</i>
</p>