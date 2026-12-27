# Programmable World

A multiplayer sandbox where players build a persistent world together by programming entities, defining custom components, and setting physical rules in their own regions.

This Rust workspace contains the project structure only. All 15 packages are empty libraries, including the future server and client. There are no executables, package dependencies, or test cases yet.

## Build

From the repository root, use the stable Rust toolchain selected by `rust-toolchain.toml`.

```sh
cargo build --workspace --locked --offline
cargo test --workspace --locked --offline
```

The root is a virtual Cargo workspace. A plain `cargo build` also builds every member. Package names use the directory name with a `pw-` prefix under `crates/` and a `programmable-world-` prefix under `apps/`. Each package needs a `src/lib.rs` for Cargo to recognize its library target. These files are intentionally blank.

## Architecture

The central server will own the canonical world. Clients and player scripts can request changes. The server will check region boundaries and permissions before applying changes, persisting the result, and replicating it to clients. Only the server can commit a change.

The core engine follows a microkernel design. It coordinates system execution and event delivery. The entity component system (ECS) separates entity identity and component data from the systems that act on them. The server assembles those systems, so the core can stay independent of physics, storage, networking, and the script runtime.

Player programs will use the SDK to describe entities, components, and rules. The server will run them in a sandbox with a region-scoped view of the world. The SDK and the client share public contracts with the server and have no dependency on its internal state.

## Module boundaries

The last column lists **intended direct dependencies** by directory name. Cargo manifests will declare dependencies when the corresponding code needs them. Workspace membership alone creates no dependency between packages.

| Path | Responsibility | May depend on |
| --- | --- | --- |
| `crates/shared-contracts` | Public identifiers, commands, and replicated state formats | None |
| `crates/ecs` | Entity identity, component storage, queries, and systems | None |
| `crates/events` | Internal event publication and delivery | None |
| `crates/core` | Engine lifecycle, scheduling, and coordination | ecs, events |
| `crates/world` | Live world state and entity lifecycle | ecs, shared-contracts |
| `crates/regions` | Spatial boundaries, ownership, and region-specific rules | shared-contracts |
| `crates/permissions` | Authorization of player and script actions within regions | regions, shared-contracts |
| `crates/physics` | Simulation of entities under applicable regional rules | ecs, regions |
| `crates/script-runtime` | Isolated execution, resource limits, and permitted host operations | permissions, shared-contracts |
| `crates/player-sdk` | Authoring tools for player programs | shared-contracts |
| `crates/networking` | Transport of commands and state updates between client and server | shared-contracts |
| `crates/persistence` | Durable storage and recovery of world and region state | world, regions |
| `crates/rendering` | Visual presentation of replicated state | shared-contracts |
| `apps/client` | Player input, local view, and rendering coordination | networking, rendering, shared-contracts |
| `apps/server` | Assembly of the authoritative simulation and its external services | core, world, regions, physics, permissions, script-runtime, networking, persistence, shared-contracts |

Libraries never depend on `apps/`. The server connects the modules at the application boundary. For instance, persistence can consume world state without the world module knowing how storage works.

## Tests and documentation

- `tests/` is reserved for future cross-application tests. Cargo does not discover tests at a virtual workspace root. Package integration tests belong in each package's own `tests/` directory.
- `docs/` is reserved for architecture decisions, protocol specifications, and player documentation.
