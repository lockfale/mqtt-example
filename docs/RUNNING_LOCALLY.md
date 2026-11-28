# Running mqtt-example locally

This guide takes you from a fresh clone to a message arriving in the subscriber.
Follow the sections in order. Nothing here needs another document.

The project is two scripts and a broker:

| Piece | What it does |
|---|---|
| `docker-compose.infrastructure.yaml` | Runs an EMQX 5.8.6 broker in Docker |
| `subscriber.py` | Connects, subscribes to `some/cool/#`, logs every message, runs until you stop it |
| `publisher.py` | Connects, publishes one `{"hello": "world"}` message to `some/cool/topic`, exits |

---

## 1. Prerequisites

Install these before you start. Versions are the ones this guide was verified against.

| Tool | Version needed | Check it |
|---|---|---|
| Python | 3.12 or newer (`pyproject.toml` requires `^3.12`) | `python3 --version` |
| Poetry | 2.x | `poetry --version` |
| Docker | Any release with Compose v2+ | `docker compose version` |

You also need TCP ports **1883**, **8883** and **18083** free on localhost. Check them:

```bash
ss -ltn | grep -E ':1883|:8883|:18083'
```

No output means all three are free.

### Installing Poetry

Linux and macOS:

```bash
pipx install poetry
poetry --version
```

Windows, via [Scoop](https://scoop.sh/) and [pipx](https://pipx.pypa.io/stable/installation/):

```bash
pipx install poetry
poetry --version
```

No IDE or editor setup is required.

---

## 2. Installation

Clone the repository and change into it:

```bash
git clone https://github.com/lockfale/mqtt-example.git
cd mqtt-example
```

Regenerate the lock file, then install:

```bash
poetry lock
poetry install --no-root
```

**Run `poetry lock` first. It is not optional.** The committed `poetry.lock` is older than
`pyproject.toml`, so skipping it fails:

```text
pyproject.toml changed significantly since poetry.lock was last generated.
Run `poetry lock` to fix the lock file.
```

That exits non-zero and installs nothing.

`--no-root` matters too. This repo is a pair of standalone scripts, not an installable
package, so there is no root package to install.

---

## 3. Configuration

**There is nothing to configure, and no `.env` file to create.** Every connection setting is
hardcoded in the source. Both scripts import `os` but never read an environment variable.

To point the scripts somewhere other than a local broker, edit them directly:

| Setting | Value | Where |
|---|---|---|
| Broker host | `localhost` | `subscriber.py:69`, `publisher.py:25` |
| Broker port | `1883` | `subscriber.py:70`, `publisher.py:26` |
| Username | `test` | `subscriber.py:60`, `publisher.py:21` |
| Password | `test123` | `subscriber.py:61`, `publisher.py:22` |
| Subscribe topic | `some/cool/#` (QoS 1) | `subscriber.py:22` |
| Publish topic | `some/cool/topic` (QoS 1) | `publisher.py:31` |

The username and password are illustrative only. The broker starts with anonymous access
allowed, so it accepts the connection without checking them. They are in the source to show
where credentials would go.

Logging is configured by `log.ini`, which sets the `[%(asctime)s] [%(levelname)s]
[%(filename)s:%(lineno)d]: %(message)s` format at `INFO`.

---

## 4. Starting the service

### Step 1 — start the broker

```bash
docker compose -f docker-compose.infrastructure.yaml up -d
```

This creates a Compose project named `mqtt-infrastructure`, a Docker network named `mqtt-net`,
and one container named `emqx` publishing three ports:

| Port | Purpose |
|---|---|
| 1883 | MQTT, no TLS — the one both scripts use |
| 8883 | MQTT over TLS — published, but unused by these scripts |
| 18083 | EMQX web dashboard |

Wait for the broker to report ready:

```bash
docker exec emqx emqx ctl status
```

Expected:

```text
Node 'emqx@172.23.0.2' 5.8.6 is started
```

The IP address will differ on your machine.

### Step 2 — start the subscriber

**Run this from the repository root.** Use a terminal you can leave open; the subscriber does
not exit on its own.

```bash
poetry run python subscriber.py
```

### Step 3 — publish a message

In a second terminal, also at the repository root:

```bash
poetry run python publisher.py
```

The publisher sends one message and exits 0.

> Use `poetry run python <script>.py`. The scripts are not executable and have no shebang, so
> `poetry run ./subscriber.py` fails with `[Errno 13] Permission denied`.

---

## 5. Verification

The subscriber is working when its log shows four startup lines, then the topic and payload of
the message you published:

```text
[2026-11-28 22:10:46,318.318] [INFO] [subscriber.py:56]: Creating client: subscriber-local
[2026-11-28 22:10:46,318.318] [INFO] [subscriber.py:71]: Connecting to localhost:1883...
[2026-11-28 22:10:46,321.321] [INFO] [subscriber.py:15]: Connected with result code: Success
[2026-11-28 22:10:46,322.322] [INFO] [subscriber.py:43]: Subscribed with QoS: 1
[2026-11-28 22:10:52,407.407] [INFO] [subscriber.py:33]: some/cool/topic
[2026-11-28 22:10:52,407.407] [INFO] [subscriber.py:34]: b'{"hello": "world"}'
```

Check all four of these:

1. `Connected with result code: Success` — the broker accepted the connection.
2. `Subscribed with QoS: 1` — the subscription was granted, not rejected.
3. `some/cool/topic` — the topic the message arrived on.
4. `b'{"hello": "world"}'` — the payload.

The publisher prints two lines and exits:

```text
[2026-11-28 22:10:52,403.403] [INFO] [publisher.py:17]: Creating client: publisher-local
[2026-11-28 22:10:52,403.403] [INFO] [publisher.py:27]: Connecting to localhost:1883...
```

An idle subscriber logs `Heartbeat: 1000` roughly every 100 seconds. That means it is alive,
not that a message arrived.

### Optional — check the dashboard

Open <http://localhost:18083>. The default login is `admin` / `public`. Connected clients appear
under Monitoring.

---

## 6. Troubleshooting

### `ConnectionRefusedError: [Errno 111] Connection refused`

The broker is not running. Confirm and start it:

```bash
docker ps --filter name=emqx
docker compose -f docker-compose.infrastructure.yaml up -d
```

### `FileNotFoundError: log.ini doesn't exist`

You ran the script from the wrong directory. `log.ini` is loaded by relative path
(`subscriber.py:8`, `publisher.py:11`), so the repository root must be your working directory.

```bash
cd /path/to/mqtt-example
poetry run python subscriber.py
```

### `pyproject.toml changed significantly since poetry.lock was last generated`

Run `poetry lock`, then `poetry install --no-root` again. See section 2.

### `[Errno 13] Permission denied: './subscriber.py'`

You ran the script as a command. Call Python explicitly: `poetry run python subscriber.py`.

### Broker will not start, or port is already allocated

Something else holds 1883, 8883 or 18083. Find it:

```bash
ss -ltnp | grep -E ':1883|:8883|:18083'
```

A leftover `emqx` container from an earlier run is the usual cause. Check with
`docker ps -a --filter name=emqx`. Either stop the other process, or change the left-hand
side of the port mappings in `docker-compose.infrastructure.yaml` and update the port in
`subscriber.py:70` and `publisher.py:26` to match.

### Subscriber connects but no message arrives

1. Confirm `Subscribed with QoS: 1` appeared. A `Subscription rejected` line means the broker
   refused it.
2. Confirm the publisher exited 0.
3. Confirm both topics still match: `publisher.py:31` must fall under `subscriber.py:22`.
   `some/cool/#` matches `some/cool/topic`.

The subscriber ignores retained messages by design (`subscriber.py:29`), so a retained message
published by another client logs `Skipping retained message` instead of its payload.

---

## 7. Cleanup

Stop the subscriber with `Ctrl+C` in its terminal. The publisher has already exited.

Remove the broker container and its network:

```bash
docker compose -f docker-compose.infrastructure.yaml down
```

To keep the container but stop it, use `stop` instead of `down`, then `start` to resume:

```bash
docker compose -f docker-compose.infrastructure.yaml stop
docker compose -f docker-compose.infrastructure.yaml start
```

The broker stores no data on your host. `docker-compose.infrastructure.yaml` declares a
`redis-data` volume, but no service uses it, so nothing is written there.

Delete the Python virtual environment if you want the disk space back:

```bash
poetry env remove --all
```

`poetry lock` may have modified `poetry.lock`. Discard that if you do not want to keep it:

```bash
git checkout -- poetry.lock
```
