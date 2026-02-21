<div align="center">
  <img src="demos/my-work-page.png" alt="CPM Dashboard" width="100%">
  
  # 🚀 Collaborative Project Management (CPM)
  
  **A powerful, real-time Collaborative Project Management suite featuring a robust Laravel backend and a companion Flutter mobile application.**
  
  [Overview](#-overview) • [Features](#-key-features) • [Screenshots](#-gallery) • [Tech Stack](#-tech-stack) • [Installation](#-getting-started)
</div>

---

## 📖 Overview

CPM is a fully-featured project management ecosystem designed to streamline team collaboration, task tracking, and project delivery. Built with scalability in mind, it pairs a **modern web dashboard** (Laravel, Bootstrap 5) with a **fast, responsive mobile app** (Flutter), ensuring your team stays synced whether at their desks or on the go.

The platform embraces a **premium, clean UI** with "AJAX-first" philosophical design, meaning transitions are instant, actions are optimistic, and page reloads are practically non-existent.

---

## ✨ Key Features

### 🏢 Web Platform (Laravel)
- **Dynamic Dashboard (`My Work`)**: Instantly view urgent, overdue, today's, and upcoming tasks. Completed tasks are lazily loaded via AJAX to save bandwidth.
- **Advanced Kanban Boards**: Drag-and-drop tasks seamlessly between statuses. Optimistic UI updates ensure zero lag.
- **Calendars & Team Workloads**: View tasks mapped to dates. Drag a task from one day to another directly on the Team Workload grid to reassign and reschedule.
- **Real-Time Slide-overs & Modals**: Create projects, add tasks, and manage members without leaving your current view.
- **Smart Assignment Chips**: Clean, "buttony" UI chips for managing task assignees and project members.

### 📱 Mobile Platform (Flutter)
- **Synchronized Dashboard**: Mirrors the web experience perfectly, including the lazy-loaded completed tasks accordion.
- **Mobile Kanban (Tasks Page)**: Swipe through statuses as tabs, and drag-and-drop task cards directly into specific status headers.
- **Quick Modals**: Fully native bottom sheets for task creation, project editing, and detail viewing.
- **Responsive Architecture**: Built to adapt specifically to mobile workflows, retaining the premium aesthetic of the web counterpart.

---

## 📸 Gallery

### Dashboard & Overviews

| My Work Dashboard | All Projects View |
|:---:|:---:|
| <img src="demos/my-work-page.png" alt="My Work" width="100%"> | <img src="demos/all-project-page.png" alt="Projects" width="100%"> |

### Task Management & Kanban

| Kanban Board | Drag & Drop Action |
|:---:|:---:|
| <img src="demos/kanban-page.png" alt="Kanban" width="100%"> | <img src="demos/kanban-dragging-example.png" alt="Dragging" width="100%"> |

### Scheduling & Workloads

| Monthly Calendar | Weekly Calendar | Team Workload |
|:---:|:---:|:---:|
| <img src="demos/monthly-calender-view.png" alt="Monthly" width="100%"> | <img src="demos/weekly-calender-view.png" alt="Weekly" width="100%"> | <img src="demos/team-workload.png" alt="Workload" width="100%"> |

### Modals & Interfaces

| Project Details | Quick Add Task | Task Offcanvas Details |
|:---:|:---:|:---:|
| <img src="demos/project-view-page.png" alt="Project Details" width="100%"> | <img src="demos/quick-add-task-pop-up.png" alt="Quick Add" width="100%"> | <img src="demos/task-view-offcanvas.png" alt="Offcanvas" width="100%"> |

<div align="center">
  <img src="demos/new-project-pop-up.png" alt="New Task Full" width="60%">
  <br>
  <i>Detailed Project Creation Modal</i>
</div>

---

## 🛠 Tech Stack

### Backend & Web Frontend
- **Framework**: Laravel 11 (PHP 8.2+)
- **Database**: MySQL / MariaDB
- **Frontend**: Bootstrap 5, Vanilla JS (AJAX-heavy, Fetch API)
- **Authentication**: Laravel Breeze (Session for Web, Tokens for API)

### Mobile Application
- **Framework**: Flutter (Dart)
- **Architecture**: Stateful & Stateless Widgets, REST API Integration
- **State Management**: StreamControllers for event polling & Optimistic UI pattern

---

## 🚀 Getting Started

### 1. Web Application (Laravel) Setup

Navigate to the `laravel` directory and run standard Laravel setup:

```bash
cd laravel
composer install
cp .env.example .env
php artisan key:generate
```

Configure your `.env` with your database credentials. Then run migrations and seeders (which includes the base statuses, roles, and demo users):

```bash
php artisan migrate:fresh --seed
```

Start the development server:
```bash
php artisan serve
```

### 2. Mobile Application (Flutter) Setup

Navigate to the `flutter` directory:

```bash
cd flutter
flutter pub get
```

Set your base API URL in the app (points to your Laravel installation) and run:

```bash
flutter run
```

---

<div align="center">
  <b>Built with ❤️ for Seamless Collaboration</b>
</div>
