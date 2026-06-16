<p align="center">
  <img src="assets/vf%20logo.png" width="120" alt="Vodafone Logo"/>
</p>

<h1 align="center">Groups Management — Task Administration System</h1>

<p align="center"><strong>Field Security Reporting Platform for Vodafone Egypt</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android%20%7C%20iOS-red?style=flat-square"/>
  <img src="https://img.shields.io/badge/Built%20with-Flutter-02569B?style=flat-square&logo=flutter&logoColor=white"/>
  <img src="https://img.shields.io/badge/Architecture-Clean%20%2B%20BLoC-orange?style=flat-square"/>
  <img src="https://img.shields.io/badge/Status-Production-brightgreen?style=flat-square"/>
  <img src="https://img.shields.io/badge/Client-Vodafone%20Egypt-E60000?style=flat-square"/>
</p>

---
## Overview

**Groups Management** is a cross-platform mobile application (Android & iOS) built with Flutter and powered by Firebase. It is designed to streamline task coordination across multiple operational teams within a single organization.

The app replaces manual reporting workflows — such as email chains, spreadsheet updates, and status meetings — with a centralized, real-time task board that keeps every group member and manager aligned instantly.

> **This is a private, proprietary application built exclusively for Vodafone internal operations. Source code is not publicly available.**

---

## The Problem It Solves

Before this system, teams relied on manual reporting methods:

| Before | After |
|--------|-------|
| Email chains for task updates | Real-time push notifications |
| Spreadsheets updated manually | Live Firestore task board |
| Weekly status meetings | Per-group completion charts |
| No visibility on critical items | Critical task flagging & filtering |
| Manager had no cross-group view | Unified manager dashboard |

**Result:** Task reporting time is reduced by eliminating the back-and-forth between group members and management. A manager can assess the completion status of all groups at a glance from the charts screen — no meeting required.

---

## Key Features

### For Group Members
- **Task Board** — View all tasks assigned to your group, filtered by status: All / Uncompleted / Critical / Completed
- **Add & Edit Tasks** — Create tasks with title, description, action taken, due date & time, and priority level
- **Priority Colors** — Blue (low) · Orange (medium) · Red (high)
- **Critical Flag** — Mark a task as critical to escalate its visibility
- **Schedule View** — Calendar-based timeline of all upcoming tasks
- **Push Notifications** — Receive alerts when a task approaches its deadline
- **Completion Tracking** — Toggle tasks between completed and uncompleted with one tap

### For Managers
- **All-Groups View** — See tasks across every group in the organization (not limited to one group)
- **Performance Charts** — Bar chart comparing completed vs. incomplete tasks per group, refreshable on demand
- **User Management** — Register new users and assign them to a specific group directly from the app
- **Full CRUD Access** — Create, read, update, and delete any task across all groups

### General
- **Secure Authentication** — Firebase Authentication with session persistence
- **Offline Detection** — App detects no-internet state at launch and shows a dedicated screen
- **Role-Based Access** — Manager account has elevated permissions; group accounts are scoped to their own group only

---

## Architecture

The application follows a layered architecture with BLoC/Cubit for state management and Firebase as the backend.

```
┌─────────────────────────────────────────────────────────┐
│                   Presentation Layer                    │
│                                                         │
│  Screens          Widgets           Cubits              │
│  ─────────────    ─────────────     ─────────────────   │
│  Login            TaskItem          TaskCubit           │
│  Board (Home)     ScheduleItem      LoginCubit           │
│  Add Task                           ChartCubit           │
│  Task Details                                           │
│  Charts                                                 │
│  Schedule                                               │
│  Register User                                          │
└────────────────────────┬────────────────────────────────┘
                         │ emits states / calls methods
┌────────────────────────▼────────────────────────────────┐
│                     Data Layer                          │
│                                                         │
│  Models                   Services                      │
│  ─────────────────────    ──────────────────────────    │
│  TaskModel                Firebase Auth                 │
│  GroupTaskData            Cloud Firestore               │
│                           Firebase Cloud Messaging      │
│                           Cloud Functions (Node.js)     │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│                  Core / Shared                          │
│                                                         │
│  Components               Services                      │
│  ─────────────────────    ──────────────────────────    │
│  Reusable form fields     Internet connectivity check   │
│  Buttons, dividers        FCM notification handler      │
│  Date & time pickers      Push permission manager       │
│  Loading manager                                        │
└─────────────────────────────────────────────────────────┘
```

### State Management — BLoC / Cubit

| Cubit | Responsibility |
|-------|---------------|
| `TaskCubit` | Fetches, creates, updates, deletes, and completes tasks |
| `LoginCubit` | Handles login, logout, registration, and password visibility |
| `ChartCubit` | Fetches per-group task counts and prepares chart data |

### Firebase Backend

| Service | Usage |
|---------|-------|
| **Firebase Authentication** | Secure login, session persistence, logout |
| **Cloud Firestore** | Real-time task storage, group-scoped queries |
| **Firebase Cloud Messaging** | Push notifications for task deadlines |
| **Cloud Functions (Node.js)** | Server-side logic triggered by Firestore events |

---

## Role Model

```
┌──────────────┐         ┌──────────────┐
│   MANAGER    │         │ GROUP MEMBER │
│              │         │              │
│ • See all    │         │ • See own    │
│   groups     │         │   group only │
│ • View charts│         │ • Add tasks  │
│ • Add users  │         │ • Edit tasks │
│ • Full CRUD  │         │ • Mark done  │
│              │         │ • Flag crit. │
└──────────────┘         └──────────────┘
```

A user's role is determined by the `group` field stored in Firestore. A value of `MANAGER` grants elevated access; any other value scopes the user to that specific group.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Flutter (Dart) |
| State Management | flutter_bloc / Cubit |
| Backend | Firebase (Auth, Firestore, Functions, FCM) |
| Charts | Syncfusion Flutter Charts |
| Calendar | table_calendar |
| Notifications | firebase_messaging + overlay_support |
| Connectivity | internet_connection_checker |
| Storage | shared_preferences |
| UI Typography | Google Fonts |

---

## Screenshots

### Authentication
<img src="screenshoots/authenatication.jpg" width="260"/>

Email + password login with session persistence. After a successful login the user is taken directly to their group's task board — no re-login required on next launch.

---

### Task Board — Manager View
<img src="screenshoots/tasks.jpg" width="260"/>

The Manager Account sees tasks from **all groups** in a single board. Tabs across the top filter by status: **All Tasks · unCompleted · Critical · Completed**. Each task card shows its priority color (Blue / Orange / Red) and completion checkbox at a glance. The **Charts** button at the bottom opens the performance dashboard.

---

### Add Task
<img src="screenshoots/add tasks.jpg" width="260"/>

Group members create tasks with: Title, Follow-Up Date, Time Reminder, Issue Details, Action Taken, Priority Level (Blue / Orange / Red), and an optional **Critical** flag. All fields are validated before submission.

---

### Schedule View
<img src="screenshoots/schudle.jpg" width="260"/>

A monthly calendar that shows tasks by their follow-up date. Tapping any day lists the tasks due on that date, giving both members and managers a timeline view of upcoming work.

---

### Manager — Performance Charts *(Manager only)*
<img src="screenshoots/charts.jpg" width="260"/>

A bar chart comparing **Completed** (green) vs **Incomplete** (red) tasks for every group (e.g. PS, BTS, SOC). Managers can assess each group's progress at a glance without any manual report — refreshable on demand.

---

### Add User — User Management *(Manager only)*
<img src="screenshoots/add user.jpg" width="260"/>

Managers can register new team members directly from the app by entering Full Name, Email, Password, and Group assignment. The group field enforces capital-letters-only input to match the system's group naming convention.

---

## How Reporting Time Is Reduced

1. **No more status emails** — Tasks are created once and visible to all group members instantly.
2. **Instant critical escalation** — Flagging a task as critical surfaces it in a dedicated tab, visible to everyone, without any email or call.
3. **Manager overview in seconds** — The charts screen shows completed vs. incomplete counts per group in a single bar chart. What previously required collecting and consolidating spreadsheets from each group is now one tap away.
4. **Push notifications replace follow-ups** — Members receive automatic deadline reminders, eliminating the need for manual follow-up calls.
5. **Completion audit trail** — The completed tab maintains a live record of finished tasks. No manual log is needed for audits or weekly reports.

---

*Built with Flutter · Powered by Firebase · © Vodafone Egypt — Internal Use Only*
