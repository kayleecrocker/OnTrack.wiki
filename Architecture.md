# Architecture

## Overview

OnTrack follows the MVVM (Model-View-ViewModel) architecture pattern alongside a layered data architecture using Room and SQLite.

This structure separates:
- UI logic
- business logic
- data management

The goal of this architecture is to:
- improve maintainability
- reduce code duplication
- simplify feature expansion
- isolate responsibilities between classes


# High-Level Architecture

```text
Fragment / Activity
        ↓
    ViewModel
        ↓
    Repository
        ↓
        DAO
        ↓
 Room Database
        ↓
     SQLite
```

# Architectural Layers

## View Layer

The View layer contains:
- Activities
- Fragments
- XML layouts
- RecyclerView adapters

Responsibilities:
- Display UI
- Handle user interaction
- Observe ViewModel data
- Forward user actions to ViewModel

The View layer should NOT:
- directly access the database
- contain business logic
- execute SQL queries

### Example Classes

```text
MainActivity
TasksFragment
SleepFragment
HobbiesFragment
TaskAdapter
```

# ViewModel Layer

The ViewModel layer stores and manages UI-related data.

Responsibilities:
- Prepare data for the UI
- Survive configuration changes
- Communicate with repositories
- Expose observable UI state

The ViewModel acts as a bridge between:
- UI components
- application data

### Example Classes

```text
TaskViewModel
SleepViewModel
HobbyViewModel
```

# Repository Layer

Repositories abstract data access from the ViewModel.

Responsibilities:
- Provide a clean API for data operations
- Coordinate data sources
- Separate business logic from UI logic
- Hide implementation details of the database

Currently, repositories communicate with:
- Room DAOs

Future extensions may include:
- cloud synchronization
- REST APIs
- caching systems

### Example Classes

```text
TaskRepository
SleepRepository
HobbyRepository
```

# DAO Layer

DAO (Data Access Object) classes define database operations.

Responsibilities:
- Insert data
- Update data
- Delete data
- Execute queries

DAO classes contain SQL query definitions using Room annotations.

### Example Classes

```text
TaskDao
SleepDao
HobbyDao
```

### Example Operations

```text
insertTask()
deleteTask()
updateTask()
getAllTasks()
```

# Database Layer

OnTrack uses Room as an abstraction layer over SQLite.

Responsibilities:
- Persist local data
- Manage tables and entities
- Validate SQL queries at compile time

The Room database acts as the central access point for all application data.

### Database Class

```text
AppDatabase
```

### Entities

```text
Task
SleepEntry
HobbyEntry
```

# Feature Architecture

Each major feature follows the same internal structure.

## Example: Task Feature

```text
TasksFragment
    ↓
TaskViewModel
    ↓
TaskRepository
    ↓
TaskDao
    ↓
Room Database
```

This consistency improves:
- scalability
- debugging
- readability
- onboarding

# Navigation Architecture

The application uses a single-activity architecture with fragment-based navigation.

## Main Components

```text
MainActivity
 ├── TasksFragment
 ├── SleepFragment
 └── HobbiesFragment
```

Navigation is managed through:
- BottomNavigationView
- Fragment transactions


# Data Persistence

All application data is stored locally using SQLite through Room.

Benefits:
- offline functionality
- fast local access
- structured relational storage
- lifecycle-safe database access

# Future Architectural Extensions

Potential future improvements include:

## Notifications
Using:
```text
WorkManager
AlarmManager
NotificationManager
```

## Cloud Sync
Possible integration with:
- Firebase
- REST APIs

## Analytics
Potential additions:
- productivity trends
- sleep statistics
- hobby tracking insights

# Design Principles

The architecture follows several core principles:

## Separation of Concerns
Each layer has a clearly defined responsibility.

## Single Responsibility Principle
Classes should have one primary purpose.

## Scalability
New features should integrate cleanly without major restructuring.

## Maintainability
Code should remain readable and modular as the project grows.

# Technology Stack

## Core Technologies

```text
Java
XML
Android Studio
```

## Android Libraries

```text
Room
RecyclerView
ViewModel
LiveData
```

## Architecture Pattern

```text
MVVM
Repository Pattern
```