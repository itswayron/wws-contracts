# WWS Contracts

Central Protocol Buffers (`.proto`) contract definitions for internal gRPC communication across the **Wayron Web Services (WWS)** ecosystem.

## Contracts

- `wws/registry/v1/service_control.proto` — Downstream service capability sync and bidirectional presence heartbeat (`ServiceControlService`).
- `wws/registry/v1/gateway_control.proto` — Gateway route/policy config sync and API key resolution (`GatewayControlService`).

## Local Development

Publish the generated Kotlin/gRPC artifact to your local Maven repository (`~/.m2`):

```bash
./gradlew build publishToMavenLocal
```

Other WWS repositories (`registry`, `gateway`, `auth`, and future SDKs) consume `dev.wayron.wws:wws-contracts:0.1.0-SNAPSHOT` via `mavenLocal()` in development and GitHub Packages in CI.
