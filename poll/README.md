# poll

Python/Flask web application that serves the voting page.

## How it works

- `GET /` renders the voting page with four options (`OPTION_A` to `OPTION_D`).
- `POST /` receives a vote (`a`, `b`, `c` or `d`) and pushes it as a JSON message (`{"voter_id": ..., "vote": ...}`) onto the Redis list `votes`.
- Each voter is identified by a `voter_id` cookie, so a voter can change their vote.
- `GET /healthz` always answers 200. `GET /readyz` answers 200 if Redis answers `PING`, 503 otherwise.

The application listens on port 80. Its environment variables are listed in the [main README](../README.md#poll).

## Requirements

- Python 3.14
- A reachable Redis server

## Install the dependencies

```sh
pip3 install -r requirements.txt
```

## Run

With the development server:

```sh
flask run --host=0.0.0.0 --port=80
```

Or with gunicorn, a production WSGI server (included in `requirements.txt`):

```sh
gunicorn --bind 0.0.0.0:80 wsgi:app
```

## Test

This application has no automated tests. Once it is running, check it by hand:

```sh
curl http://localhost/healthz
curl http://localhost/readyz
curl -X POST -d vote=a http://localhost/
```

`/readyz` must answer `ok`. The last command must return the page with option A marked as chosen, and a new vote must appear in Redis (`redis-cli LRANGE votes 0 -1`, until the worker consumes it).
