This document outlines the expected requirments for this project.

## Scope

### Included Features

The application will include:
- Task management
- Task prioritization
- Sleep schedule tracking
- Hobby/activity tracking
- Local data persistence
- Bottom navigation between application sections

### Excluded Features

The following features are intentionally excluded from the current project scope:
- Cloud synchronization
- User authentication
- Social features
- Online collaboration
- AI-generated recommendations
- Cross-platform support
- Desktop or web versions

---

### User Needs

#### Target Users

The target users include:
- Students
- Individuals managing busy schedules
- Users seeking better productivity habits
- Users attempting to maintain healthier routines

## Pain Points

Users may experience:
- Difficulty organizing tasks
- Poor prioritization of responsibilities
- Inconsistent sleep schedules
- Lack of balance between productivity and recreation
- Difficulty tracking hobbies or leisure activities

OnTrack aims to provide a lightweight and organized solution to these problems.

# Definitions

| Term | Definition |
|---|---|
| Task | A user-created item representing work or responsibilities |
| Priority | The importance level assigned to a task |
| Sleep Entry | A recorded sleep and wake session |
| Hobby Entry | A logged recreational or leisure activity |
| MVVM | Model-View-ViewModel architectural pattern |
| Repository | Layer responsible for abstracting data access |
| DAO | Data Access Object used for database operations |
| Room | Android persistence library built on SQLite |

## Requirements

### Functional Requirements

## Task Requirements

### FR-1
The system shall allow users to create tasks.

### FR-2
The system shall allow users to edit tasks.

### FR-3
The system shall allow users to delete tasks.

### FR-4
The system shall allow users to mark tasks as completed.

### FR-5
The system shall allow users to assign priorities to tasks.

### FR-6
The system shall display tasks in a scrollable list.

---

## Sleep Requirements

### FR-7
The system shall allow users to log sleep times.

### FR-8
The system shall allow users to log wake times.

### FR-9
The system shall calculate sleep duration.

### FR-10
The system shall display previous sleep entries.

---

## Hobby Requirements

### FR-11
The system shall allow users to log hobbies or recreational activities.

### FR-12
The system shall allow users to record activity durations.

### FR-13
The system shall display previous hobby entries.

---

## Navigation Requirements

### FR-14
The system shall provide bottom navigation between:
- Tasks
- Sleep
- Hobbies

---

# Non-Functional Requirements

### NFR-1
The application shall be developed using Java.

### NFR-2
The application shall use XML-based layouts.

### NFR-3
The application shall use Room for local data persistence.

### NFR-4
The application shall follow MVVM architecture.

### NFR-5
The application shall persist user data between sessions.

### NFR-6
The application shall operate offline without requiring internet access.

### NFR-7
The application shall provide a responsive and user-friendly interface.

### NFR-8
The application shall run on Android devices supported by Android Studio project configuration.