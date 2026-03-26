# API Integration

How the frontend consumes the backend API using RTK Query.

---

## RTK Query Setup

The frontend uses **RTK Query** (part of Redux Toolkit) for all API communication. Each API domain has its own API slice, configured in `src/store/api/`.

### Base Query with Reauth

All API slices share a common base query (`src/store/api/baseQuery.js`) that handles:

1. **Base URL injection** -- reads `VITE_API_URL` from environment
2. **Token injection** -- attaches `Authorization: Bearer <token>` header from Redux state
3. **Automatic token refresh** -- on 401 response, refreshes the token via `/api/v1/auth/refresh` and retries the original request
4. **Mutex pattern** -- if multiple requests fail with 401 simultaneously, only one refresh request is made

```js
import { fetchBaseQuery } from '@reduxjs/toolkit/query/react'

const BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:8000'

export function createAuthBaseQuery(extraHeaders) {
  return fetchBaseQuery({
    baseUrl: BASE_URL,
    credentials: 'include',     // sends httponly refresh token cookie
    prepareHeaders: (headers, api) => {
      const token = api.getState().auth.accessToken
      if (token) headers.set('Authorization', `Bearer ${token}`)
      if (extraHeaders) extraHeaders(headers, api)
      return headers
    },
  })
}
```

The `baseQueryWithReauth` wrapper intercepts 401 errors, dispatches a token refresh, and retries:

```js
// On 401 (not an auth endpoint):
// 1. POST /api/v1/auth/refresh (uses httponly cookie)
// 2. If success → dispatch auth/tokenRefreshed, retry original request
// 3. If failure → dispatch auth/logout
```

Auth endpoints (`/auth/refresh`, `/auth/login`, `/auth/register`) are excluded from reauth to prevent infinite loops.

---

## API Slices

### Store Configuration

All API slices are registered in `src/store/store.js`:

```js
import { configureStore } from '@reduxjs/toolkit'
import { textApi } from './api/textApi'
import { authApi } from './api/authApi'
import { userDataApi } from './api/userDataApi'
import { subscriptionApi } from './api/subscriptionApi'
import { passesApi } from './api/passesApi'
import { historyApi } from './api/historyApi'
import { shareApi } from './api/shareApi'
import authReducer from './slices/authSlice'
import { errorMiddleware } from './middleware/errorMiddleware'

export const store = configureStore({
  reducer: {
    [textApi.reducerPath]: textApi.reducer,
    [authApi.reducerPath]: authApi.reducer,
    [userDataApi.reducerPath]: userDataApi.reducer,
    [subscriptionApi.reducerPath]: subscriptionApi.reducer,
    [passesApi.reducerPath]: passesApi.reducer,
    [historyApi.reducerPath]: historyApi.reducer,
    [shareApi.reducerPath]: shareApi.reducer,
    auth: authReducer,
  },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware()
      .concat(textApi.middleware)
      .concat(authApi.middleware)
      .concat(userDataApi.middleware)
      .concat(subscriptionApi.middleware)
      .concat(passesApi.middleware)
      .concat(historyApi.middleware)
      .concat(shareApi.middleware)
      .concat(errorMiddleware),
})
```

### API Slice Overview

| File | RTK Query Slice | Endpoints |
|------|-----------------|-----------|
| `textApi.js` | `textApi` | `POST /api/v1/text/{operation}` -- all 40+ text transformations and 20+ AI tools |
| `authApi.js` | `authApi` | Register, login, refresh, logout, get current user (`/api/v1/auth/*`) |
| `userDataApi.js` | `userDataApi` | Preferences, gamification state, templates, UI settings, favorites, tool stats, pipelines (`/api/v1/user/*`) |
| `subscriptionApi.js` | `subscriptionApi` | Subscription status, checkout, verify, cancel (`/api/v1/subscription/*`) |
| `passesApi.js` | `passesApi` | Pass catalog, active passes, order, verify, credit orders, spin, referrals (`/api/v1/passes/*`) |
| `historyApi.js` | `historyApi` | List, create, delete, stats for operation history (`/api/v1/history/*`) |
| `shareApi.js` | `shareApi` | Create and fetch shareable result links (`/api/v1/share/*`) |

---

## API Endpoint Groups

### Text Transformations

**Base path:** `POST /api/v1/text/{operation}`

**Request:** `{ "text": "..." }` (1-50,000 characters)

**Response:** `{ "original": "...", "result": "...", "operation": "..." }`

**Auth:** Optional (enables usage tracking and gamification)

Operations include:

| Category | Operations |
|----------|-----------|
| Case | `uppercase`, `lowercase`, `titlecase`, `sentencecase`, `inversecase`, `upper-camel-case`, `lower-camel-case`, `snake-case`, `kebab-case` |
| Whitespace | `remove-extra-spaces`, `remove-all-spaces`, `remove-line-breaks`, `strip-html`, `remove-accents`, `toggle-smart-quotes` |
| Lines | `reverse`, `sort-lines-asc`, `sort-lines-desc`, `remove-duplicate-lines`, `reverse-lines`, `number-lines`, `rot13` |
| Encoding | `base64-encode`, `base64-decode`, `url-encode`, `url-decode`, `hex-encode`, `hex-decode`, `morse-encode`, `morse-decode`, `json-escape`, `json-unescape`, `html-escape`, `html-unescape` |
| Developer | `format-json`, `json-to-yaml`, `csv-to-json`, `json-to-csv` |

### AI Tools

Same endpoint pattern but with optional extra parameters:

| Endpoint | Extra Params |
|----------|-------------|
| `translate` | `target_language` (default: "English") |
| `transliterate` | `target_language` (default: "English") |
| `change-tone` | `tone`: `formal`, `casual`, `friendly` |
| `change-format` | `format`: `paragraph`, `bullets`, `paragraph-bullets`, `numbered`, `qna`, `table`, `tldr`, `headings` |

All other AI tools (`fix-grammar`, `paraphrase`, `summarize`, `eli5`, `proofread`, etc.) use the standard `{ "text": "..." }` request body.

### Authentication

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/auth/register` | POST | No | Create account, returns `access_token`, sets `refresh_token` cookie |
| `/auth/login` | POST | No | Login, returns `access_token`, sets `refresh_token` cookie |
| `/auth/refresh` | POST | No (cookie) | Exchange refresh token cookie for new access token |
| `/auth/logout` | POST | Yes | Clear refresh token cookie |
| `/auth/me` | GET | Yes | Get current user profile |

### User Data

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/user/preferences` | GET/PUT | Theme, persona, theme skin |
| `/user/gamification` | GET/PUT | XP, streaks, achievements, quests |
| `/user/templates` | GET/POST/PUT/DELETE | Saved text snippets |
| `/user/ui-settings` | GET/PUT | Tool view mode, keybindings, panel sizes |
| `/user/favorites` | GET/POST/DELETE | Favorite tools |
| `/user/tool-stats` | GET | Per-tool usage statistics |
| `/user/pipelines` | GET/POST/PUT/DELETE | Saved transformation pipelines |

### Billing

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/subscription/status` | GET | Current tier, usage counts, credit balance |
| `/subscription/checkout` | POST | Create Razorpay order for Pro subscription |
| `/subscription/verify` | POST | Verify payment and activate Pro |
| `/subscription/cancel` | POST | Cancel Pro subscription |
| `/passes/catalog` | GET | Available passes and credit packs with regional pricing |
| `/passes/active` | GET | User's active passes and credits |
| `/passes/order` | POST | Create Razorpay order for pass purchase |
| `/passes/credit-order` | POST | Create Razorpay order for credit pack |
| `/passes/verify` | POST | Verify payment and grant pass/credits |
| `/passes/spin` | POST | Weekly spin wheel |
| `/passes/referral-code` | GET | Get/generate referral code |
| `/passes/claim-referral` | POST | Claim referral reward |

---

## Authentication Flow

### JWT Token Handling

```
1. User logs in → POST /auth/login
2. Backend returns { access_token } in response body
3. Backend sets refresh_token as httponly cookie (secure, samesite)
4. Frontend stores access_token in Redux state (authSlice)
5. All subsequent requests include Authorization: Bearer <access_token>
6. On 401 → baseQueryWithReauth triggers:
   a. POST /auth/refresh (sends httponly cookie automatically)
   b. New access_token stored in Redux
   c. Original request retried with new token
7. If refresh fails → user logged out, redirected to login
```

### Token Lifecycle

| Token | Storage | Lifetime | Refresh |
|-------|---------|----------|---------|
| Access token | Redux state (memory) | 15 minutes | Auto-refresh on 401 |
| Refresh token | httponly cookie | 7 days | Set on login/register |

### Key Security Decisions

- Access token is **never** stored in localStorage (XSS protection)
- Refresh token is httponly cookie (not accessible to JavaScript)
- `credentials: 'include'` on all fetch requests to send cookies cross-origin
- Auth endpoints excluded from reauth to prevent infinite refresh loops

---

## Error Handling Patterns

### Global Error Middleware

The `errorMiddleware` (`src/store/middleware/errorMiddleware.js`) intercepts all rejected RTK Query actions globally, enabling centralized error handling (e.g., showing toast notifications).

### Error Response Format

The backend returns errors in a consistent format:

```json
{
  "detail": "Error message"
}
```

### HTTP Status Codes

| Code | Frontend Handling |
|------|-------------------|
| 200/201/204 | Success -- update UI accordingly |
| 400 | Validation error -- show detail message to user |
| 401 | Unauthorized -- trigger token refresh (automatic) |
| 403 | Forbidden -- show upgrade prompt (free tier limit reached) |
| 404 | Not found -- show appropriate empty state |
| 410 | Gone -- shared link expired |
| 429 | Rate limited -- show "too many requests" message |
| 500 | Server error -- show generic error message |
| 502 | Payment provider error -- show payment retry option |
| 503 | Service unavailable -- payments not configured |

### Rate Limiting Awareness

The frontend should be aware of these backend rate limits:

| Scope | Limit | Frontend Behavior |
|-------|-------|-------------------|
| AI endpoints | 25 requests/min per IP | Show rate limit message on 429 |
| Free tier tools | 3 uses/tool/day | Track via `/subscription/status`, show upgrade prompt |
| Pro tier | Unlimited | No restrictions |
| Pass holders | Per pass definition | Track via `/passes/active` |

The `useTrialLimit` hook tracks free tier usage locally and displays remaining uses. The `useSubscription` hook fetches the authoritative usage data from the backend.
