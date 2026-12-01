# TaskMaster

TaskMaster is a habit and task tracker. You add one-off, dated or recurring tasks, tick them off each day, and the app turns your completions into a GitHub-style **consistency heatmap**, with streaks and completion rates. An optional **iPhone home-screen widget** (built with [Scriptable](https://scriptable.app)) shows the same heatmap without opening the app.

```
┌──────────────┐  /proxy/*  ┌──────────────────────┐   EF Core   ┌──────────────┐
│  web (Next)  │ ─────────▶ │  api (ASP.NET Core)  │ ──────────▶ │  PostgreSQL  │
│  Vercel      │            │  Render (Docker)     │             │  (Neon)      │
└──────────────┘            └──────────────────────┘             └──────────────┘
                                       ▲
             scriptable widget ────────┘  (calls the API directly)
```

## Repository layout

| Folder | What it is |
| --- | --- |
| `api/` | ASP.NET Core Web API (.NET), clean-architecture style: `TaskMaster.Api` (controllers, startup), `TaskMaster.Application` (services, DTOs, interfaces), `TaskMaster.Domain` (entities, enums), `TaskMaster.Infrastructure` (EF Core `AppDbContext`, repositories, migrations). |
| `web/` | Next.js 16 + React 19 + Tailwind 4 frontend. Pages: `/` (landing), `/login`, `/register`, `/app` (tasks, today, analysis, heatmap). |
| `scriptable/` | `TaskMasterHeatmap.js`, the iOS home-screen widget. |

## Features

- **Tasks:** *One day*, *Specific date* or *Recurring* (daily, weekdays, weekly, monthly, yearly).
- **Daily check-off:** completions are stored per local date, so "done today" is accurate in your own time zone.
- **Heatmap and analytics:** 7, 28 or 90 days of history, completion rate, current and best streak.
- **Accounts:** email and password sign-up. Passwords are hashed with ASP.NET Identity's `PasswordHasher`.
- **Sessions:** short-lived JWT access tokens plus rotating refresh tokens (see [How sign-in works](#how-sign-in-works)).

## Running locally

### Prerequisites
- .NET SDK (the version in `api/*/*.csproj`)
- Node.js 20+
- A PostgreSQL database (a free [Neon](https://neon.tech) project works)

### 1. API

```bash
cd api
# set secrets without committing them
dotnet user-secrets --project TaskMaster.Api set "ConnectionStrings:NeonConnection" "Host=...;Database=...;Username=...;Password=...;SSL Mode=Require"
dotnet user-secrets --project TaskMaster.Api set "Jwt:Key" "<a random string of at least 32 characters>"

# create or upgrade the database schema
dotnet ef database update --project TaskMaster.Infrastructure --startup-project TaskMaster.Api

dotnet run --project TaskMaster.Api --launch-profile http
```

The API listens on `http://localhost:5146`, and Swagger is at `http://localhost:5146/swagger`.

| Setting | Default | Meaning |
| --- | --- | --- |
| `ConnectionStrings:NeonConnection` | (required) | PostgreSQL connection string |
| `Jwt:Key` | (required in production) | HMAC signing key, at least 32 characters |
| `Jwt:Issuer` / `Jwt:Audience` | `TaskMaster` | JWT issuer and audience |
| `Jwt:ExpiryMinutes` | `60` | Access-token lifetime |
| `Jwt:RefreshTokenDays` | `30` | Refresh-token lifetime |
| `Cors:Origins` | `http://localhost:3000` | Allowed browser origins, comma-separated |

On Render, use environment variables with double underscores, for example `Jwt__Key` and `ConnectionStrings__NeonConnection` (see `api/render.yaml`).

### 2. Web

```bash
cd web
npm install
npm run dev
```

Open http://localhost:3000. The browser calls `/proxy/*`, which Next rewrites to `${API_URL}/api/*` (default `http://localhost:5146`), so CORS isn't involved locally.

| Env var | Default | Meaning |
| --- | --- | --- |
| `API_URL` | `http://localhost:5146` | API used by the `/proxy` rewrite (server-side) |
| `NEXT_PUBLIC_API_BASE` | `/proxy` | Base URL the browser calls. Set it to the full API URL (`https://<api>/api`) to skip the proxy; that API must then allow your origin in `Cors:Origins`. |

## API reference

All routes are under `/api`. Routes marked 🔒 need `Authorization: Bearer <accessToken>`.

| Method | Route | Body / query | Returns |
| --- | --- | --- | --- |
| GET | `/health` | | `200` when the API is up (also used to wake Render's free tier) |
| POST | `/auth/register` | `{ email, password, displayName }` | `AuthResponse` |
| POST | `/auth/login` | `{ email, password }` | `AuthResponse` |
| POST | `/auth/refresh` | `{ refreshToken }` | a new `AuthResponse` (the old refresh token is revoked) |
| POST | `/auth/logout` | `{ refreshToken }` | `204`, revokes that refresh token |
| GET 🔒 | `/tasks?date=YYYY-MM-DD` | | active tasks, with `completedOnDate` for that date |
| POST 🔒 | `/tasks` | `{ title, notes?, type, recurrenceType, specificDate? }` | the created task |
| POST 🔒 | `/tasks/{id}/complete` | `{ date: "YYYY-MM-DD" }` | marks the task done for that date |
| DELETE 🔒 | `/tasks/{id}` | | archives the task |
| GET 🔒 | `/metrics/heatmap?from=YYYY-MM-DD&to=YYYY-MM-DD` | | `{ from, to, days: [{ date, expected, completed, rate }] }` |

`AuthResponse`:

```json
{
  "userId": "…", "email": "…", "displayName": "…",
  "accessToken": "<JWT>", "expiresAtUtc": "2026-12-02T10:00:00Z",
  "refreshToken": "<opaque>", "refreshTokenExpiresAtUtc": "2027-01-01T09:00:00Z"
}
```

Enums: `type` is `1` One day, `2` Specific date, `3` Recurring. `recurrenceType` is `0` None, `1` Daily, `2` Weekdays, `3` Weekly, `4` Monthly, `5` Yearly, `6` Custom.

## How sign-in works

1. **Login or register** returns a JWT **access token** (60 minutes) and an opaque **refresh token** (30 days). The API stores only a SHA-256 hash of the refresh token.
2. The web app keeps the session in `localStorage` (`taskmaster.auth`) through `web/src/lib/session.ts`. Only the user's identity lives in React state, so a silent token refresh doesn't re-render the whole app.
3. Before each authenticated call, `web/src/lib/api.ts` checks whether the access token expires within 30 seconds. If it does, it calls `/auth/refresh` first. If a call still returns `401`, it refreshes once and retries.
4. **Rotation:** each refresh token can be used once. Reusing a revoked token is treated as theft, and the API revokes every token for that user. That's why concurrent refreshes are collapsed into a single request, within a tab (one shared promise) and across tabs (the Web Locks API plus re-reading storage).
5. If the refresh token is invalid, expired or revoked, the session is cleared and you're sent to `/login`. If the refresh call fails for a temporary reason (network, server error, Render cold start), the session is **kept** and you see a "try again" error instead of being signed out.
6. **Sign out** clears local storage and calls `/auth/logout` to revoke the refresh token on the server.

> Refresh happens when the app makes a request, not on a timer. You won't see `/auth/refresh` in the Network tab while the app is idle, only on the first API call after the access token is close to expiring. To test, set `Jwt__ExpiryMinutes=1`. The API also accepts expired tokens for 5 more minutes (JWT `ClockSkew` default), so the proactive refresh does most of the work.

## Adding the iPhone widget

The widget lives in `scriptable/TaskMasterHeatmap.js`. It logs in to the API, fetches the heatmap and draws it in a dark, neon-teal style. It supports Small, Medium and Large sizes, and tapping it opens the web app.

### Install

1. Install **Scriptable** from the App Store (free).
2. In Scriptable, tap **+** to create a new script, paste the whole contents of `scriptable/TaskMasterHeatmap.js`, and give it a name such as *TaskMaster*.
3. Edit the `CONFIG` block at the top:

   ```js
   const CONFIG = {
     apiBase: "https://<your-api-host>",   // no trailing slash, no /api
     email: "",                              // your TaskMaster login
     password: "",                           // leave empty to be prompted once (saved to the iOS Keychain)
     days: 49,                               // how much history to show (7 weeks fits Medium)
     title: "Tasks",
     credit: "by <your name>",
   };
   ```

   Replace the email that ships in the file with your own, or clear it.
   Also change `w.url` in `applyChrome()` to your own web app URL if you host one.
4. Tap ▶︎ **Run** once inside Scriptable. If email or password is empty, you'll be asked for them, and they're saved to the Keychain. You should see a preview of the medium widget.
5. Go to the home screen, long-press an empty area, tap **+** (Edit → Add Widget), choose **Scriptable**, then pick a size (**Medium** or **Large** look best) and add it.
6. Long-press the new widget, choose **Edit Widget**, set **Script** to *TaskMaster*, and set **When Interacting** to *Open URL* if you want a tap to open the app.

iOS decides how often widgets refresh (usually every 15–30 minutes).

### Troubleshooting

| Widget shows | Fix |
| --- | --- |
| "API unreachable…" | Render's free tier is waking up. Open `https://<api>/api/health` in Safari, wait for it to load, then run the script again. |
| "Invalid email or password" | Check `CONFIG.email` and `CONFIG.password`, or clear them and run once in the app to be prompted again. |
| "Set CONFIG.email and CONFIG.password…" | Credentials are missing. Run the script once inside Scriptable (prompts only work there, not from the widget). |
| "Unauthorized…" | The token was rejected, for example after `Jwt__Key` changed. Run the script again; it logs in fresh each time. |

### Building your own widget

Any client can do what the widget does, for example an Android KWGT/Tasker widget, a desktop gadget or a terminal script:

1. Optionally call `GET {apiBase}/api/health` to wake the server.
2. Call `POST {apiBase}/api/auth/login` with `{ "email": "…", "password": "…" }`, then read `accessToken`.
3. Call `GET {apiBase}/api/metrics/heatmap?from=YYYY-MM-DD&to=YYYY-MM-DD` with `Authorization: Bearer <accessToken>`.
4. Draw `days[]`. Each entry has `date`, `expected`, `completed` and `rate` (0–1). The Scriptable widget maps rate to 5 colour levels: `0`, `<0.35`, `<0.65`, `<0.9`, `≥0.9`. Days with `expected = 0` use the lowest level.

Long-running clients should keep the `refreshToken` from the login response and call `POST /api/auth/refresh` when the access token expires, instead of logging in again. Store the new refresh token each time, because the old one stops working.

## Deployment

- **API:** Render, Docker (`api/Dockerfile`, `api/render.yaml`). Set `ConnectionStrings__NeonConnection`, `Jwt__Key` and `Cors__Origins`. Apply migrations against the production database with `dotnet ef database update` before deploying schema changes; the API doesn't migrate on startup.
- **Web:** Vercel, with root directory `web/`. Set `API_URL` to the Render URL so the `/proxy` rewrite points at it.
