# Getting started

## Prerequisites

- Docker, usable without sudo (`make docker-install` checks this)
- GNU Make
- `Vela-HAL` checked out beside this repository (`make docker-image` fetches it if missing)
- For deployment: SSH access to the board

## Build

```sh
make setup
make build
```

## Run

Set `server_address` in `conf/client.conf`, then deploy and run on a board:

```sh
make run-a IP_A=<board address>
```

For local development there is also `./run.sh`.

## Test

```sh
make test
```

## Troubleshooting

No known issues recorded.
