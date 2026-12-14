# Backend

Node.js and Express REST API for the Docker Compose Goals App. It persists goal
documents in MongoDB through Mongoose and writes HTTP access logs using Morgan.
For project-wide setup and Compose instructions, see the [root README](../README.md).

## Responsibilities

- `GET /goals`: retrieve all saved goals.
- `POST /goals`: validate and save a goal.
- `DELETE /goals/:id`: delete a goal by MongoDB document ID.
- Write combined-format HTTP access logs to `logs/access.log`.
- Allow cross-origin requests from the frontend.

## Requirements and configuration

The recommended way to run this service is through Docker Compose from the
repository root. The API expects MongoDB to be reachable at the hostname
`mongodb` on port `27017`; this hostname is provided by the Compose network.

Compose loads credentials from `env/backend.env`. It expects:

| Variable | Purpose |
| --- | --- |
| `MONGODB_USERNAME` | MongoDB username |
| `MONGODB_PASSWORD` | MongoDB password |

These credentials must match the root account initialized through
`env/mongo.env`. Keep credentials private. MongoDB authentication is configured
with `authSource=admin`; application data is stored in the `course-goals`
database.

## Start the service

From the repository root:

```sh
docker compose up --build backend
```

The service is published on [http://localhost](http://localhost) at host port
`80`. The backend begins listening after it connects to MongoDB. In a separate
terminal, check logs with:

```sh
docker compose logs -f backend
```

The container uses Nodemon to restart the API when mounted backend files
change. Compose mounts the local backend folder at `/app`, keeps
`/app/node_modules` in an anonymous volume, and mounts the named `logs` volume
at `/app/logs`.

## API

All request and response bodies use JSON.

### `GET /goals`

Response: `200 OK`.

```json
{
  "goals": [
    { "id": "MongoDB-generated-id", "text": "Learn Docker" }
  ]
}
```

### `POST /goals`

Request:

```json
{ "text": "Learn Docker" }
```

Response: `201 Created`.

```json
{
  "message": "Goal saved",
  "goal": { "id": "MongoDB-generated-id", "text": "Learn Docker" }
}
```

An empty or whitespace-only `text` returns `422 Unprocessable Entity` with
`{"message":"Invalid goal text."}`. Database errors return `500 Internal Server
Error`.

### `DELETE /goals/:id`

Deletes the document with the specified ID and responds with `200 OK`:

```json
{ "message": "Deleted goal!" }
```

The current implementation responds successfully even if no document matched
the ID. Database errors return `500 Internal Server Error`.

## Data model

The Mongoose `Goal` model is defined in `models/goal.js`. Each document has a
`text` string and the standard MongoDB `_id`; the API serializes `_id` as `id`
in responses.

## Logging

Morgan writes combined HTTP access log entries to `logs/access.log`. Compose
persists this path with the named `logs` volume. Application activity and
errors are also written to the container's standard output/error streams:

```sh
docker compose logs -f backend
```

## Local development

The package's `start` script runs `nodemon app.js`. Although the package can be
installed with `npm install`, the application is configured to connect to the
Compose hostname `mongodb`, so use `docker compose up backend` to provide its
expected database network and environment.

There is currently no backend test suite: `npm test` is a placeholder and
returns a failing exit status.
