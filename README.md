# Notify - Modern Android Notes App

**Notify** is a clean, minimal, offline-first note-taking Android application built with modern Jetpack Compose and Material 3. Designed around a calm, developer-friendly aesthetic, it pairs fast local Room storage with Markdown formatting shortcuts, pastel card color-coding, and JSON backup & restore.

---

## Screenshots

| Grid View | List View | Empty State | Edit Note |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/notes-grid-view.png" width="200" alt="Notify Grid View" /> | <img src="docs/screenshots/notes-list-view.png" width="200" alt="Notify List View" /> | <img src="docs/screenshots/empty-state.png" width="200" alt="Notify Empty State" /> | <img src="docs/screenshots/edit-note.png" width="200" alt="Notify Edit Note Screen" /> |
| 2-column staggered grid with pastel cards & category badges | Full-width stacked cards with instant layout toggle | Clean onboarding state prompting your first note | Rich editor with category chips, Markdown toolbar & color picker |

---

## Key Features

- **Offline-First Storage**: Backed by a local SQLite **Room** database so notes are always available without an internet connection.
- **Dynamic Search Dock**: Floating top search bar with navigation drawer access, real-time filtering, and one-tap view switching.
- **Grid & List Layout Reflow**: Smoothly toggle between a 2-column staggered grid and a full-width list view (persisted across launches via `SharedPreferences`).
- **Pastel Note Color-Coding**: Choose from 7 soft pastel background colors (White, Red, Green, Blue, Yellow, Orange, Purple) to visually organize notes.
- **Category Tags**: Tag notes with developer-centric categories (`Dev`, `Work`, `Personal`, `Side-Gig`, or `General` by default) via interactive `FilterChip` selectors.
- **Rich Markdown Editor**:
  - Contextual formatting toolbar for **Bold**, *Italic*, bulleted lists, image links, and inline/fenced code blocks.
  - Live Markdown visual highlighting via `MarkdownVisualTransformation`.
  - Automatic save on back navigation or check tap (empty notes are discarded automatically).
- **Pin, Word Count, Share & Delete**: Pin/star important notes, track live word count and last-edited timestamp, share notes via Android's share sheet (`ACTION_SEND`), and delete existing notes directly from the editor.
- **Backup & Restore**: Export and import notes as local JSON files using **Gson** and Android's Storage Access Framework (SAF).

---

## Visual Identity & Design System

Notify uses a single cohesive Light Theme inspired by the **Organic Professional** design system:

| Token | Hex | Usage |
| :--- | :--- | :--- |
| **Primary** | `#345037` | Forest Green — hero banner, FAB, active accents |
| **Primary Container** | `#4B684D` | Gradient & elevated brand surfaces |
| **Secondary** | `#4B654E` | Sage Green — supporting actions & accents |
| **Secondary Container** | `#CAE7CB` | Highlighted tags & tonal surfaces |
| **Tertiary** | `#6C3F00` | Warm Brown — subtle warm accents |
| **Background / Surface** | `#FBF9F8` | Soft Off-White canvas |
| **Outline Variant** | `#C2C8BF` | Tactile card borders |

- **Note Card Palette**: `#FFFFFF` (Default), `#FDE8E8` (Red), `#EAF5EA` (Green), `#E8F2FD` (Blue), `#FEF9E6` (Yellow), `#FDF0E8` (Orange), `#F3E8FF` (Purple).
- **Typography**: Clean default sans-serif hierarchy paired with monospaced category tags, timestamps, and word count metadata.
- **Card Styling**: Rounded `16.dp` cards with subtle outline borders for a crisp, tactile feel.

---

## Tech Stack

- **Language**: Kotlin `2.2.10`
- **UI**: Jetpack Compose (BOM `2026.02.01`) + Material 3 + Extended Material Icons
- **Navigation**: Navigation Compose `2.8.5`
- **Persistence**: Room `2.7.0` (with KSP) & `SharedPreferences`
- **Serialization**: Gson `2.11.0`
- **Build**: AGP `9.2.1`, Java 11 bytecode target
- **Android SDK**: `minSdk 29` (Android 10) · `targetSdk 36` · `compileSdk 36.1`

---

## Architecture & Project Structure

The app follows **MVVM** with a Repository pattern and lightweight manual dependency injection (`AppContainer`) to keep builds fast and dependencies minimal.

```text
app/src/main/java/com/deep/notify/
├── data/
│   ├── Note.kt                  # Room entity (id, title, content, timestamp, color, isPinned, category)
│   ├── NoteDao.kt               # Database queries
│   ├── NoteDatabase.kt          # Room database instance
│   ├── NoteRepository.kt        # Repository contract
│   ├── NoteRepositoryImpl.kt    # Repository implementation
│   └── ThemePreferences.kt      # Layout preferences via SharedPreferences
├── di/
│   └── AppContainer.kt          # Manual dependency injection container
├── ui/
│   ├── components/
│   │   ├── ColorPicker.kt       # Pastel background swatch selector
│   │   ├── NoteCard.kt          # Reusable note card component
│   │   └── SearchBar.kt         # Top search dock with menu & layout toggle
│   ├── screens/
│   │   ├── NotesListScreen.kt   # Feed with drawer, hero banner, grid/list & empty state
│   │   ├── AddEditNoteScreen.kt # Editor with chips, Markdown toolbar & metadata
│   │   └── BackupRestoreScreen.kt # JSON export/import via SAF
│   ├── theme/
│   │   ├── Color.kt             # Brand & pastel note color tokens
│   │   ├── MarkdownParser.kt    # Markdown visual transformation
│   │   ├── Theme.kt             # NotifyTheme configuration
│   │   └── Type.kt              # Typography scale
│   └── viewmodel/
│       ├── NoteViewModel.kt     # UI state & data operations
│       └── ViewModelProvider.kt # ViewModel factory
├── MainActivity.kt              # Edge-to-edge host & Compose NavHost
└── NotifyApplication.kt         # Application class initializing AppContainer
```

---

## Build & Installation

### Requirements
- Android Studio (with support for AGP 9.2 / SDK 36.1)
- JDK 17+

### Commands

```bash
# Build Debug APK
./gradlew assembleDebug

# Run Unit Tests
./gradlew test
```

*(Optional)* Release builds accept signing configuration via environment variables or Gradle properties: `KEYSTORE_PATH`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, and `KEY_PASSWORD`.
