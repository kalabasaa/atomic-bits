# Atomic Bits

*A personal productivity and academic collaboration platform built with PHP.*

Atomic Bits is a productivity platform designed to help me organize academic work while providing classmates and project group members with a space to collaborate on shared tasks, deadlines, and projects.

What started as a personal academic organizer evolved into a larger project focused on task management, subject organization, class management, and collaborative workflows.

---

<div align="center">

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

---

## About

Atomic Bits is a personal productivity platform built around my academic workflow.

I wanted one application where I could manage assignments, subjects, deadlines, and school projects without having to switch between different tools. As development progressed, I expanded the project to include class management and collaboration features.

The project is also an opportunity to explore backend development, database management, application architecture, and the practical challenges of building a complete web application.

---

## Tech Stack

| Technology | Usage |
|---|---|
| PHP | Backend logic and server-side processing |
| PostgreSQL | Relational database |
| HTML5 | Page structure |
| CSS3 | Styling and layouts |
| JavaScript | Client-side interactions |
| Git | Version control |

---

## Features

- **User Authentication** - Registration, login, logout, and password reset interfaces.
- **Dashboard** - Centralized overview of academic activities.
- **Subject Management** - Organize academic subjects.
- **Task Management** - Create and manage academic tasks.
- **Calendar** - View and organize important dates and deadlines.
- **Class Management** - Create and join classes.
- **Class Collaboration** - Organize class members and shared projects.
- **User Profile** - Manage personal account information.
- **Responsive Interface** - Accessible layouts across different screen sizes.

---

## Security

Security considerations implemented in the application include:

- CSRF Protection
- Idempotency Keys
- Rate Limiting
- Password Hashing
- Server-side Request Validation
- Session-based Authentication
- Protected Routes
- Input Validation and Sanitization

---

## What I Learned

Building Atomic Bits gave me practical experience with:

- PHP Backend Development
- MVC-style Application Organization
- PostgreSQL Database Design
- Authentication and Session Management
- Request Handling and Routing
- Separation of Application Logic
- Relational Database Relationships
- HTML, CSS, and JavaScript Integration
- Git Version Control
- Web Application Security
- Responsive Interface Development
- Debugging and Code Refactoring
- Organizing a Multi-module Application

---

## Screenshots

<div align="center">

### Registration

![Registration](screenshots/register.webp)

### Dashboard

![Dashboard](screenshots/dashboard.webp)

### Subjects

![Subjects](screenshots/subjects.webp)

### Classes

![Classes](screenshots/classes.webp)

### Calendar

![Calendar](screenshots/calendar.webp)

### Tasks

![Tasks](screenshots/tasks.webp)

### Profile

![Profile](screenshots/profile.webp)

</div>

---

## Database Structure

The current core application modules are organized around the following relationships:

```text
Users
│
├── Subjects
│   └── Tasks
│
├── Classes
│   ├── Members
│   └── Projects
│
└── Notifications
```

The application uses PostgreSQL for relational data storage, with foreign key relationships to maintain data integrity.

For more database details, see [`database/database.md`](database/database.md).

---

## Project Structure

```text
Atomic-Bits/
│
├── app/
│   ├── controller/
│   │   ├── calendarcontroller.php
│   │   ├── ClassCreateController.php
│   │   ├── ClassJoinController.php
│   │   ├── logincontroller.php
│   │   ├── registercontroller.php
│   │   └── subjectcontroller.php
│   │
│   ├── model/
│   │   ├── authmodel.php
│   │   ├── ClassModel.php
│   │   ├── subjectmodel.php
│   │   └── taskmodel.php
│   │
│   ├── private/
│   │   └── assets/
│   │       ├── css/
│   │       ├── icons/
│   │       ├── img/
│   │       └── js/
│   │
│   ├── utils/
│   │   ├── logout.php
│   │   └── session.php
│   │
│   └── view/
│       ├── admin/
│       ├── auth/
│       ├── class/
│       ├── includes/
│       ├── tasks/
│       └── user/
│
├── config/
│   └── connect.php
│
├── database/
│   ├── database.md
│   └── olddatabase.md
│
├── public/
│   ├── assets/
│   │   ├── .gif/
│   │   ├── css/
│   │   ├── icons/
│   │   ├── images/
│   │   └── js/
│   │
│   ├── calendar.php
│   ├── class-create.php
│   ├── class.php
│   ├── dashboard.php
│   ├── edittask.php
│   ├── index.php
│   ├── join-class.php
│   ├── login.php
│   ├── logout.php
│   ├── profile.php
│   ├── register.php
│   ├── resetpassword.php
│   ├── subjects.php
│   ├── task.php
│   └── tasks.php
│
├── screenshots/
│   ├── register.webp
│   ├── dashboard.webp
│   ├── subjects.webp
│   ├── classes.webp
│   ├── calendar.webp
│   ├── tasks.webp
│   └── profile.webp
│
├── index.php
├── LICENSE
├── README.md
└── .gitignore
```

---

## Roadmap

- [x] User Authentication
- [x] Task Management
- [x] PostgreSQL Integration
- [x] Subject Management
- [x] Class Management
- [x] Dashboard
- [x] Calendar
- [x] User Profile
- [ ] Group Collaboration
- [ ] Shared Kanban Boards
- [ ] Notifications
- [ ] Calendar Integration
- [ ] File Uploads
- [ ] Real-time Updates
- [ ] Android Application

---

## License

This project is licensed under the Apache License 2.0.

Copyright © 2026 Jhon Renier Tambogon

You are allowed to use, modify, and distribute this project under the terms of the Apache License 2.0. Any distributed copies or substantial portions of this project must include the original copyright notice and license.

For more information, see the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

---

## Developer

**Jhon Renier Tambogon**

Atomic Bits is my personal project where I experiment with ideas, apply new concepts, and continue improving my skills in backend development and software engineering.