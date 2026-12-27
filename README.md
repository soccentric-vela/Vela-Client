# Vela-Client

## Overview

Vela-Client is the C++ daemon that runs on the target board, streams HAL test results to the server and serves `HalService` for the SDK. It is cross-built for ARM64 in Docker and runs under systemd.

## How it fits

![How Vela-Client fits in](docs/diagrams/system.drawio.svg)

It builds against Vela-HAL, sends results to Vela-Server over gRPC and accepts gRPC calls from Vela-PySDK. meta-vela has a recipe that builds it into the image.

## Getting started

See [Getting started](docs/getting-started.md).
The earlier README is kept in [docs/overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
