# Architecture

Frontend component structure, state management, routing, and UI patterns.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     React SPA (Vite)                            │
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │
│  │  Pages   │  │Components│  │  Hooks   │  │ Redux Store   │  │
│  │          │  │          │  │          │  │               │  │
│  │ Dashboard│  │ Editor   │  │ useAuth  │  │ 7 API slices  │  │
│  │ Login    │  │ Layout   │  │ useGami. │  │ authSlice     │  │
│  │ Signup   │  │ Drawers  │  │ useSub.  │  │ errorMiddle.  │  │
│  │ Pricing  │  │ Billing  │  │ usePasses│  │               │  │
│  │ Share    │  │ Gamific. │  │ 20+ more │  │               │  │
│  │ About    │  │          │  │          │  │               │  │
│  └──────────┘  └──────────┘  └──────────┘  └───────┬───────┘  │
│                                                     │          │
└─────────────────────────────────────────────────────┼──────────┘
                                                      │
                                              RTK Query (fetch)
                                                      │
                                              ┌───────▼───────┐
                                              │  FastAPI       │
                                              │  Backend       │
                                              │  /api/v1/*     │
                                              └───────┬───────┘
                                                      │
                                              ┌───────┴───────┐
                                              │               │
                                         ┌────▼────┐    ┌─────▼─────┐
                                         │  Groq   │    │  Razorpay  │
                                         │  (LLM)  │    │ (Payments) │
                                         └─────────┘    └───────────┘
```

---

## Component Structure

### Pages (`src/pages/`)

Route-level components that compose the full page layout:

| Page | Route | Description |
|------|-------|-------------|
| `Home.jsx` | `/` | Landing page |
| `DashboardPage.jsx` | `/dashboard` | Main editor with tool panel, text input, output |
| `LoginPage.jsx` | `/login` | Login form |
| `SignupPage.jsx` | `/signup` | Registration form |
| `PricingPage.jsx` | `/pricing` | Plans, passes, credits, checkout |
| `SharePage.jsx` | `/share/:id` | Shared result viewer (public) |
| `AboutPage.jsx` | `/about` | About the platform |

### Editor Components (`src/components/editor/`)

The core text transformation UI:

| Component | Responsibility |
|-----------|---------------|
| `TextForm.jsx` | Main text input textarea with character/word counts |
| `OutputPanel.jsx` | Displays transformation results with copy/export actions |
| `ToolPanel.jsx` | Grid or list of available tools with search and categories |
| `ToolIcon.jsx` | Individual tool button with icon, label, and click handler |
| `BottomPanel.jsx` | Status bar showing stats (word count, char count, reading time) |
| `FormatToolbar.jsx` | Quick-access formatting buttons |
| `FmtConfigBar.jsx` | Configuration options for format tools (tone, language, etc.) |
| `PipelineStrip.jsx` | Visual pipeline showing chained transformations |
| `SmartSuggestions.jsx` | AI-powered contextual tool suggestions |

### Layout Components (`src/components/layout/`)

App-wide shell and navigation:

| Component | Responsibility |
|-----------|---------------|
| `Navbar.jsx` | Top navigation with auth status, theme toggle, user menu |
| `Alert.jsx` | Toast notification system |
| `CommandPalette.jsx` | Keyboard-driven tool search overlay (Ctrl+K) |
| `ErrorBoundary.jsx` | React error boundary for graceful crash recovery |
| `KeyboardShortcuts.jsx` | Keyboard shortcut help modal |
| `OnboardingModal.jsx` | First-time user welcome and tutorial |

### Drawer Components (`src/components/drawers/`)

Slide-out panels for secondary features:

| Component | Responsibility |
|-----------|---------------|
| `DrawerPanel.jsx` | Generic animated drawer container |
| `HistoryDrawer.jsx` | Operation history with search and pagination |
| `TemplatesDrawer.jsx` | Saved text template management |
| `FindReplaceDrawer.jsx` | Find and replace within text |
| `CompareDrawer.jsx` | Side-by-side text diff comparison |
| `GeneratorDrawer.jsx` | Lorem ipsum, password, random text generators |
| `RegexDrawer.jsx` | Live regex tester with match highlighting |

### Billing Components (`src/components/subscription/`)

| Component | Responsibility |
|-----------|---------------|
| `PassPurchaseModal.jsx` | Razorpay checkout modal wrapper for pass/credit purchases |

### Gamification Components (`src/components/gamification/`)

| Component | Responsibility |
|-----------|---------------|
| `AchievementToast.jsx` | Animated achievement unlock notification |

---

## State Management

### Redux Toolkit Store

The application uses a centralized Redux store with the following structure:

```
store/
├── store.js              # configureStore with all reducers and middleware
├── api/                  # RTK Query API slices (7 slices)
│   ├── baseQuery.js      # Shared auth-aware base query with token refresh
│   ├── textApi.js        # Text transformation mutations
│   ├── authApi.js        # Auth queries and mutations
│   ├── userDataApi.js    # User data CRUD
│   ├── subscriptionApi.js # Subscription management
│   ├── passesApi.js      # Pass/credit operations
│   ├── historyApi.js     # History CRUD
│   └── shareApi.js       # Share link operations
├── slices/
│   └── authSlice.js      # Auth state: accessToken, user info, login status
└── middleware/
    └── errorMiddleware.js # Global API error interception
```

### State Domains

| Domain | Storage | Source of Truth |
|--------|---------|----------------|
| Auth tokens | Redux `authSlice` (memory) | Backend JWT |
| API cache | RTK Query cache (memory) | Backend DB |
| Gamification | `useGamification` hook + localStorage | Backend DB (synced) |
| Theme | `useTheme` hook + localStorage | localStorage |
| UI settings | RTK Query cache | Backend DB |

### RTK Query Benefits

- **Automatic caching** -- avoids redundant network requests
- **Cache invalidation** -- tag-based invalidation after mutations
- **Loading/error states** -- built-in `isLoading`, `isError`, `data` for every query
- **Optimistic updates** -- UI updates before server confirms
- **Automatic refetching** -- on window focus, on reconnect

---

## Custom Hooks

The application logic is encapsulated in 20+ custom hooks (`src/hooks/`):

### Core Hooks

| Hook | Purpose |
|------|---------|
| `useAuth` | Login, logout, register, check auth status, get current user |
| `useSubscription` | Check subscription tier, usage limits, credit balance |
| `useTrialLimit` | Track free tier usage, show remaining uses |
| `useGamification` | XP tracking, streak management, achievement checks, quest progress |

### Feature Hooks

| Hook | Purpose |
|------|---------|
| `useAiTools` | Invoke AI-powered tools with loading states |
| `useHistory` | Record operations, fetch history, manage audit trail |
| `useTemplates` | CRUD operations for saved text templates |
| `usePipeline` | Build and execute chained transformation pipelines |
| `usePasses` | Purchase passes/credits, check active passes |
| `useExport` | Export results as PDF, DOCX, TXT, JSON |

### UI Hooks

| Hook | Purpose |
|------|---------|
| `useTheme` | Toggle dark/light theme, persist preference |
| `useAlert` | Show/dismiss toast notifications |
| `useKeyboardShortcuts` | Register and handle keyboard shortcuts |
| `useToolSearch` | Filter and search tool list |
| `useSmartSuggestions` | AI-powered contextual tool recommendations |
| `useResize` | Handle panel resize with drag |

### Utility Hooks

| Hook | Purpose |
|------|---------|
| `useFingerprint` | Browser fingerprinting for visitor tracking |
| `useFindReplace` | Find and replace logic |
| `useTextCompare` | Text diff comparison |
| `useRegexTester` | Regex pattern testing |
| `useFormatter` | Code/text formatting (Prettier) |
| `useGenerators` | Lorem ipsum, password, random text generation |
| `useSpeech` | Text-to-speech synthesis |
| `useWordFrequency` | Word frequency analysis |

---

## Routing

The application uses **React Router v6** with the following route structure:

| Path | Page | Auth Required |
|------|------|---------------|
| `/` | Home (landing) | No |
| `/dashboard` | Main editor | No (enhanced when logged in) |
| `/login` | Login form | No (redirects if logged in) |
| `/signup` | Registration form | No (redirects if logged in) |
| `/pricing` | Plans and checkout | No (checkout requires auth) |
| `/share/:id` | Shared result viewer | No |
| `/about` | About page | No |

The dashboard is accessible without authentication -- visitors can use tools with free tier limits. Authentication unlocks gamification, history, templates, and higher usage limits.

---

## UI/UX Patterns

### Animations (Framer Motion)

The frontend uses **Framer Motion 12** extensively for smooth, polished interactions:

| Animation | Where |
|-----------|-------|
| Page transitions | Route changes (fade/slide) |
| Tool panel | Grid/list view toggle, tool hover effects |
| Drawers | Slide-in/out from edges |
| Achievement toast | Pop-in notification with confetti |
| Command palette | Fade-in overlay |
| Output panel | Result reveal animation |
| Spin wheel | Rotation animation for weekly spin |
| Alerts | Slide-in from top/bottom with auto-dismiss |

### Responsive Design

- Mobile-first layout with responsive breakpoints
- Collapsible tool panel on smaller screens
- Resizable editor/output panels via drag handle (`useResize`)
- Touch-friendly tool buttons and drawers

### Keyboard Accessibility

- **Ctrl+K** -- Open command palette for tool search
- **Configurable shortcuts** -- User-defined keybindings stored in backend
- **Tab navigation** -- Proper focus management across components

---

## Frontend Security

### Token Storage

| Data | Storage | Why |
|------|---------|-----|
| Access token | Redux state (memory only) | Lost on page refresh -- prevents XSS theft |
| Refresh token | httponly cookie (set by backend) | Not accessible to JavaScript |
| Theme preference | localStorage | Non-sensitive |
| Gamification cache | localStorage | Read-only cache, backend is source of truth |

### CORS

The frontend relies on the backend's CORS configuration (`ALLOWED_ORIGINS` env var). In development, the backend allows `http://localhost:3000`. In production, it should be set to the frontend's domain.

All API requests use `credentials: 'include'` to send the httponly refresh token cookie cross-origin.

### Content Security

- Razorpay SDK loaded via `<script>` tag in `index.html` (required for modal checkout)
- No inline scripts in the application code
- User-generated text is rendered as plain text (not HTML) to prevent XSS
- The `strip-html` tool processes input server-side

### Nginx Security Headers (Production)

| Header | Value |
|--------|-------|
| `X-Frame-Options` | SAMEORIGIN |
| `X-Content-Type-Options` | nosniff |
| `X-XSS-Protection` | 1; mode=block |
| `Referrer-Policy` | strict-origin-when-cross-origin |
