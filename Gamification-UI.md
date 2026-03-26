# Gamification UI

Frontend implementation of XP, streaks, achievements, daily quests, weekly spin, and referrals.

---

## Overview

The gamification system tracks user engagement through XP, streaks, achievements, quests, and a weekly spin wheel. The frontend manages the UI for all these features and syncs state with the backend.

Key files:
- `src/hooks/useGamification.js` -- Core gamification logic and state management
- `src/components/gamification/AchievementToast.jsx` -- Achievement unlock notification
- `src/store/api/userDataApi.js` -- Gamification API endpoints
- `src/store/api/passesApi.js` -- Spin wheel and referral endpoints

---

## XP and Level Display

### XP Earnings

| Action | XP |
|--------|-----|
| Use any tool | +10 |
| First use of a new tool | +25 (bonus) |
| Complete daily quest | +quest XP (varies) |
| Unlock achievement | +100 |

### Level Thresholds

| Level | XP Required |
|-------|-------------|
| 1 | 0 |
| 2 | 100 |
| 3 | 250 |
| 4 | 500 |
| 5 | 1,000 |

Progressive thresholds continue upward.

### UI Implementation

The `useGamification` hook calculates the current level from total XP and provides:
- Current level number
- XP progress within current level (for progress bar)
- XP needed for next level
- Total XP count

The level and XP progress bar are displayed in the dashboard UI, typically in the navbar or a sidebar widget.

---

## Streak Tracking UI

A streak tracks consecutive days of tool usage.

### Streak Rules

- **Increment:** Use any tool today when your last usage was yesterday
- **Reset:** If you missed yesterday, streak resets to 0
- **Stored as:** `streak_current` (integer) + `streak_last_date` (DATE)

### Streak Rewards

| Streak Days | Reward |
|-------------|--------|
| 3 | 3 credits |
| 7 | Quick Fix pass |
| 14 | Day Single pass |
| 21 | Day Triple pass |
| 30 | Day Five pass |
| 60 | Day All pass |
| 100 | Sprint All pass |

### UI Implementation

The streak display shows:
- Current streak count (number of consecutive days)
- Flame or fire icon that grows with longer streaks
- Next milestone indicator (e.g., "4 more days until Quick Fix pass!")
- Streak reward notification when a milestone is reached

The `useGamification` hook checks streak status on each tool use and updates it in real-time.

---

## Achievement Notifications

### Achievement Categories

**Getting Started:**

| Achievement | Condition | Icon |
|-------------|-----------|------|
| First Step | Use 1 tool | :dart: |
| Getting Warmed Up | 10 operations | :seedling: |

**Milestones:**

| Achievement | Condition | Icon |
|-------------|-----------|------|
| Power User | 100 operations | :muscle: |
| Unstoppable | 500 operations | :rocket: |
| Tool Explorer | Use 10 different tools | |

**Category Mastery:**

| Achievement | Condition |
|-------------|-----------|
| AI Magic | Use 5 AI tools |
| Code Wizard | Use 5 code tools |
| Language Master | Use all language tools |

**Behavioral:**

| Achievement | Condition |
|-------------|-----------|
| Night Owl | Use a tool between 12 AM-5 AM |
| Early Bird | Use a tool between 5-7 AM |
| Streak Hunter | Reach 7+ day streak |

**Social:**

| Achievement | Condition |
|-------------|-----------|
| Sharing Guru | Share a result |
| Referral Machine | Refer 3+ users |

Each achievement grants **+100 XP** when unlocked.

### AchievementToast Component

`src/components/gamification/AchievementToast.jsx` displays an animated notification when the user unlocks a new achievement:

- Animated pop-in using Framer Motion
- Achievement icon and name
- XP bonus indicator (+100 XP)
- Auto-dismisses after a few seconds
- Can show multiple achievements in sequence

The `useGamification` hook checks for newly unlocked achievements after each tool use and triggers the toast.

---

## Daily Quest UI

Each day, a quest is deterministically selected (hash-based, not random) from a pool of 20+ templates.

### Example Quests

- Use any tool 5 times
- Discover 3 new tools
- Use an AI tool
- Share a result

### Quest Display

The daily quest UI shows:
- Quest description and progress (e.g., "Use any tool 5 times: 3/5")
- Progress bar
- Completion status
- Quest reward preview

### Quest Rewards

Weighted random selection on completion:
- 3 credits
- Quick Fix pass
- Tinkerer pass
- Day Single pass

### Quest State

Tracked via the gamification API:
- `daily_quest_id` -- Today's quest identifier
- `daily_quest_date` -- Date quest was assigned
- `daily_quest_completed` -- Whether the quest is complete

The `useGamification` hook checks quest progress during tool usage in real-time.

---

## Weekly Spin Wheel

Once per ISO week, users can spin a wheel for a random reward.

### Spin Rewards

| Reward | Probability |
|--------|-------------|
| 1 credit | 35% |
| 3 credits | 25% |
| Quick Fix pass | 20% |
| Tinkerer pass | 12% |
| Day Single pass | 6% |
| Day All pass | 2% |

### UI Implementation

The spin wheel is accessed from the dashboard and features:
- Visual spinning wheel animation (Framer Motion rotation)
- Colored segments for each reward tier
- Spin button (disabled if already spun this week)
- Result reveal animation showing the reward
- "Come back next week" message after spinning

### API Endpoint

`POST /api/v1/passes/spin` -- returns `{ reward_type, amount, pass_id, pass_name, message }`

Enforcement is at the database level via composite PK `(user_id, iso_year, iso_week)` in the `auth.user_spin_log` table.

---

## localStorage Caching Strategy

### Pre-Authentication

Before the user logs in, gamification data is stored in localStorage as a **read-only cache**:
- Allows displaying cached XP, streaks, and achievements immediately
- Reduces loading time on return visits
- Data is not authoritative -- backend is always the source of truth

### Post-Authentication

After login, the backend becomes the source of truth:
- Gamification state is lazy-loaded from `GET /api/v1/user/gamification` on first auth
- Updates are debounced (500ms) before writing to the backend via `PUT /api/v1/user/gamification`
- localStorage is updated as a cache after each successful backend write

### Sync Flow

```
1. User opens app
2. Load cached gamification data from localStorage (instant display)
3. User logs in
4. Fetch authoritative data from GET /user/gamification
5. Merge/replace localStorage cache with backend data
6. On tool use:
   a. Update local state immediately (optimistic)
   b. Debounce 500ms
   c. PUT /user/gamification to backend
   d. Update localStorage cache
```

### Speed Detection

Timestamps within a 60-second window are tracked for speed-based achievement detection (e.g., rapid consecutive tool uses).

---

## Sync with Backend

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/user/gamification` | Fetch full gamification state |
| PUT | `/api/v1/user/gamification` | Update gamification state |
| POST | `/api/v1/passes/spin` | Spin the weekly wheel |
| GET | `/api/v1/passes/referral-code` | Get/generate referral code |
| POST | `/api/v1/passes/claim-referral` | Claim a referral reward |
| GET | `/api/v1/user/favorites` | List favorite tools |
| POST | `/api/v1/user/favorites/{tool_id}` | Add favorite |
| DELETE | `/api/v1/user/favorites/{tool_id}` | Remove favorite |
| GET | `/api/v1/user/tool-stats` | Lifetime tool usage stats |

### Gamification Data Model (Frontend Perspective)

The frontend works with this data structure (from `GET /user/gamification`):

```json
{
  "xp": 150,
  "streak_current": 3,
  "streak_last_date": "2026-03-25",
  "total_ops": 42,
  "total_chars": 12500,
  "tools_used": { "uppercase": 5, "summarize": 2 },
  "discovered_tools": ["uppercase", "summarize"],
  "achievements": ["first_step", "getting_warmed_up"],
  "favorites": ["uppercase"],
  "saved_pipelines": [],
  "completed_quests": ["quest_1"],
  "daily_quest_id": "use_5_tools",
  "daily_quest_date": "2026-03-26",
  "daily_quest_completed": false
}
```

---

## Referral System

### How It Works

1. User generates a referral code via `GET /api/v1/passes/referral-code`
2. Shares the referral URL with friends
3. New user signs up and claims the code via `POST /api/v1/passes/claim-referral`

### Rewards

| Party | Reward |
|-------|--------|
| Referrer | Day Triple pass + 5 credits |
| New user | 10 credits |

- Atomic transaction -- both rewards granted or neither
- One-time claim per code per user
- Referral code is a 10-character URL-safe base64 string
