# TaskApp 

A modern, clean, and efficient Android task management application built with Jetpack Compose.

##  Features

- **Task Management**: Create, view, edit, and delete tasks easily.
- **Persistent Storage**: Uses Room database to keep your tasks safe locally on your device.
- **Modern UI**: Built with Jetpack Compose following Material 3 Design principles.
- **Responsive Navigation**: Smooth transitions between the task list and task details.
- **Dark Mode Support**: Beautifully adapted for both light and dark themes.

##  Tech Stack

- **Language**: [Kotlin](https://kotlinlang.org/)
- **UI Framework**: [Jetpack Compose](https://developer.android.com/jetpack/compose)
- **Architecture**: MVVM (Model-View-ViewModel)
- **Database**: [Room](https://developer.android.com/training/data-storage/room)
- **Dependency Management**: [Gradle Version Catalog](https://developer.android.com/build/migrate-to-catalogs)
- **Testing**: JUnit 4, AndroidX Test (Espresso)



##  Project Structure

```text
app/src/main/java/com/example/taskapp/
├── data/               # Data Layer (Room Entity, DAO, Database, Repository)
├── ui/                 # UI Layer
│   ├── screens/        # Compose Screens (TaskList, AddEditTask)
│   ├── theme/          # Material 3 Theme Configuration
│   ├── TaskViewModel   # ViewModel for UI State Management
│   └── TaskApp         # Navigation and main app entry point
└── MainActivity        # Application Entry Point





