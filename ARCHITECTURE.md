# ChessBoard — Architecture

Bird's-eye view of the ecosystem: what exists, where it lives, who owns which truth and why it has this shape. It does **not** explain how each module is built (each repo's README does) nor how an endpoint works inside (that is internal documentation). Anything that changes weekly — exact versions, phase status, debt — is left out on purpose.

Verified against the code on 2026-11-21.

## 1. What it is

A platform to play chess against Stockfish or against another person, from the browser or from a **physical board** (Millennium eONE ChessLink over BLE), with a clock, durable history, per-move analysis, **assisted play** (hints graded by level) and **tactics training** (rated puzzles, rush and streak). It runs on a self-hosted k3s cluster (`ns chessboard`) and leans on infrastructure shared with other projects (identity, config, messaging, observability).

```mermaid
flowchart TB
  subgraph CLIENTS[" Clients "]
    UI[":Chessboard-UI<br/>Angular SPA + in-pod Caddy"]
    BRIDGE[":ChessLink-Bridge<br/>Python · BLE ↔ WS"]
    WATCH[":WearOS-Bridge<br/>Kotlin · BLE ↔ WS"]
  end

  BFF[":chessboard-api · BFF :9136<br/>Spring Cloud Gateway + OAuth2 client"]
  BOARD[":Millennium eONE<br/>physical board · BLE"]

  subgraph CORE[" ns chessboard "]
    ORCH[":chessboard-orchestrator :9135<br/>live session · HTTP + WS"]
    ENG[":chessboard-engine :9133<br/>stateless compute · Stockfish"]
    HIS[":chessboard-history :9134<br/>durable truth"]
    ANA[":chessboard-analysis :9137<br/>async enrichment"]
    TRN[":chessboard-training :9138<br/>tactics training · servlet"]
  end

  subgraph STATE[" State "]
    REDIS[("Redis<br/>BFF session · game hot-store")]
    MONGO[("MongoDB<br/>games · players · devices")]
    KAFKA[("Kafka<br/>game.* · engine.*")]
    PG[("PostgreSQL<br/>puzzles · attempts · training rating")]
  end

  subgraph INFRA[" ns infra · shared "]
    AUTH[":authorization-server"]
    USERS[":users-service"]
    CFG[":config-server"]
  end

  UI --> BFF
  BRIDGE --> BFF
  WATCH --> BFF
  UI -.->|"Web Bluetooth"| BOARD
  BRIDGE -.->|"BLE"| BOARD
  WATCH -.->|"BLE"| BOARD
  BFF -->|"TokenRelay · http and ws"| ORCH
  BFF --> HIS
  BFF --> ENG
  BFF --> USERS
  BFF --> TRN
  TRN --> PG
  ORCH --> ENG
  ORCH --> HIS
  ORCH --> REDIS
  ORCH --> KAFKA
  BFF --> REDIS
  HIS --> MONGO
  KAFKA --> ANA --> KAFKA
  KAFKA --> ENG
  KAFKA --> HIS
  BFF -.->|"authorization_code + PKCE"| AUTH
  ORCH & ENG & HIS & TRN -.->|"JWKS"| AUTH
  BFF & ORCH & ENG & HIS & ANA & TRN -.-> CFG

  classDef io fill:#d5f5d5,stroke:#2d7a2d,color:#123
  classDef step fill:#d9e8fb,stroke:#2b6cb0,color:#123
  classDef db fill:#fff3c4,stroke:#b7791f,color:#123
  classDef lib fill:#eee,stroke:#888,color:#333,stroke-dasharray:4 3
  class UI,BRIDGE,WATCH io
  class BFF,ORCH,ENG,HIS,ANA,TRN step
  class REDIS,MONGO,KAFKA,PG db
  class AUTH,USERS,CFG,BOARD lib
```

## 2. Repo map

Every module is **its own git repo**; this repo is the umbrella. Directory name, `artifactId` and `spring.application.name` **do not match** — this table is the source of truth.

| Repo                                            | app name                  | Type                            | Port | Role in one sentence                                                                                                                                                                                                                                                                               |
| ----------------------------------------------- | ------------------------- | ------------------------------- | ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Chessboard-Api`                                | `chessboard-api`          | Gateway BFF                     | 9136 | The edge: browser session, OAuth2, proxy with `TokenRelay=` to everything else                                                                                                                                                                                                                     |
| `Chessboard-Orchestrator-Service`               | `chessboard-orchestrator` | WebFlux                         | 9135 | Live game session: turn, clock, WS move-loop, matchmaking, device channel                                                                                                                                                                                                                          |
| `Chessboard-Engine`                             | `chessboard-engine`       | WebFlux                         | 9133 | Stateless compute over a pool of Stockfish processes (UCI). One Deployment (`chessboard-engine-service`, role `unified`): the play and query APIs plus the Kafka classify consumer share one pool of 3 engines per pod, with one engine reserved for live play (`stockfish.pool.play-reserve`) |
| `Chessboard-History-Service`                    | `chessboard-history`      | WebFlux                         | 9134 | Durable truth in MongoDB: games, moves, annotations, players, devices                                                                                                                                                                                                                              |
| `Chessboard-Analysis-Service`                   | `chessboard-analysis`     | Servlet (actuator only)         | 9137 | Kafka in, Kafka out: asks for each move to be classified and publishes the annotation                                                                                                                                                                                                              |
| `Chessboard-Training-Service` | `chessboard-training` | Servlet (Spring MVC + JPA) | 9138 | Tactics training over its own PostgreSQL: rated puzzles (Glicko-2), rush and streak sessions, history; catalogue imported from the lichess CC0 puzzle dataset |
| `Chessboard-{Engine,History,Orchestrator,Training}-Spec` | —                         | OpenAPI contract                | —    | Codegen (`interfaceOnly`; reactive + `delegatePattern`, except Training: servlet interfaces, no delegate) → JAR to a Maven registry                                                                                                                                                                                                                            |
| `Chessboard-Rating-Lib` | — | Java library | — | Glicko-2 rating engine (JAR to the Maven registry), used by Training |
| `Chessboard-ChessLink-Bridge`                   | —                         | Python ≥ 3.11 + npm workspace (TypeScript) | —    | Everything that talks to the physical board: the Python terminal bridge (BLE ↔ WS, until it is replaced) and `@chessboard/chesslink-core`, the TypeScript library (protocol, board driver, board ↔ game sync) that the browser UI uses over Web Bluetooth |
| `Chessboard-WearOS-Bridge` | — | Wear OS app (Kotlin, Gradle) | — | The board bridge on a watch: a paired device like the Python bridge, with the phone or any browser as the screen. `:chesslink` is a pure Kotlin port of the board protocol and sync; `:wear` is the app |
| `cluster-ops-bot` (outside this set)            | `cluster-ops-bot`         | Python ≥ 3.12 (ns `monitoring`) | —    | Cluster-wide Telegram bot; for ChessBoard it answers `/chess status` and `/chess games` by reading Prometheus, plus `/alerts chess` and silences                                                                                                                                                                                          |
| `Chessboard-UI`                                 | `chessboard-ui`           | Angular 21                      | 8080 | SPA; its in-pod Caddy proxies the BFF so both share one origin                                                                                                                                                                                                                                     |

## 3. Who owns which truth

This is the decision that shapes everything else. Each kind of state has **exactly one owner**; everyone else queries it or receives it as an event.

| Truth                                                                  | Owner                                             | Where                                           | Why                                                                                                  |
| ---------------------------------------------------------------------- | ------------------------------------------------- | ----------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Computation** (best move, evaluation, classification)                | Engine                                            | Nowhere — stateless (D1)                        | One Stockfish process per request from a `reactor-pool`; scales horizontally and dies losing nothing |
| **Live session** (turn, running clock, open socket, board lease)       | Orchestrator                                      | Redis (hot-store, `deadline:{gameId}` with TTL) | Move latency; the clock expires via keyspace event, not polling                                      |
| **Durable game** (moves, result, annotations, player profile, devices) | History                                           | MongoDB                                         | `appendMove` is a CAS on `ply`: two concurrent writes cannot reorder the game                        |
| **Annotation of each move**                                            | Analysis (computes) → History (persists)          | Kafka in between                                | Enrichment must not delay the move: async and retryable                                              |
| **Training** (puzzle catalogue, attempts, sessions, training rating) | Training | PostgreSQL (DB `training`) | Relational data with uniqueness invariants (one open attempt, one active session per user) enforced by partial unique indexes; Training never reads or writes History, and games do not move the training rating |
| **User identity**                                                      | `authorization-server` + `users-service` (shared) | Outside this ecosystem                          | Reuse the house identity provider (D5)                                                               |
| **Browser session**                                                    | BFF                                               | Redis (`chessboard-api:session`)                | The cookie never leaves the BFF; only Bearer tokens travel inwards                                   |

Derived rule: **persist-before-ack**. The Orchestrator does not confirm a move over the WS until History has written it. If History is down, the game stops; there are no "Redis-only" moves.

## 4. Main flows

Skeleton only; per-layer detail lives in internal documentation.

**Human vs machine move (browser).** UI → `ws` through the BFF (route `chessboard-orchestrator-ws`, authenticated with a **single-use ticket**) → Orchestrator validates turn and legality → `POST /games/{id}/moves` to History (CAS) → publishes `game.move-appended` → asks the Engine for `bestMove` → repeats the cycle for the reply → `move` frame to the UI. Clock in Redis; on expiry, `KeyspaceExpiryListener` closes the game.

**Move from the physical board.** The bridge detects the move by **occupancy** diff (the eONE does not identify pieces) → same WS move-loop through the BFF, but over the **device channel** (`chessboard-orchestrator-devices-ws`, `SCOPE_device:link`) → the opponent's reply comes back over the socket and the bridge lights it on the LEDs. The bridge talks **only to the BFF**. The **Wear OS app** takes the same path as a paired device of its own, so the backend cannot tell it from the Python bridge; it plays one side per board and gives the same LED hints, at the level of the player's profile. From the **browser** (Chrome and Edge, or Brave with the Web Bluetooth flag) there is no bridge: the UI talks to the eONE directly over Web Bluetooth, and the board is a *peripheral of the user's own session*, not a device. The occupancy diff runs in the browser (`@chessboard/chesslink-core`) and a wood move leaves through the same game socket as a screen move (`applyOptimistic` + a `move` frame), so there is no pairing, attach, presence or device channel and the backend does not change. The browser board and a paired board never play the same side: the UI opens no session while a paired board already holds the user's side.

**Async annotation.** `game.move-appended` → Analysis (`analysis-requests`) publishes `engine.classify-requested` → Engine classifies and publishes `engine.classify-completed` → Analysis (`analysis-annotations`) publishes `game.move-annotated` → History persists the mark. Nobody on the hot path waits for this chain; the UI sees it when opening the analysis tab.

**Training puzzle.** UI → BFF (route `chessboard-training`, `TokenRelay=`) → Training picks a puzzle near the user's rating and opens an attempt → each move is judged **on the server** (the solution never leaves it while the attempt is open) → on the final move or the first wrong one, the attempt closes and the Glicko-2 training rating is updated in the same transaction. Rush and streak sessions run on a server deadline and never touch the rating. No events, no calls to other services.

**Login.** Browser → BFF (`authorization_code` + PKCE, client `chessboard-bff`) → `SESSION` cookie in Redis. The bridges (Python and Wear OS) have no browser: they share an M2M client (`chesslink-bridge`), and each board has a device identity of its own, claimed from the browser with a pairing code.

## 5. Invariants

What does not get broken without a conversation first:

1. **Contract-first.** New endpoint = edit the `*-Spec` → publish the JAR → bump the pin in the service → implement the regenerated `*Api`. No service generates code in its own module; generated code lives in `com.burron.*`, implementations in `com.artfern95.*`.
2. **Moves travel over WebSocket and are in no OpenAPI contract.** The Orchestrator contract covers Games, Invites and Meta; the move-loop is documented internally.
3. **One owner per truth** (§3) and **persist-before-ack**.
4. **Assist thresholds live in two places and move together**: the Engine's `classify` buckets (300 / 100 / 50) and the `assist` module of `@chessboard/chesslink-core` (`thresholdFor`, `severityFor` and the `effectiveCp` / `cpLoss` port of `StockfishServiceImpl`). The UI and the CLI import them from the core instead of keeping a copy; the Python bridge's `assist/levels.py` stays as a third copy until it is retired, and the Wear OS app has its own Kotlin port (`:chesslink`, package `assist`). If they drift, the hint does not match the annotation that arrives later.
5. **Security per plane.** BFF = OAuth2 client (the only cookie → Bearer translation). Orchestrator, History and Training = `authenticated()` resource servers, History with `SCOPE_history:read|write` for the service plane. **The Engine is still `permitAll`**: reachable only via internal DNS and the BFF. Analysis exposes no API.
6. **Events keyed by `gameId`.** Per-game ordering guaranteed in Kafka; consumers are idempotent on `(gameId, ply)`.

## 6. Shared infrastructure

| Resource                      | Used by                                  | What matters                                                                                                                                                                                          |
| ----------------------------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Redis** (Sentinel)          | BFF and Orchestrator, shared             | DB 0; the clock depends on `notify-keyspace-events` with `Ex`                                                                                                                                         |
| **MongoDB** (single node)     | History only                             | No multi-document transactions; Mongock migrations, non-transactional                                                                                                                                 |
| **PostgreSQL** (CloudNativePG `postgres-prod`) | Training only (within ChessBoard) | DB `training` with a CNPG-managed role; the cluster is shared with other projects. Flyway migrations |
| **Kafka**                     | Orchestrator, Analysis, Engine, History  | 6 topics: `game.{created,move-appended,move-annotated,finished}`, `engine.classify-{requested,completed}`                                                                                             |
| **authorization-server**      | The five resource servers + BFF          | Public `issuer-uri`, JWKS over internal DNS (no egress)                                                                                                                                               |
| **config-server**             | The six Java services                    | All config lives there, one folder per app; modules ship only name and version                                                                                                                        |
| **Maven registry** (Nexus)    | Everyone                                 | Contract JARs, internal libs (`errors-reactive`, `metrics`), the rating library, the filtered lichess puzzle dataset, Stockfish binaries, Docker images                                                                                                        |
| **OTLP collector**            | Engine, History, Orchestrator, Training  | Metrics + traces, full sampling                                                                                                                                                                       |
| **Prometheus + Alertmanager** | cluster-ops-bot (reads); Alertmanager → Telegram | Same bot and same `alertmanager-telegram` Secret in `monitoring`; the bot only answers the authorised chat                                                                                            |
| **KEDA** (ns `keda`)          | The Engine                               | One `ScaledObject` (2–4 replicas): `cpu` + pending leases (`chess_pool_pending` + `chess_admission_pending`) + lag of the `engine-classify` group; `fallback.replicas: 2`. The cluster's only `external.metrics.k8s.io` adapter |

## 7. Build and deploy

- **Java 21, Spring Boot 3.5.x, Spring Cloud 2025.0.x** in the six services; shared `commons.library.version`. All are WebFlux except Analysis (actuator only) and Training (servlet: Spring MVC + JPA). **No Maven wrapper** and **no aggregator POM**: every module builds on its own.
- **No Eureka.** Discovery via Kubernetes DNS; services are addressed by their `Service` name.
- **TeamCity** per repo (`.teamcity/` in Kotlin DSL): the `*-Spec` repos are CI-only (JAR to the registry); the six services have CI + CD (image to the registry, `kubectl apply -k k8s/`). The ops bot is now `cluster-ops-bot`, outside this repo set; its TeamCity project is still `Chessboard_ChessboardOpsBot`, under `Chessboard`. The bridge repo has CI only for its npm workspace (tests, then publishes `@chessboard/*` packages to the registry); the Python bridge has no pipeline, and neither has the Wear OS app yet (it is built locally and installed over `adb`).
- **No Ingress**: an edge Caddy (DaemonSet) → the UI's in-pod Caddy → BFF. UI and BFF **share one origin** on purpose (first-party cookie, no CORS).
- Engine image on `ubuntu:22.04` (Stockfish requires glibc 2.35); the binary is not in the repo, `scripts/fetch-engines.sh` fetches it from the registry.
- Training bakes the filtered lichess dataset into its image (CI fetches it from the registry, like the Stockfish binary); a one-off Kubernetes Job with the `import` profile loads it into PostgreSQL, idempotent per dataset version.

## 8. Decisions

Summary; full ADRs are internal.

| #   | Decision                                                   | Visible consequence                                                                                                                                                    |
| --- | ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D1  | **Stateless** Engine with a process pool                   | No engine session; durable UCI options are re-applied on every lease                                                                                                   |
| D2  | History on reactive **MongoDB**                            | Game = document; `appendMove` CAS instead of transactions                                                                                                              |
| D3  | **Dedicated Orchestrator** for the game flow               | The Engine knows nothing about games; the Orchestrator knows no chess beyond legality                                                                                  |
| D4  | UI in **Angular**                                          | Contracts copied and pinned by hand in `src/api/`, regenerated with `typescript-angular`                                                                               |
| D5  | **Reuse** the house `authorization-server`                 | OAuth2 clients are declared in the identity provisioning repo, not here                                                                                                |
| —   | **Async** enrichment in a separate service (Analysis)      | Zero HTTP in Analysis; a chain of three topics instead of one synchronous call                                                                                         |
| —   | **Training** as its own servlet service on PostgreSQL, catalogue **imported** from the lichess CC0 dataset | No Kafka and no calls to other services; rating, attempts and sessions live in relational tables; puzzles are not generated, the dataset is filtered once per version and loaded by a Job |
| D6  | Engine roles by contract tag + **Elo levels**, run as **one Deployment** | `difficulty` 0–20 → `stockfish.levels` (`UCI_Elo` + `go` + `sampling-cp`), not `Skill Level`; `move` via chesslib without a lease. The `play`/`query`/`classify` roles stay in the contract and the code, but production runs them together (role `unified`): an admission gate caps non-play leases at `max-size − play-reserve` engines so analysis and classification never starve the live game |

## 9. Known limits

Structural ones only.

- The Engine is `permitAll`: security rests on only the BFF and the internal network reaching it.
- Redis and Kafka are shared with other projects; a config change there (e.g. `notify-keyspace-events`) affects the clock.
- No Ingress and no Mongo replica set: the cluster serves a single household.
- Migration to **Spring Boot 4** pending for the six services at once.

## 10. Where the detail is

- **How to build each module and its gotchas** → each repo's README.
- **Clone everything** → `./clone-all.sh` in this repo (see `README.md`).
- **Plans, specs, ADRs and per-endpoint maps** → private documentation, not published.
