# Docker Compose Goals App

A small full-stack course-goals application demonstrating a React frontend, an
Express/Node.js REST API, MongoDB persistence, and local development with Docker
Compose.

The browser UI lets you create, list, and delete goals. The API stores goal
documents in MongoDB. Compose builds and runs all three services on one private
network and publishes the frontend and API on the host.

## Contents

- [Architecture](#architecture)
- [Requirements](#requirements)
- [Configuration](#configuration)
- [Run with Docker Compose](#run-with-docker-compose)
- [Using the application](#using-the-application)
- [API reference](#api-reference)
- [Services and data](#services-and-data)
- [Development workflow](#development-workflow)
- [Troubleshooting](#troubleshooting)
- [Related documentation](#related-documentation)

## Architecture

```text
Browser
  ├── http://localhost:3000  React development server (frontend)
  └── http://localhost       Express API (backend, host port 80)
                                  │
                                  └── mongodb:27017
                                      MongoDB (Compose network)
```

The frontend calls the API at `http://localhost/goals`. The browser makes that
request from the host, so the API's published host port is required even though
the frontend and backend also run as Compose services. Within the backend
container, MongoDB is addressed by the Compose service name `mongodb`.

| Service | Image/build | Container port | Host port | Purpose |
| --- | --- | ---: | ---: | --- |
| `frontend` | Built from `frontend/Dockerfile` | 3000 | 3000 | React development server |
| `backend` | Built from `backend/Dockerfile` | 80 | 80 | Express API and access log |
| `mongodb` | Official `mongo` image | 27017 | Not published | Goal document database |

Compose creates a private network for service-to-service traffic. The frontend
and backend are development containers: source code is bind-mounted for live
editing rather than being served as a production deployment.

## Requirements

- Docker Desktop (or Docker Engine) with Docker Compose v2.
- Ports `3000` and `80` available on the host.
- The environment files described below.

Check that Docker and Compose are available:

```sh
docker --version
docker compose version
```

## Configuration

Compose reads its MongoDB and backend settings from:

- `env/mongo.env`: `MONGO_INITDB_ROOT_USERNAME` and
  `MONGO_INITDB_ROOT_PASSWORD`, used to initialize MongoDB's root account.
- `env/backend.env`: `MONGODB_USERNAME` and `MONGODB_PASSWORD`, used by the API
  to authenticate to MongoDB.

The MongoDB and backend credentials must match. These environment files are
already part of this checkout; keep real credentials private, do not commit
them, and replace any sample/development credentials before sharing or
deploying the project. The Dockerfiles also contain fallback development
environment values, but Compose's `env_file` configuration supplies the
credentials at runtime.

The API connects to the `course-goals` database using MongoDB's `admin`
authentication database. The frontend currently has its API URL set to
`http://localhost`; if you change the API's host port, update the frontend API
URL as well.

## Run with Docker Compose

Run these commands from the repository root:

```sh
docker compose up --build
```

The first run downloads the MongoDB image, builds the frontend and backend
images, and starts the services. Once the frontend development server is ready,
open [http://localhost:3000](http://localhost:3000). The API is available at
[http://localhost/goals](http://localhost/goals).

Run in the background instead:

```sh
docker compose up --build -d
```

Useful lifecycle and diagnostic commands:

```sh
# List service state and published ports
docker compose ps

# Follow logs from every service
docker compose logs -f

# Follow logs from one service
docker compose logs -f backend

# Rebuild images after changing a Dockerfile or package manifest
docker compose up --build

# Stop and remove containers and the Compose network
docker compose down
```

`docker compose down` preserves named volumes. To also erase the MongoDB
database and persisted backend logs, run:

```sh
docker compose down --volumes
```

This deletes the named `data` and `logs` volumes and is destructive: goals
stored in the database will be lost.

## Using the application

1. Open the frontend at [http://localhost:3000](http://localhost:3000).
2. Enter a goal and select **Add Goal**.
3. The UI loads existing goals from the API and displays the saved list.
4. Use the delete control on a goal to remove it from the database.

MongoDB stores goals in the `course-goals` database. The database survives a
normal Compose shutdown because it is backed by the named `data` volume.

## API reference

The backend exposes a JSON REST API on port `80`. Goal documents have a
MongoDB-generated ID and a `text` string.

### `GET /goals`

Returns all goals.

```json
{
  "goals": [
    { "id": "MongoDB-generated-id", "text": "Learn Docker Compose" }
  ]
}
```

Successful response: `200 OK`.

### `POST /goals`

Creates a goal. Send a JSON object with a non-empty `text` property:

```json
{ "text": "Learn Docker Compose" }
```

Successful response: `201 Created`.

```json
{
  "message": "Goal saved",
  "goal": { "id": "MongoDB-generated-id", "text": "Learn Docker Compose" }
}
```

Missing or whitespace-only text returns `422 Unprocessable Entity`. A
database operation failure returns `500 Internal Server Error`.

### `DELETE /goals/:id`

Deletes the goal with the supplied MongoDB document ID.

Successful response: `200 OK`.

```json
{ "message": "Deleted goal!" }
```

The API currently returns success even if the ID does not match an existing
document. Database errors return `500 Internal Server Error`.

Example requests:

```sh
curl http://localhost/goals

curl -X POST http://localhost/goals \
  -H "Content-Type: application/json" \
  -d '{"text":"Learn Docker Compose"}'

curl -X DELETE http://localhost/goals/MongoDB-generated-id
```

## Services and data

### Frontend

The `frontend` service runs Create React App's development server. Compose
publishes port `3000`, mounts `frontend/src` into the container, and enables an
interactive terminal for the development server. The UI is implemented in
`frontend/src` and calls the API directly from the browser.

### Backend

The `backend` service runs the Express API with Nodemon. Compose mounts the
backend folder into `/app` for development and keeps container dependencies in
an anonymous `/app/node_modules` volume. Morgan writes combined-format HTTP
access logs to `/app/logs/access.log`; the named `logs` volume preserves these
logs across container recreation.

### MongoDB

MongoDB is not published to a host port in the supplied Compose file. The API
connects to it on the Compose network using the `mongodb` service name and
port `27017`. The named `data` volume is mounted at `/data/db` and preserves
database files when containers are removed.

Compose's `depends_on` determines service start order, but does not wait for
MongoDB to become ready to accept connections. The backend starts listening
after a successful database connection. If the first startup races MongoDB
initialization, inspect the logs and restart the backend after MongoDB is
ready:

```sh
docker compose logs mongodb backend
docker compose restart backend
```

## Development workflow

The project is configured for development inside Compose:

- Changes under `frontend/src` are visible to the React development server.
- Changes in the backend folder are available in the container, where the
  package's `start` script runs Nodemon.
- Changes to dependencies or Dockerfiles require rebuilding the relevant
  image, for example `docker compose up --build backend`.
- Host port `80` may already be occupied. If so, change the backend mapping in
  `docker-compose.yaml` and the API URL in `frontend/src/App.js` to the same
  available host port.

The frontend package provides `npm start`, `npm test`, and `npm run build`.
The backend package's current `test` script is a placeholder that exits with
an error because no backend tests are configured.

## Troubleshooting

### Port already allocated

Stop the process using host port `80` or `3000`, or change the corresponding
host-side port mapping in `docker-compose.yaml`. Remember that the frontend's
API URL must match the backend host port.

### Backend cannot connect to MongoDB

Check that the `mongodb` service is running, both environment files contain
matching credentials, and MongoDB has finished initializing:

```sh
docker compose ps
docker compose logs mongodb backend
```

If MongoDB started after the backend attempted its initial connection, restart
the backend with `docker compose restart backend`.

### Goals or logs appear to be missing

Check that the `data` and `logs` named volumes have not been removed. Running
`docker compose down --volumes` deletes them. A normal `docker compose down`
does not.

### Frontend shows an API/network error

Verify that the backend is listening and that host port `80` is published:

```sh
docker compose ps
docker compose logs backend
```

The browser must be able to reach `http://localhost/goals`. If you changed the
backend host port, also change the URL used by the frontend.

## Related documentation

- [Backend README](backend/README.md): API, MongoDB connection, and logging.
- [Frontend README](frontend/README.md): React app, components, and commands.
- [docker-compose.yaml](docker-compose.yaml): service, mount, port, and volume
  definitions.
