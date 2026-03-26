# FixMyText Web Frontend

Welcome to the **FixMyText Web Frontend** wiki -- the React-based client for the FixMyText text transformation and AI writing assistant platform.

---

## What is FixMyText Web Frontend?

This is the single-page application (SPA) that powers the FixMyText user experience. It provides 40+ text transformation tools, 20+ AI-powered writing tools, gamification features, billing and subscription management, operation history, shareable result links, and user profiles. The frontend communicates with the FastAPI backend via RTK Query and displays results with a rich, animated UI.

---

## Tech Stack

| Technology | Role |
|------------|------|
| **React 18** | UI framework |
| **Vite 6** | Build tool and dev server |
| **Redux Toolkit** | Global state management |
| **RTK Query** | API data fetching and caching |
| **React Router v6** | Client-side routing |
| **Framer Motion 12** | Animations and transitions |
| **jsPDF** | PDF export |
| **docx** | Word document export |
| **Prettier** | Code formatting (format JSON tool) |
| **marked** | Markdown rendering |
| **blueimp-md5** | Browser fingerprinting for visitor tracking |

---

## Project Structure

```
fixmytext-web-frontend/
├── src/
│   ├── App.jsx                     # Root component, routing, layout
│   ├── index.jsx                   # React DOM entry point
│   ├── assets/                     # Static assets (images, icons)
│   ├── components/
│   │   ├── About.jsx               # About page content
│   │   ├── editor/                 # Core editor UI
│   │   │   ├── TextForm.jsx        # Main text input area
│   │   │   ├── OutputPanel.jsx     # Transformation result display
│   │   │   ├── ToolPanel.jsx       # Tool selection grid/list
│   │   │   ├── ToolIcon.jsx        # Individual tool button
│   │   │   ├── BottomPanel.jsx     # Stats bar (word count, char count)
│   │   │   ├── FormatToolbar.jsx   # Quick format actions
│   │   │   ├── FmtConfigBar.jsx    # Format configuration options
│   │   │   ├── PipelineStrip.jsx   # Chained transformation pipeline UI
│   │   │   └── SmartSuggestions.jsx # AI-powered tool suggestions
│   │   ├── layout/                 # App shell and navigation
│   │   │   ├── Navbar.jsx          # Top navigation bar
│   │   │   ├── Alert.jsx           # Toast/alert notifications
│   │   │   ├── CommandPalette.jsx  # Keyboard-driven tool search (Ctrl+K)
│   │   │   ├── ErrorBoundary.jsx   # React error boundary
│   │   │   ├── KeyboardShortcuts.jsx # Shortcut help modal
│   │   │   └── OnboardingModal.jsx # First-time user onboarding
│   │   ├── subscription/           # Billing UI
│   │   │   └── PassPurchaseModal.jsx # Razorpay checkout modal wrapper
│   │   ├── gamification/           # Gamification UI
│   │   │   └── AchievementToast.jsx  # Achievement unlock notification
│   │   └── drawers/                # Slide-out panels
│   │       ├── DrawerPanel.jsx     # Generic drawer container
│   │       ├── HistoryDrawer.jsx   # Operation history panel
│   │       ├── TemplatesDrawer.jsx # Saved text templates
│   │       ├── FindReplaceDrawer.jsx # Find and replace
│   │       ├── CompareDrawer.jsx   # Text diff comparison
│   │       ├── GeneratorDrawer.jsx # Text generators (lorem ipsum, passwords)
│   │       └── RegexDrawer.jsx     # Regex tester
│   ├── pages/                      # Route-level components
│   │   ├── Home.jsx                # Landing page
│   │   ├── DashboardPage.jsx       # Main editor/dashboard
│   │   ├── LoginPage.jsx           # Login form
│   │   ├── SignupPage.jsx          # Registration form
│   │   ├── PricingPage.jsx         # Pricing plans and checkout
│   │   ├── SharePage.jsx           # Shared result viewer
│   │   └── AboutPage.jsx           # About page
│   ├── store/                      # Redux store
│   │   ├── store.js                # Store configuration
│   │   ├── api/                    # RTK Query API slices
│   │   │   ├── baseQuery.js        # Auth-aware base query with token refresh
│   │   │   ├── textApi.js          # Text transformation endpoints
│   │   │   ├── authApi.js          # Auth endpoints (register, login, refresh)
│   │   │   ├── userDataApi.js      # User preferences, gamification, templates
│   │   │   ├── subscriptionApi.js  # Pro subscription management
│   │   │   ├── passesApi.js        # Pass/credit purchase and catalog
│   │   │   ├── historyApi.js       # Operation history CRUD
│   │   │   └── shareApi.js         # Shareable result links
│   │   ├── slices/
│   │   │   └── authSlice.js        # Auth state (tokens, user info)
│   │   └── middleware/
│   │       └── errorMiddleware.js  # Global API error handling
│   ├── hooks/                      # Custom React hooks
│   │   ├── useAuth.js              # Authentication logic
│   │   ├── useGamification.js      # XP, streaks, achievements, quests
│   │   ├── useSubscription.js      # Subscription status and tier checks
│   │   ├── usePasses.js            # Pass purchase and management
│   │   ├── useHistory.js           # Operation history tracking
│   │   ├── useTemplates.js         # Saved text template management
│   │   ├── usePipeline.js          # Chained transformation pipelines
│   │   ├── useAiTools.js           # AI tool invocation
│   │   ├── useExport.js            # PDF/DOCX/TXT/JSON export
│   │   ├── useTheme.js             # Dark/light theme toggling
│   │   ├── useAlert.js             # Alert/toast notifications
│   │   ├── useSpeech.js            # Text-to-speech
│   │   ├── useFingerprint.js       # Browser fingerprinting (visitor tracking)
│   │   ├── useToolSearch.js        # Tool search/filter
│   │   ├── useSmartSuggestions.js  # AI-powered tool suggestions
│   │   ├── useKeyboardShortcuts.js # Keyboard shortcut bindings
│   │   ├── useTrialLimit.js        # Free tier usage tracking
│   │   ├── useFindReplace.js       # Find and replace logic
│   │   ├── useTextCompare.js       # Text diff comparison
│   │   ├── useRegexTester.js       # Regex testing logic
│   │   ├── useFormatter.js         # Code/text formatting
│   │   ├── useGenerators.js        # Text generators
│   │   ├── useResize.js            # Panel resize handling
│   │   └── useWordFrequency.js     # Word frequency analysis
│   ├── constants/                  # Static configuration
│   │   ├── index.js                # App-wide constants
│   │   ├── tools.js                # Tool metadata (40+ text, 20+ AI tools)
│   │   └── endpoints.js            # API endpoint paths
│   └── utils/                      # Utility functions
│       ├── razorpay.js             # Razorpay checkout modal helpers
│       ├── formatPrice.js          # Price formatting (INR/USD/GBP/EUR)
│       └── region.js               # Region detection utilities
├── public/                         # Static public assets
├── index.html                      # HTML entry point (includes Razorpay SDK)
├── vite.config.js                  # Vite configuration
├── nginx.conf                      # Production Nginx config (SPA routing)
├── Dockerfile                      # Production multi-stage build
├── Dockerfile.dev                  # Development image
├── docker-compose.yml              # Frontend-only compose
└── package.json                    # Dependencies and scripts
```

---

## Quick Start

### Local Development

```bash
# Clone and install
cd fixmytext-web-frontend
npm install

# Configure environment
cp .env.example .env
# Set VITE_API_URL to your backend URL

# Start dev server (hot reload)
npm run dev
```

The dev server starts at **http://localhost:3000**.

### Docker Development

```bash
docker compose --profile dev up --build
```

### Docker Production

```bash
docker compose --profile prod up --build
```

---

## Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `VITE_API_URL` | **yes** | — | Backend API base URL (e.g., `http://localhost:8000`) |

> **Note:** `VITE_*` environment variables are baked into the build at compile time. Changing them requires a rebuild.

---

## npm Scripts

| Script | Command | Description |
|--------|---------|-------------|
| `dev` | `vite --port 3000` | Start Vite dev server with hot reload |
| `build` | `vite build` | Production build to `dist/` |
| `preview` | `vite preview` | Preview production build locally |

---

## Features Overview

### Text Transformations (40+ tools)
- **Case**: UPPER, lower, Title, Sentence, camelCase, PascalCase, snake_case, kebab-case, Inverse
- **Whitespace & Cleaning**: Remove extra spaces, strip HTML, remove accents, smart quotes
- **Encoding**: Base64, URL, Hex, Morse, JSON escape, HTML escape (encode/decode)
- **Lines**: Sort, reverse, deduplicate, number lines, ROT13
- **Developer**: Format JSON, JSON to YAML, CSV to JSON

### AI-Powered Tools (20+ tools)
Grammar fix, Paraphrase, Summarize, Tone change, Sentiment analysis, SEO titles, Meta descriptions, Blog outlines, Hashtag generation, Tweet shortener, Email rewrite, Translate (14 languages), Transliterate (14 scripts), ELI5, Proofread, Emojify, Detect language, Prompt refactor, Format conversion

### Platform Features
- **Authentication** -- Email/password signup and login with JWT refresh tokens
- **Gamification** -- XP, streaks, achievements, daily quests, weekly spin wheel
- **Billing** -- Free tier (3 uses/tool/day), passes, credits, Pro subscription (Razorpay)
- **History** -- Full operation audit trail with search and filter
- **Share** -- Shareable result links via unique URLs
- **Templates** -- Save and reuse text snippets
- **Pipelines** -- Chain multiple transformations together
- **Export** -- Save results as PDF, DOCX, TXT, or JSON
- **Command Palette** -- Keyboard-driven tool search (Ctrl+K)
- **Keyboard Shortcuts** -- Configurable bindings for power users
- **Text-to-Speech** -- Listen to transformed text
- **Find & Replace** -- Search and replace within text
- **Text Compare** -- Diff two texts side by side
- **Regex Tester** -- Test regular expressions live

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [[API Integration]] | RTK Query setup, API endpoint groups, auth flow, error handling |
| [[Architecture]] | Component structure, state management, routing, UI patterns |
| [[Billing & Payments UI]] | Razorpay modal, checkout flow, subscription management UI |
| [[Deployment]] | Docker setup, Dockerfile, Nginx config, build commands |
| [[Gamification UI]] | XP/level display, streaks, achievements, quests, spin wheel |
| [[Desktop & Multi-Platform Strategy]] | Electron, VS Code extension, browser extension roadmap |
