# Smart credit cabinet for entrepreneurs

A prototype of a digital credit pipeline for small business. The client sees a cash flow forecast, gets an offer, submits an application and follows the decision. A bank employee works with the same application: checks the data, requests documents, makes the decision and passes large amounts to a risk manager.

The project was made for the case "Smart credit cabinet for entrepreneurs" at the Alfa Hack 2026 hackathon (Alfa-Bank), online stage 19-26.10.2026. The team did not pass to the final. All people, companies, transactions and documents in the demo are fictional.

My part is the frontend: React 19, TypeScript, Vite, React Router, TanStack Query, the Alfa-Bank UI kit `@alfalab/core-components` and recharts for charts. The backend, scoring and mocks were written by other team members.

## What you can check

- the client path from the need for money to signing and a simulated disbursement;
- automatic decision, manual review, counteroffer and refusal;
- explanation of the amount and rate without showing internal scores to the client;
- upload of a 1C statement from another bank and recalculation of the limit;
- work of an accountant under a power of attorney (MChD), an underwriter, a risk manager and a rules administrator;
- cash gap forecast, seasonal schedule, chat, notifications and documents;
- rule versions and a run of changes on synthetic clients before publishing.

The main demo scenario is the coffee shop of sole proprietor Ivanov, login `p3b`.

## Tech stack

- Frontend: React 19, TypeScript, Vite, TanStack Query, `@alfalab/core-components`, recharts, Playwright for browser tests.
- Backend: FastAPI, PostgreSQL 16, Alembic, an outbox worker, Python 3.12.
- Mocks of external systems: Alfa, FNS (tax service), credit bureau, EGRUL (company register), MChD, including failure simulation.
- Optional: an OpenAI-compatible LLM (Qwen through Ollama in the demo).
- Run: Docker Compose, nginx serves the frontend.

## Getting started

### Requirements

| What | Requirement |
| --- | --- |
| Docker | Docker Desktop or Docker Engine with Compose v2 |
| Memory | At least 8 GB, 12 GB recommended |
| GPU | Not needed |
| Free ports | `8080`, `8000`, `8100` |
| Internet | Needed on the first build to download images and dependencies |

On macOS use a path with Latin characters. In some versions of Docker Desktop BuildKit fails if the full path contains Cyrillic. An ordinary folder after cloning the repository works.

```bash
git clone https://github.com/spasster/AlfaHack2026.git
cd AlfaHack2026
docker compose up --build
```

The first build takes a few minutes. When the services are up:

| Service | Address |
| --- | --- |
| Client and bank cabinet | http://localhost:8080 |
| API and Swagger | http://localhost:8000/docs |
| Mocks of external systems | http://localhost:8100/docs |

### API materials

- interactive Swagger of the running stand: http://localhost:8000/docs;
- static schema: [docs/openapi.json](docs/openapi.json);
- Postman collection: [docs/postman/Smart_Credit_Cabinet.postman_collection.json](docs/postman/Smart_Credit_Cabinet.postman_collection.json).

Import the collection into Postman and run the requests inside the chosen scenario from top to bottom. The `baseUrl` variable is already set to `http://localhost:8000`. Tokens, business IDs, offers, applications and approvals are saved automatically. For a full run start with a clean database. In the statement upload request choose the local file `data/statements/p3b_other_bank_1c.txt`.

If the API changed, rebuild the materials from the repository root:

```bash
python tools/export_api_materials.py
```

Stop the project:

```bash
docker compose down
```

To delete demo applications and start with a clean database use the "Reset demo stand" button at the bottom of the login screen (`POST /api/v1/demo/reset`). It deletes applications, decisions, chats, documents, the log, sandbox clients and new rule versions. Demo accounts stay. The same with recreating the database:

```bash
docker compose down -v
docker compose up --build
```

## Walkthrough of the main scenario

After a clean start the whole path takes about five minutes.

1. Open http://localhost:8080 and click **"Start with the main scenario"**.
2. On the main page look at the forecast: on 12 November the coffee shop lacks money for regular payments.
3. Choose the goal **"Close the cash gap"**, amount `340 000 RUB` and term `12 months`.
4. Give consent to query the credit bureau and FNS and click **"Calculate offer"**.
5. The cabinet offers an overdraft with a limit of `270 000 RUB` and explains what limits the amount.
6. Upload the file `data/statements/p3b_other_bank_1c.txt`. After the turnover in the other bank is counted, the limit becomes `360 000 RUB`.
7. Choose the amount `360 000 RUB`, create and send the application. The automatic pipeline moves it to the status **"Approved"**.
8. Enter the code `0000` and sign the contract.
9. After the simulated disbursement the status **"Money on the account"**, the contract and the section **"My loan"** appear.

At the bottom left there is the **"Demo cabinets"** switch. Through it you can open the cabinet of the underwriter, risk manager or rules administrator. At the right there is the **"Demo scenario"** panel with hints for the current step.

### Other scenarios

| Login | What it shows |
| --- | --- |
| `p1a` | Automatic approval of a working capital loan |
| `p1b` | Counteroffer and refinancing of a loan from another bank |
| `p2a` | Returning client with a good history in Alfa |
| `p2b` | Manual review, document request and chat |
| `p3a_acc` -> `p3a` | The accountant prepares the application, the director sends and signs it |
| `p3a` -> `uw1` -> `risk1` | Amount above 5 million RUB and a second approval |
| `p_stop` | Refusal because of a current overdue debt, with an explanation of next actions |
| `admin1` | Rules editor and versions, "was / became" comparison |

The password for all demo accounts is `demo`. The signing code is `0000`.

The login screen also has a sandbox: you can set turnover, credit load and history of your own synthetic client. The decision is calculated by the same engine as for the ready profiles.

## Architecture

```mermaid
flowchart LR
  U[Client or bank employee] --> N[React SPA / nginx]
  N --> A[FastAPI]
  A <--> D[(PostgreSQL 16)]
  W[Outbox worker] <--> D
  W --> M[Local mocks<br/>Alfa · FNS · Credit bureau · EGRUL · MChD]
  A --> E[Calculation services]
  W --> E
  W -. optional .-> L[OpenAI-compatible LLM]
```

| Component | Purpose |
| --- | --- |
| `frontend/` | React interface of the client and the bank, routes, requests and browser tests |
| `backend/app/api/` | Authorization, offers, applications, documents, chat, bank and rules |
| `backend/app/services/` | Scoring, forecast, 1C statement, explanations and external integrations |
| `backend/app/worker.py` | Background processing of events from the `outbox` table |
| `mocks/` | Local answers of Alfa, FNS, credit bureau, register and MChD, including failure simulation |
| `data/` | Rules, synthetic personas, calculation reference and demo statement |

The main API publishes OpenAPI and Swagger at `/docs`. Detailed component description: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). Data model and ER diagram: [docs/DATA_MODEL.md](docs/DATA_MODEL.md). Application statuses: [docs/STATES.md](docs/STATES.md). Decision rules: [docs/DECISION_RULES.md](docs/DECISION_RULES.md). Assumptions: [docs/ASSUMPTIONS.md](docs/ASSUMPTIONS.md).

### How the decision is made

Scoring and the credit decision are separate. A deterministic engine reads the active version of `rules.yaml` and calculates risk, limit, rate and the next route. Rules are stored in the database, and every decision contains the number of the version used.

The LLM does not take part in the calculation. If connected, it only words a text from ready facts. On an error, a timeout or foreign numbers in the output the system uses a template.

## Configuration

For the standard demo you do not need to create `.env`: Compose has local defaults.

| Variable | Default | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | PostgreSQL from Docker Compose | Connection to the main database |
| `JWT_SECRET` | `local-demo-secret-change-me` | Signature of demo tokens. Replace the value for an external stand |
| `DEMO_SIGN_CODE` | `0000` | Code of the simulated signing |
| `DEMO_TODAY` | `2026-10-22` | Fixed date for a reproducible forecast |
| `LLM_BASE_URL` | empty | Address of the optional OpenAI-compatible API |
| `LLM_API_KEY` | empty | Key of the optional LLM API |
| `LLM_MODEL` | empty | Model name |

An example of settings is in [.env.example](.env.example).

### Optional local model

Without an LLM all main functions work on templates. For a demo with the open Qwen model through Ollama you need about 5 GB of extra space:

```bash
LLM_BASE_URL=http://ollama:11434/v1 \
LLM_MODEL=qwen2.5:7b-instruct-q4_K_M \
docker compose --profile llm up --build
```

## Checks

On every push and pull request GitHub Actions runs:

- Ruff and backend tests on PostgreSQL 16;
- comparison of scoring of all personas with `data/reference/expected.json`;
- TypeScript and the production build of the frontend;
- Docker Compose build from scratch;
- Playwright: the `p3b` path to disbursement, underwriter login and the `p_stop` refusal;
- a repeated API start with a data persistence check.

Local browser run with the stand running:

```bash
cd frontend
npm ci
npx playwright install chromium
npm run e2e
```

Backend without Docker:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r backend/requirements.lock
cd backend
ruff check .
python -m pytest -q
```

Load smoke test:

```bash
python tools/loadtest.py --base http://localhost:8080 --users 20 --seconds 60
```

## Demo limitations

- only synthetic data is used;
- external systems are replaced with local mocks;
- money disbursement and SMS are simulated;
- the contract is marked "DEMO" and has no legal force;
- authorization is simplified to test accounts;
- the LLM is optional and does not take credit decisions;
- without deleting the Docker volume previous demo applications persist between runs.

Third-party libraries, containers and the model are listed in [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES).
