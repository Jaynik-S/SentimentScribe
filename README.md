<p align="center">
  <img src="frontend/public/icon.png" alt="SentimentScribe icon" width="88" />
</p>

<h1 align="center">SentimentScribe</h1>

<p align="center">
  <strong>Privacy-first journaling with client-side AES-GCM encryption, offline-first sync, and on-demand music &amp; movie recommendations.</strong>
</p>

<p align="center">
  <a href="https://sentimentscribe.cloud">Live App</a> ·
  <a href="#features">Features</a> ·
  <a href="#getting-started">Getting Started</a> ·
  <a href="#how-it-works">How It Works</a> ·
  <a href="#privacy-model">Privacy Model</a>
</p>

https://github.com/user-attachments/assets/125ce119-41ab-434d-91d5-bc919bfa8311

---

## Overview

Most journaling apps force a trade-off between privacy and insight: either your entries sit in plaintext on a server so an algorithm can analyze them, or you write in an isolated local file with no reflection tools or multi-device sync.

**SentimentScribe** separates storage from analysis:

- **Zero-plaintext storage:** Entries are encrypted in your browser with the Web Crypto API (`PBKDF2-SHA256` + `AES-GCM`) before leaving the device. PostgreSQL stores ciphertext, IVs, and algorithm metadata only.
- **Offline-first writing:** Encrypted records are cached in IndexedDB with a local sync queue so you can draft, edit, and delete offline without losing work.
- **Opt-in recommendations:** Keyword extraction (Stanford CoreNLP) and media suggestions (Spotify + TMDb) run only when you explicitly request them—never as a background job.

![SentimentScribe Home view listing decrypted diary entries](docs/images/home.png)

---

## Features

| Capability | When it helps | What you get |
| --- | --- | --- |
| **Client-side E2EE (`AES-GCM`)** | You want cloud sync without trusting the server with diary text. | Passphrase derives an in-memory key via `PBKDF2-SHA256`; titles and bodies are encrypted before sync and cleared on lock or tab close. |
| **Offline-first IndexedDB sync** | Writing on a flight, commute, or flaky connection. | Edits and deletes queue locally (`Sync pending`) with dirty/tombstone tracking so server refreshes never clobber offline work. |
| **On-demand keyword analysis** | Surfacing recurring themes without a forced mood-tracker form. | Click **Show Keywords** on any entry to extract key phrases via Stanford CoreNLP only when you ask. |
| **Spotify & TMDb recommendations** | Turning a short reflection into a fitting soundtrack or film. | Ranked song and movie cards matched to extracted themes, with paginated **Load more** browsing (up to 5 pages). |
| **Stateless JWT auth** | Keeping account sessions lightweight and scoped per user. | Short-lived bearer tokens (`HS256`) authenticate `/api/**` calls independently of your local encryption passphrase. |

### Offline Sync Indicator

![Offline indicator showing a pending local sync item](docs/images/home-offline.png)

### Diary Editor & On-Demand Keywords

![Diary Entry editor with extracted keyword chips and entry metadata](docs/images/diary-entry.png)

### Spotify & TMDb Recommendations

![Spotify song recommendations matched to a diary entry](docs/images/recommendations-1.png)

![TMDb movie recommendations matched to a diary entry](docs/images/recommendations-2.png)

---

## Getting Started

### Use the Live App

Open **[https://sentimentscribe.cloud](https://sentimentscribe.cloud)**:

1. **Create an account** or sign in.
2. **Unlock your diary** with your encryption passphrase (derives your local `AES-GCM` key in memory).
3. **Write and save entries** (title up to 30 characters; body 100–5,000 characters)—saved locally to IndexedDB and synced automatically when online.
4. **Extract keywords or fetch recommendations** on demand whenever you want thematic tags or Spotify/TMDb matches.

![Sign in screen](docs/images/sign-in.png)

### Run Locally

#### Prerequisites

- **Java 21** and **Maven 3.9+** (backend uses Spring Boot `3.5.9`)
- **Node.js 20+** and **npm** (frontend uses React 19 + Vite 7)
- **PostgreSQL 15+** (or Docker to run Postgres locally)
- Optional for recommendations: **Spotify Web API** credentials (`SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`) and a **TMDb API key** (`TMDB_API_KEY`)

#### 1. Start PostgreSQL

Start a local database matching the default `postgres` profile (`sentiment_scribe`, user `diary`, password `diary`):

```bash
docker run --name sentimentscribe-pg \
  -e POSTGRES_DB=sentiment_scribe \
  -e POSTGRES_USER=diary \
  -e POSTGRES_PASSWORD=diary \
  -p 5432:5432 \
  -d postgres:15
```

Flyway migrations ([`V1__init.sql`](backend/src/main/resources/db/migration/V1__init.sql)) run automatically when the backend starts.

#### 2. Run the Backend (`http://localhost:8080`)

```bash
cd backend
mvn spring-boot:run
```

#### 3. Run the Frontend (`http://localhost:3000`)

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000`. The frontend defaults `VITE_API_BASE_URL` to `http://localhost:8080`, and the backend's default CORS allowlist permits `http://localhost:3000` and `http://127.0.0.1:3000`.

#### Verification & Build Commands

```bash
# Frontend: typecheck, unit tests (Vitest), lint, and production bundle
cd frontend
npm run test:run
npm run lint
npm run build

# Backend: compile and run tests (integration tests use Testcontainers + Docker)
cd backend
mvn test
```

<details>
<summary>Environment variables & configuration reference</summary>

| Variable | Default (dev) | Purpose |
| --- | --- | --- |
| `SPRING_PROFILES_ACTIVE` | `postgres` | Active Spring profile (`application-postgres.yml`). |
| `POSTGRES_URL` | `jdbc:postgresql://localhost:5432/sentiment_scribe` | PostgreSQL JDBC connection URL. |
| `POSTGRES_USER` | `diary` | Database username. |
| `POSTGRES_PASSWORD` | `diary` | Database password. |
| `SENTIMENTSCRIBE_JWT_SECRET` | dev placeholder | HS256 JWT signing secret (must override in production). |
| `SENTIMENTSCRIBE_JWT_ISSUER` | `sentimentscribe` | JWT issuer claim. |
| `SENTIMENTSCRIBE_JWT_TTL_SECONDS` | `3600` | Access token lifetime in seconds. |
| `SENTIMENTSCRIBE_CORS_ORIGINS` | *(empty)* | Comma-separated CORS origin allowlist (overrides single-origin defaults). |
| `SPOTIFY_CLIENT_ID` / `SPOTIFY_CLIENT_SECRET` | *(empty)* | Required for Spotify song recommendations. |
| `TMDB_API_KEY` | *(empty)* | Required for TMDb movie recommendations. |
| `VITE_API_BASE_URL` | `http://localhost:8080` | Build-time API base URL for the Vite SPA. |

</details>

---

## How It Works

When you save an entry, the browser encrypts the title and body into a versioned `AES-GCM` envelope (`titleCiphertext`, `titleIv`, `bodyCiphertext`, `bodyIv`, `algo`, `version`), writes it to IndexedDB immediately, and enqueues an upsert in the offline sync queue. When online, the sync engine replays queued ciphertext to the Spring Boot API, which persists it in PostgreSQL without ever seeing plaintext.

When you explicitly click **Show Keywords** or **Get Media Recommendations**, the selected entry text is sent over HTTPS to `/api/analysis` or `/api/recommendations`, where Stanford CoreNLP extracts key phrases and queries Spotify and TMDb.

```mermaid
flowchart LR
    User["User in Browser"] --> Crypto["Web Crypto (PBKDF2 + AES-GCM)"]
    Crypto --> IDB["IndexedDB Cache & Sync Queue"]
    IDB -->|"Ciphertext only (HTTPS + JWT)"| API["Spring Boot REST API"]
    API --> PG["PostgreSQL (ciphertext + IVs)"]
    User -.->|"Opt-in action only"| NLP["CoreNLP Keyword Extraction"]
    NLP --> Media["Spotify & TMDb APIs"]
    Media --> User
```

### Repository Structure

- `frontend/src/pages/` & `frontend/src/components/` — React + TypeScript SPA views (`LoginPage`, `RegisterPage`, `UnlockPage`, `HomeMenuPage`, `DiaryEntryPage`, `RecommendationPage`) and shared UI (`OfflineIndicator`, `EntriesTable`, `SongsTable`, `MoviesTable`).
- `frontend/src/crypto/` — Passphrase key derivation (`kdf.ts`), `AES-GCM` primitives (`aesGcm.ts`), and versioned entry envelopes (`envelope.ts`, `diaryCrypto.ts`).
- `frontend/src/offline/` — IndexedDB repositories (`db.ts`, `entriesRepo.ts`, `syncQueueRepo.ts`) and queue replay engine (`syncEngine.ts`).
- `frontend/src/api/` — Typed fetch wrapper (`http.ts`) attaching JWT bearer tokens and handling `401` session resets.
- `backend/src/main/java/com/sentimentscribe/` — Clean Architecture layers:
  - `domain/` — Core entities and value objects.
  - `usecase/` — Framework-agnostic interactors and port interfaces.
  - `web/` — Spring REST controllers (`AuthController`, `EntriesController`, `AnalysisController`, `RecommendationsController`, `HealthController`) and DTOs.
  - `persistence/postgres/` — JPA entities, repositories, and Postgres adapters.
- `deploy/ec2/` — Production Docker Compose stack (`Postgres 15`, Spring Boot container, `Caddy` TLS reverse proxy) and AWS SSM environment rendering scripts.

<details>
<summary>Production deployment architecture (AWS S3 + CloudFront + EC2)</summary>

- **Frontend:** Built with `npm run build` (`VITE_API_BASE_URL` baked at build time) into `frontend/dist/` and served statically from **AWS S3** behind **CloudFront**.
- **Backend:** Multi-stage Docker image ([`backend/Dockerfile`](backend/Dockerfile), Eclipse Temurin 21 JRE) deployed on **AWS EC2** via [`deploy/ec2/docker-compose.prod.yml`](deploy/ec2/docker-compose.prod.yml) behind **Caddy** for automatic HTTPS termination.
- **Secrets & config:** Database credentials, JWT secret, Spotify/TMDb keys, and CORS allowlists are stored in **AWS SSM Parameter Store** and rendered onto the host via [`deploy/ec2/render-env-from-ssm.sh`](deploy/ec2/render-env-from-ssm.sh).

</details>

---

## Privacy Model

- **Key derivation & lifecycle:** Per-user PBKDF2 salt and iteration parameters are stored in `users` (`e2ee_kdf`, `e2ee_salt`, `e2ee_iterations`). The derived `CryptoKey` lives in browser memory only and is discarded when you click **Lock** or close the tab.
- **Ciphertext-only persistence:** `diary_entries` stores encrypted title/body fields, IVs, and envelope version metadata—never plaintext.
- **Conflict-safe offline queue:** Local IndexedDB records track dirty updates and soft-delete tombstones so refreshes do not overwrite offline edits; queue retries halt on the first failure and surface pending work in the UI.
- **Explicit analysis boundary:** NLP keyword extraction and third-party media lookups are strictly opt-in; plaintext is transmitted only for the specific entry you choose to analyze.

---

## License & Credits

- **License:** No root `LICENSE` file is currently included in this repository (and `frontend/package.json` is marked `"private": true`; `backend/pom.xml` declares no license block). All rights remain with the repository author unless a license is added.
- **APIs & libraries:** Powered by [Spring Boot](https://spring.io/projects/spring-boot), [React](https://react.dev/), [Vite](https://vitejs.dev/), [PostgreSQL](https://www.postgresql.org/), [Stanford CoreNLP](https://stanfordnlp.github.io/CoreNLP/), [Spotify Web API](https://developer.spotify.com/documentation/web-api), [TMDb API](https://developer.themoviedb.org/docs), [Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API), and [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API).
