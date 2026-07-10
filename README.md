# TaskFlow

A professional, modern, responsive task management web application built with
**pure HTML5, CSS3, and  JavaScript (ES6 modules)** — no frameworks, no
build step, no dependencies.

## Project overview

TaskFlow lets you sign up, log in, and manage your personal task list from a
single-page dashboard. All data (accounts, sessions, and tasks) is stored in
the browser's LocalStorage, so it works completely offline with zero backend.

## Features

- **Authentication**
  - Sign up with full name, email, and a strength-validated password
  - Duplicate-email prevention
  - Sign in with credential validation
  - Persistent session with protected dashboard routes
  - Logout that clears the session and blocks back-navigation into the dashboard
- **Dashboard**
  - Glass-effect navbar with live search, welcome message, and logout
  - Collapsible sidebar (Dashboard, All Tasks, Completed, Pending, Settings)
  - Statistic cards: total, completed, pending, completion %, today's tasks,
    overdue tasks, and upcoming tasks
- **Task management**
  - Create, edit, delete, duplicate tasks
  - Mark tasks complete / pending with one click
  - Filter by status or priority, instant search, multiple sort options
  - Live task count and empty-state illustration
- **UX details**
  - Reusable modal (add / edit / delete confirmation) with Escape-to-close
  - Reusable toast notifications (success, error, warning, info)
  - Fully responsive down to mobile, with a collapsible sidebar
  - Inline SVG icons only — no icon fonts or external libraries

## Folder structure

```text
taskflow_main/
│── index.html
│── README.md
│── .gitignore
│
├── css/
│     ├── style.css        # desktop styling, theme tokens, components
│     └── responsive.css   # tablet & mobile breakpoints
│
├── js/
│     ├── app.js           # entry point, routing, event wiring
│     ├── auth.js          # signup / login / logout / validation
│     ├── tasks.js         # task CRUD, filter, search, sort, stats
│     ├── dashboard.js     # stat cards + dashboard refresh
│     ├── modal.js         # reusable modal component
│     ├── toast.js         # reusable toast notifications
│     ├── storage.js       # sole owner of all LocalStorage access
│     ├── utils.js         # validation, formatting, id generation, debounce
│     └── components.js    # HTML-returning UI building blocks + SVG icons
│
└── assets/
      ├── images/
      ├── icons/
      └── screenshots/
```

## Modules explained

| Module | Responsibility |

`storage.js` : The only file that touches `localStorage`. Exposes typed helper functions for users, sessions, and tasks. 
`utils.js` : Stateless helpers: email/password validation, date formatting, id generation, debounce, HTML escaping. 
`auth.js` : Handles signup/login form submission, field-level validation errors, logout, and route-guarding. 
`tasks.js`: Task CRUD operations plus filter/search/sort logic and table rendering. 
`dashboard.js`: Computes and renders the statistic cards, and orchestrates a full dashboard refresh. 
`modal.js` : A generic, reusable modal (open/close/confirm) driven entirely by injected HTML. 
`toast.js` : A generic, reusable toast notification system with four variants. 
`components.js`: Pure functions returning HTML strings for the navbar, sidebar, stat cards, task rows, empty state, and loader — plus every inline SVG icon used in the app. 
`app.js` : Wires everything together: page navigation (login/signup/dashboard), event binding, and the task modal form. 

## How to run

1. Download or clone this folder.
2. Open `index.html` directly in a browser, **or** serve it with VS Code's
   "Live Server" extension for the best experience (auto-reload on save).
3. No `npm install`, no build step, no server required.

## Technologies used

- HTML5 (semantic markup)
- CSS3 (custom properties, Grid, Flexbox, animations, media queries)
- JavaScript (ES6 modules, `import`/`export`)
- Browser LocalStorage API

## Screenshots

![image alt](https://github.com/prasanna140/taskflow_main_project/blob/ed8d5e06a2a06e0d01cb0c400d3157e55b37a5c0/taskflow_showcases.png)

## Future improvements

- Optional cloud sync (e.g. a small REST API) to replace LocalStorage
- Drag-and-drop task reordering and Kanban-style board view
- Recurring tasks and reminder notifications
- Password hashing if a backend is introduced
- Dark mode theme toggle

## License

This project is provided as-is for educational and personal use.
