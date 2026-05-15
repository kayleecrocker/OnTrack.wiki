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

### User Needs

The target users include:
- Students
- Individuals managing busy schedules
- Users seeking better productivity habits
- Users attempting to maintain healthier routines

Users may experience:
- Difficulty organizing tasks
- Poor prioritization of responsibilities
- Inconsistent sleep schedules
- Lack of balance between productivity and recreation
- Difficulty tracking hobbies or leisure activities

OnTrack aims to provide a lightweight and organized solution to these problems.

### Functional Requirements

#### Task Manager Requirments

**TM-001**: The system shall allow users to create tasks.

**TM-002**: The system shall allow users to edit tasks.

**TM-003**: The system shall allow users to delete tasks.

**TM-004**: The system shall allow users to mark tasks as completed.

**TM-005**: The system shall assign priorities to tasks.

**TM-006**: The system shall display tasks in a scrollable list.

#### Sleep Manager Requirements

**SM-001**: The system shall calculate sleep duration.

**SM-002**: The system shall automatically record approximate time user goes to bed.

**SM-003**: The system shall automatically record approximate time user wakes up.

**SM-004**: The system shall allow the user to set a sleep schedule.

#### Hobby Manager Requirements

**HM-001**: The system shall allow users to log hobbies or recreational activities.

**HM-002**: The system shall allow users to record activity durations.

**HM-003**: The system shall display previous hobby entries.

#### Non-Functional Requirements

**NF-001**: The application shall be developed using Java.

**NF-001**: The application shall use XML-based layouts.

**NF-001**: The application shall use Room for local data persistence.

**NF-001**: The application shall follow MVVM architecture.

**NF-001**: The application shall persist user data between sessions.

**NF-001**: The application shall operate offline without requiring internet access.

**NF-001**: The application shall run on Android devices supported by Android Studio project configuration.