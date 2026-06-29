# User Management Dashboard

A responsive React dashboard for viewing, searching, filtering, sorting, paginating, creating, editing, and deleting users backed by the JSONPlaceholder users API.

## Project Overview

This project was built for the Tacnique frontend assignment. It uses `React`, `Vite`, and `Axios` to provide a clean CRUD-style admin dashboard with client-side state updates on top of JSONPlaceholder's mock REST API.

## Installation

```bash
npm install
```

## Running the Project

```bash
npm run dev
```

To create a production build:

```bash
npm run build
```

To preview the production build locally:

```bash
npm run preview
```

## Folder Structure

```text
user-management-dashboard/
├── src/
│   ├── api/
│   │   └── userService.js
│   ├── components/
│   │   ├── ConfirmDelete.jsx
│   │   ├── FilterPopup.jsx
│   │   ├── Header.jsx
│   │   ├── Pagination.jsx
│   │   ├── SearchBar.jsx
│   │   ├── UserForm.jsx
│   │   ├── UserRow.jsx
│   │   └── UserTable.jsx
│   ├── hooks/
│   │   └── useUsers.js
│   ├── styles/
│   │   └── index.css
│   ├── utils/
│   │   ├── constants.js
│   │   ├── helpers.js
│   │   └── validators.js
│   ├── App.jsx
│   └── main.jsx
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## Libraries Used

- `react` and `react-dom` for the UI
- `vite` for development and builds
- `axios` for HTTP requests

## Engineering Assumptions

- JSONPlaceholder returns a single `name` field, so the app splits the first word into `firstName` and the remaining words into `lastName`.
- The API does not include a `department`, so departments are assigned from a local rotating list during initialization.
- JSONPlaceholder simulates `POST`, `PUT`, and `DELETE` successfully but does not persist changes, so the dashboard updates local state immediately after successful responses.

## Features Implemented

- Responsive dashboard layout for mobile, tablet, and desktop
- Search across first name, last name, and email
- Filter popup for first name, last name, email, and department
- Sortable user table columns with ascending and descending ordering
- Pagination with selectable page sizes
- Add user modal with validation
- Edit user modal with pre-filled values
- Delete confirmation modal
- Friendly loading and error states

## Challenges Faced

- JSONPlaceholder is a mock API, so write actions need optimistic local UI updates to feel persistent in the dashboard.
- The source user schema does not match the assignment fields exactly, so name splitting and department assignment had to be documented and standardized.

## Future Improvements

- Add unit tests for filtering, sorting, and pagination helpers
- Support deep-linking and query-string state with React Router
- Persist created custom departments across sessions with a real backend
- Add toast notifications and richer accessibility enhancements
