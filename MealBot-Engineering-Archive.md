MEALBOT
│
├── 0. Project Origin
│   ├── Problem
│   ├── Start date
│   └── Why it was built
│
├── 1. Engineering Philosophy
│   ├── DCD
│   ├── C/T
│   └── State Reconciliation
│
├── 2. Architecture
│   ├── D1 Home Management
│   ├── D2 Meal Preferences
│   ├── D3 Daily Meal Coordination
│   ├── Runtime
│   ├── Persistence
│   └── Infrastructure
│
├── 3. Coordination Layer
│   ├── N1 Bootstrap
│   ├── N2 Resident Reconciliation
│   ├── N3 Poll Creation/Reconciliation
│   └── N4 Poll Closure/Delivery
│
├── 4. Telegram as External Environment
│   ├── Identity
│   ├── Polls
│   ├── Votes
│   └── Reconciliation
│
├── 5. PostgreSQL
│   ├── Business memory
│   ├── Transport memory
│   ├── Repositories
│   └── Schema
│
├── 6. Production Infrastructure
│   ├── VPS
│   ├── Linux
│   ├── Uvicorn
│   ├── nginx
│   ├── HTTPS
│   └── systemd
│
├── 7. Frontend
│
├── 8. Production Incidents / Bugs
│   ├── What broke
│   ├── Why
│   └── Fix
│
├── 9. Verification
│   ├── Clean-room onboarding
│   ├── Telegram poll
│   ├── Vote
│   ├── Closure
│   ├── MealSummary
│   ├── MealPlan
│   └── Telegram delivery
│
├── 10. Known Limitations
│
└── 11. Future Features
    ├── Meal recommendation
    ├── Cook integration
    ├── WhatsApp
    ├── etc.