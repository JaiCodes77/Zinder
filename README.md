# Zinder

Zinder is a web app for developers to meet, match on stack and interests, and collaborate on project-help requests. The UI is a React app. The API is four FastAPI processes: a gateway plus profile, matcher, and chat services. Each service has its own SQLite file. Login sessions live in Redis.

## Architecture

The browser talks only to the API gateway. The gateway checks the `sessionId` cookie, then proxies to the service that owns the data. Calls from the gateway to a service send `X-Internal-Secret`. Calls made for a signed-in user also send `X-User-Id`. The services reject a user id that arrives without that secret.

```
Browser (Vite)  --cookie-->  API gateway :8080  --Redis session store
                                 |  X-Internal-Secret, X-User-Id
                                 +--> Profile :8081   data/profile.db
                                 +--> Matcher :8082   data/matcher.db
                                 +--> Chat    :8083   data/chat.db
```

| Process | Port | Owns |
| --- | --- | --- |
| API gateway (`backend/app`) | 8080 | Auth cookies, CORS, proxying |
| Profile (`backend/profile_service`) | 8081 | Users, profiles, project-help requests |
| Matcher (`backend/matcher_service`) | 8082 | Browse ranking, swipes, matches |
| Chat (`backend/chat_service`) | 8083 | Message history and match WebSockets |

On login the gateway stores a JSON session at `session:{id}` in Redis for 24 hours and sets an HTTP-only `sessionId` cookie. If Redis is unreachable, that gateway process keeps the session in memory instead. Memory sessions do not survive a restart and are not shared across processes.

A mutual like creates a match. The matcher then registers the two participants with the chat service. Undo of a swipe is refused once that match has messages.

The profile service creates its database on startup and seeds demo developers (`*@zinder.internal`). Their password is `password123` (`SEED_PASSWORD` in `backend/profile_service/seed.py`). `SEED_AUTO_LIKE` defaults to off; when set, those seed accounts like the viewer back.

## Run locally

Requirements: Python 3.10+, Node.js, and Redis if you want sessions to outlive the gateway process.

```bash
# Backend
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env

# One process per terminal, all from backend/
uvicorn profile_service.main:app --reload --port 8081
uvicorn matcher_service.main:app --reload --port 8082
uvicorn chat_service.main:app --reload --port 8083
uvicorn app.main:app --reload --port 8080
```

Redis, if you want durable sessions:

```bash
redis-server
```

```bash
# Frontend — http://localhost:5173
cd frontend
npm install
cp .env.example .env
npm run dev
```

`frontend/.env.example` points the UI at `http://127.0.0.1:8080/api/v1`. Open the app at `http://127.0.0.1:5173` so the session cookie is sent. If you open Vite on `localhost` instead, set `VITE_API_BASE` to `http://localhost:8080/api/v1`. Both origins are in the gateway CORS list.

SQLite files are created under `backend/data/` and are gitignored.

### Tests

```bash
cd backend && python3 -m pytest tests/ -v
cd frontend && npm test
```

`tests/test_live_gateway_smoke.py` calls a running gateway and is skipped unless `LIVE_GATEWAY=1`.

## API

Clients use the gateway at `/api/v1`. Register and login are public. Every other route requires the `sessionId` cookie.

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/auth/register` | `{ email, password, name }` → `201 { id, email, name }` |
| POST | `/auth/login` | `{ email, password }` → `200 { id, email, name }` and `Set-Cookie` |
| POST | `/auth/logout` | Deletes the session. `204` |
| GET | `/auth/me` | Current user `{ id, email, name }` |
| GET | `/matcher/browse` | Ranked profiles. Query: `cursor`, `limit` (1–50), `sort` (`best`, `newest`, `nearby`), `tags` |
| POST | `/matcher/swipe` | `{ swiped_id, action }` where action is `LIKE`, `PASS`, or `SUPERLIKE` |
| DELETE | `/matcher/swipe/last` | Undo the latest swipe, unless the match already has chat activity |
| GET | `/matcher/matches` | Matches for the current user |
| GET | `/profiles/me` | Own profile, including email |
| GET | `/profiles/{user_id}` | Another user's profile. The nested email is an empty string when it is not you |
| POST | `/profiles` | Update age, bio, image, interests, looking_for, radius, lat/lng |
| GET | `/projects` | Project-help requests |
| POST | `/projects` | `{ title, description, tech_stack }` |
| GET | `/projects/{id}` | One request, including interested users and comments |
| PATCH | `/projects/{id}` | Owner edits title, description, or tech stack while status is `pending` |
| PATCH | `/projects/{id}/status` | `{ status, helper_user_id? }`. Status moves `pending` → `accepted` → `in_progress` → `completed`. The owner can `cancelled` a request that is not already completed or cancelled |
| POST | `/projects/{id}/interested` | `{ note? }` |
| DELETE | `/projects/{id}/interested` | Withdraw interest. `204` |
| GET | `/projects/{id}/comments` | Comments |
| POST | `/projects/{id}/comments` | `{ body }` |
| GET | `/chat/conversations/{match_id}/messages` | History. Query: `before`, `limit` (1–100) |
| POST | `/chat/conversations/{match_id}/messages` | `{ text }` |
| POST | `/chat/conversations/{match_id}/read` | `{ up_to_message_id }`. `204` |
| WebSocket | `/chat/ws` | Session cookie required. Client sends `{ "type": "subscribe", "match_id": N }` or `{ "type": "typing", "match_id": N, "is_typing": true }`. Server events include `subscribed`, `message`, `read`, `presence`, and `typing` |

Interactive docs for the gateway are at `http://127.0.0.1:8080/docs` while it is running. The profile, matcher, and chat processes expose the same paths plus a few `/internal/` routes used only by the other services. Those internal routes are not a browser API.
