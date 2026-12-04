# worker

Java application that moves the votes from Redis to PostgreSQL.

## How it works

- At startup, it connects to Redis and PostgreSQL. It retries every second until both are reachable.
- It then waits for votes on the Redis list `votes` (`BLPOP`).
- For each vote, it inserts a row into the `votes` table, or updates it if this voter already voted.
- If the database write fails, it puts the vote back in the Redis list and exits.
- A small HTTP server on port 80 serves the health endpoints only. `GET /healthz` always answers 200. `GET /readyz` answers 200 if Redis answers `PING` and the PostgreSQL connection is valid, 503 otherwise.

The `votes` table must already exist (see `schema.sql`). The environment variables are listed in the [main README](../README.md#worker).

## Requirements

- Java 25 (JDK to build, JRE to run)
- Maven 3
- A reachable Redis server and PostgreSQL database

## Install the dependencies

```sh
mvn dependency:resolve
```

## Build

```sh
mvn package
```

This produces `target/worker-jar-with-dependencies.jar`, a single jar file that contains the application and all its dependencies.

## Run

```sh
java -jar target/worker-jar-with-dependencies.jar
```

## Test

The project has no unit tests, so `mvn test` compiles the code and runs nothing. Once the worker is running, check it by hand:

```sh
curl http://localhost/healthz
curl http://localhost/readyz
```

`/readyz` must answer `ok`. Then push a vote into Redis and check that it reaches the database:

```sh
redis-cli RPUSH votes '{"voter_id":"test","vote":"a"}'
psql -c "SELECT * FROM votes WHERE id = 'test';"
```
