# Flow Space

### Your Personal Productivity Workspace

Flow Space is a browser-based personal productivity workspace designed primarily for college students and self-learners. It brings essential productivity tools together in one place, helping users organize their tasks, manage schedules, maintain habits, take notes, and track their daily progress.

Our goal is to create a simple, organized, and user-friendly platform that helps people manage their everyday activities more efficiently.

---

## Problem Statement

Students and individuals often use multiple applications to manage their daily activities, including task management, note-taking, scheduling, habit tracking, and focus management.

Switching between different applications can make productivity management fragmented and difficult to maintain.

Flow Space aims to solve this problem by bringing these essential tools together into a single, unified workspace.

## Key Features

- **Dashboard:** A centralized overview of tasks, habits, schedules, and productivity.
- **Task Manager:** Create, update, delete, categorize, and track tasks.
- **Calendar & Planner:** Organize important events, deadlines, and schedules.
- **Notes & Knowledge Space:** Create, edit, organize, search, and manage personal notes.
- **Habit Tracker:** Track daily habits, monitor consistency, and maintain streaks.
- **Focus Timer:** Improve concentration through focused work sessions and breaks.
- **Analytics & Reports:** View productivity statistics and progress.
- **Settings & Personalization:** Customize preferences and manage application data.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and responsive layouts |
| JavaScript (ES6+) | Functionality and application logic |
| LocalStorage | Browser-based data persistence |
| Git | Version control |
| GitHub | Team collaboration and project management |
| Figma | UI/UX design and prototyping |

### Additional Libraries
- Chart.js – Productivity charts and visualizations.
- Lucide Icons – Interface icons.

## Application Architecture

Flow Space follows a centralized LocalStorage architecture.

Instead of implementing LocalStorage independently in every module, the project uses a shared storage engine with separate module-specific storage services.

**Architecture overview:**

```text
             Flow Space
                 |
          Application Modules
                 |
       Module-Specific Services
                 |
          Shared Storage Engine
                 |
             LocalStorage
```

### Storage Architecture

- `storage.js` – Shared storage operations.
- `tasksStorage.js` – Task data management.
- `notesStorage.js` – Notes data management.
- `dashboardStorage.js` – Dashboard data access.
- Additional storage services for other modules.

This architecture promotes code reusability, consistency, and easier maintenance.

## Project Structure

```text
FLOW-SPACE/
│
├── assets/
│   ├── images/
│   └── icons/
│
├── css/
│   ├── style.css
│   └── modules/
│
├── js/
│   ├── storage/
│   │   ├── storage.js
│   │   ├── tasksStorage.js
│   │   ├── notesStorage.js
│   │   └── dashboardStorage.js
│   │
│   ├── modules/
│   │
│   └── main.js
│
├── pages/
│
├── index.html
└── README.md
```

*The directory structure may evolve as development progresses.*

## Getting Started

### Prerequisites

- A modern web browser.
- Git installed on your computer.
- Visual Studio Code (recommended).

### Installation

1. Clone the repository:

```bash
git clone https://github.com/sanjayotc1316-cloud/FLOW-SPACE.git
```

2. Navigate to the project directory:

```bash
cd FLOW-SPACE
```

3. Open the project in Visual Studio Code:

```bash
code .
```

4. Run the project using the Live Server extension or another local development server.

## Team Development Workflow

Flow Space is developed collaboratively using Git and GitHub.

Each team member works on an individual feature branch.

### Branch Structure

```text
main
│
├── Akhil-feature
├── Akash-feature
├── Devakar-feature
├── Gopika-feature
├── Ram-feature
├── Sanjay-feature
├── Sapares-feature
└── Surya-feature
```

### Contribution Workflow

1. Clone the repository.
2. Switch to your assigned feature branch.
3. Develop your assigned module.
4. Commit and push your changes.
5. Create a Pull Request targeting `main`.
6. The project owner reviews the changes.
7. Approved changes are merged into `main`.

### Git Commands

```bash
# Clone the repository
git clone https://github.com/sanjayotc1316-cloud/FLOW-SPACE.git

# Switch to your assigned branch
git switch Your-Feature-Branch

# Stage changes
git add .

# Commit changes
git commit -m "Describe your changes"

# Push changes
git push
```

## Data Storage

Flow Space currently uses browser LocalStorage for persistent data storage.

- Data is stored locally in the user's browser.
- Data remains available after refreshing the page.
- Different modules use separate storage keys.
- Module data is managed through shared storage utilities.

**Note:** LocalStorage data is specific to the browser and website origin. Data does not automatically synchronize between different devices or users.

## Project Goals

- Build a unified productivity workspace.
- Develop reusable and maintainable JavaScript modules.
- Implement consistent data management across application modules.
- Create a responsive and intuitive user interface.
- Gain practical experience in frontend development and collaborative software engineering.

## Current Development Status

**Status:** Under Development

Flow Space is being developed incrementally, with individual modules implemented and integrated into the main application.

---

**Built with teamwork, creativity, and a passion for productivity.**

### FLOW SPACE | Organize. Focus. Achieve.