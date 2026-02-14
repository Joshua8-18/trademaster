# TradeMaster — Product Plan (India + Global Top Trade Strategies)

## Vision
Build a website that discovers and showcases high-quality trading strategies for India and global markets, then auto-executes selected strategies in **paper trading mode** using a free broker/exchange API.

## Core User Promise
- See the best strategy setups in one place.
- Understand why a trade is taken (transparent entry/exit rules).
- Track simulated (paper) performance before risking real money.

## Target Users
- Beginner and intermediate retail traders.
- Users who want strategy signals without immediate real-money execution.
- India-first users with global market visibility.

## Phase 1 (MVP)

### 1) Strategy Discovery + Ranking
- Strategy catalog with tags:
  - Intraday / swing / positional
  - Equity / index / crypto / forex (as allowed by source)
  - India / global
- Rank strategies by objective metrics:
  - Win rate
  - Profit factor
  - Maximum drawdown
  - Sharpe ratio
  - Number of trades (confidence)

### 2) Paper Trading Engine
- Connect to one free API provider for paper orders.
- Simulate order placement from strategy signals:
  - Market / limit
  - SL/TP support
  - Position sizing rules (fixed %, fixed lot)
- Save lifecycle states:
  - Signal created -> Order placed -> Filled -> Closed

### 3) Dashboard
- Portfolio-level P&L (daily / weekly / monthly).
- Strategy-wise performance comparison.
- Trade history with entry/exit reasons.
- Risk summary (exposure, drawdown, win/loss streak).

### 4) Alerts
- Email/Telegram/web push for:
  - New signal
  - Order filled
  - SL/TP hit
  - Daily summary

## Recommended MVP Architecture
- **Frontend:** Next.js + Tailwind (fast dashboard UI)
- **Backend API:** Node.js (NestJS/Express) or Python (FastAPI)
- **Database:** PostgreSQL
- **Queue/Jobs:** Redis + BullMQ / Celery
- **Market Data + Paper API:** Start with one free provider and abstract provider layer
- **Deployment:** Vercel (frontend) + Render/Railway/Fly (backend)

## Data Model (High Level)
- `users`
- `strategies`
- `strategy_backtests`
- `signals`
- `paper_accounts`
- `paper_orders`
- `paper_positions`
- `daily_metrics`
- `alert_subscriptions`

## Compliance & Safety (Important)
- Clear disclaimer: educational + simulation only (not investment advice).
- Show methodology for rankings to avoid misleading claims.
- Keep audit logs for generated signals and executions.
- Respect API terms and exchange/broker data licensing.

## 6-Week Execution Roadmap

### Week 1: Foundation
- Finalize scope, provider selection, and architecture.
- Set up monorepo, CI, environment templates.

### Week 2: Strategy + Signal Pipeline
- Ingest strategy definitions.
- Implement scoring/ranking service.
- Expose strategy and signal APIs.

### Week 3: Paper Execution
- Build paper broker adapter.
- Implement order/position state machine.
- Add retry + idempotency safeguards.

### Week 4: Dashboard UI
- Strategy list, performance cards, trade journal.
- Portfolio and risk overview.

### Week 5: Alerts + Reporting
- Notification channels.
- Daily and weekly report generation.

### Week 6: Hardening + Beta
- Backtesting validation + QA.
- Load/performance checks.
- Closed beta with feedback loop.

## MVP Success Metrics
- Time from signal generation to paper order execution < 2s (target).
- 99%+ signal-to-order reliability.
- 80%+ beta users return at least 3 times/week.
- Clear strategy transparency scorecard for every signal.

## Next-Step Backlog (Post-MVP)
- User-custom strategy builder.
- Multi-provider execution abstraction.
- Social leaderboard + copy paper trading.
- Real-money execution opt-in (only after legal/compliance readiness).
