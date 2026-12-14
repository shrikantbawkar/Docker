# Frontend

React single-page application for creating, viewing, and deleting course
goals. It was bootstrapped with Create React App and is configured to run as a
development server in Docker Compose. See the [root README](../README.md) for
the full stack setup.

## Features

- Load the saved goal list from the backend API.
- Submit a goal and display it after the API confirms it was saved.
- Delete a goal from the list and backend.
- Show loading and API error states.

## Requirements and configuration

The recommended setup uses Docker Compose v2 and runs the frontend alongside
the backend and MongoDB:

```sh
# Run from the repository root
docker compose up --build
```

Open [http://localhost:3000](http://localhost:3000). The frontend sends
requests to `http://localhost/goals`, which resolves in the user's browser to
the backend published on host port `80`. If the backend host port changes,
update the API URL in `src/App.js` to match.

The API URL is currently hard-coded; no frontend environment variable is
configured for it.

## Available scripts

Run these commands from the `frontend` directory when dependencies are
installed:

```sh
npm start
npm test
npm run build
```

- `npm start` runs the Create React App development server, normally at
  `http://localhost:3000`.
- `npm test` launches the Create React App test runner.
- `npm run build` creates an optimized production bundle in `build/`.

The Compose development image installs packages from `package.json` and starts
the same development server. It publishes port `3000`, mounts `frontend/src`
into the container, and uses an interactive terminal for the dev server.

## Application structure

```text
src/
├── App.js                       Fetches, creates, and deletes goals
├── index.js                     React entry point
├── index.css                    Global styles
└── components/
    ├── goals/
    │   ├── GoalInput.js         Goal submission form
    │   ├── GoalItem.js          Individual goal and delete control
    │   └── CourseGoals.js       Goal list
    └── UI/
        ├── Card.js              Shared card wrapper
        ├── ErrorAlert.js        API error display
        └── LoadingSpinner.js    Loading indicator
```

Styles for individual components live alongside them.

## API interactions

The app uses the backend endpoints:

| User action | Request |
| --- | --- |
| Load goals | `GET http://localhost/goals` |
| Add a goal | `POST http://localhost/goals` with `{"text":"..."}` |
| Delete a goal | `DELETE http://localhost/goals/:id` |

The API returns goal objects with `id` and `text` properties. The UI handles
failed requests by showing the returned API error when available.

## Development notes

- Goal form input is checked for non-whitespace content before submitting.
- The API performs its own validation and persists the data to MongoDB.
- React state is updated after successful create/delete requests; reloading the
  page fetches the persisted list again.
- The default development server is not intended as a production web server.
  `npm run build` generates static production assets, but serving/deployment
  configuration is not included in this project.
