# result

Node.js/Express web application that displays the poll results live.

## How it works

- At startup, it connects to PostgreSQL. It retries every second, and gives up after 1000 attempts.
- Every second, it counts the votes per option in the `votes` table.
- It sends the counts to every open browser through Socket.IO, so the page updates without a reload.
- `GET /` serves the results page (`views/`).
- `GET /healthz` always answers 200. `GET /readyz` answers 200 if PostgreSQL answers `SELECT 1`, 503 otherwise.

The application listens on port 80. The `votes` table must already exist (see `schema.sql`). The environment variables are listed in the [main README](../README.md#result).

## Requirements

- Node.js 24 and npm
- A reachable PostgreSQL database

## Install the dependencies

```sh
npm install
```

To install the exact versions from `package-lock.json`, use `npm ci` instead.

## Run

```sh
node server.js
```

## Test

This application has no automated tests: `npm test` only prints `Error: no test specified` and fails. Once it is running, check it by hand:

```sh
curl http://localhost/healthz
curl http://localhost/readyz
```

`/readyz` must answer `OK`. Then open `http://localhost/` in a browser: the page must show the vote percentages and the total number of votes.
