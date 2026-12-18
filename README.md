# Task Manager Client

A React frontend for a simple task manager ("Gestionnaire de Tâches"). It lists tasks from an Express REST API and lets you add, complete and delete them.

## Features

- Loads and displays all tasks from the API
- Adds a new task from a text input
- Toggles a task between done and not done by clicking its title (completed tasks are shown struck through)
- Deletes a task
- Centralized API service built on an Axios instance
- Component-scoped styling with CSS Modules and a university logo header

## Tech Stack

- React 19 (Create React App, `react-scripts` 5.0.1)
- Axios
- CSS Modules
- Jest and React Testing Library

## Project Structure

```
client/
├── src/
│   ├── App.js                    # Layout: logo, title, form and task list
│   ├── components/
│   │   ├── TaskForm.js           # Form to create a task
│   │   ├── TaskList.js           # Task list with toggle and delete actions
│   │   └── *.module.css          # Component styles
│   ├── services/
│   │   └── api.js                # Axios client and task service
│   └── assets/logo.jpg
└── docs/
    └── task-app-explanation.md   # Notes on the components, data flow and CSS architecture
```

## Getting Started

### Prerequisites

- Node.js and npm
- A backend exposing the task API described below

### Configuration

The API base URL is defined in `src/services/api.js` (`API_URL`). Point it to your backend, for example `http://localhost:5000/api` during local development. For deployments you can read it from an environment variable instead:

```js
const API_URL = process.env.REACT_APP_API_URL;
```

### Install and run

```bash
npm install
npm start
```

The app runs on http://localhost:3000.

## Expected API

The client calls the following endpoints relative to `API_URL`:

| Method | Endpoint      | Purpose                      |
| ------ | ------------- | ---------------------------- |
| GET    | `/tasks`      | Get all tasks                |
| POST   | `/tasks`      | Create a task (`{ title }`)  |
| PUT    | `/tasks/:id`  | Update a task (`title`, `completed`) |
| DELETE | `/tasks/:id`  | Delete a task                |

Each task has the shape `{ id, title, completed }`. The backend must allow the frontend's origin through CORS.

## Deployment (Netlify)

1. Optionally add `"homepage": "."` to `package.json`, then check that the build works:

   ```bash
   npm install
   npm run build
   ```

2. Push the repository to GitHub.
3. In Netlify, choose **Add new site > Import an existing project** and select the repository. If the frontend lives in a `client/` subfolder of a larger repository, use:
   - Base directory: `client`
   - Build command: `npm run build`
   - Publish directory: `client/build`
4. If `api.js` reads `REACT_APP_API_URL`, set it in the Netlify site's environment variables to your deployed API URL (ending in `/api`).
5. Open the deployed site and add or delete a task to confirm there are no CORS or network errors.

## Available Scripts

- `npm start`: runs the app in development mode
- `npm test`: runs the tests in watch mode
- `npm run build`: builds the app for production into the `build` folder
