# TradePilot Frontend

**AI-Powered Commodity Trading Intelligence & Risk Platform**

The TradePilot frontend is a web application built with React, TypeScript, and Vite. It is designed to provide a professional interface for commodity market monitoring, portfolio management, trading operations, risk analytics, and AI-assisted decision support.

> **Project Status:** Frontend foundation initialized. Application dashboard and business modules are under active development.

---

## 1. Overview

TradePilot aims to provide a unified interface for commodity trading intelligence and risk management.

The frontend will allow users to:

- Monitor commodity market prices and market movements.
- View portfolio positions, valuation, and profit and loss (P&L).
- Analyze commodity, regional, and counterparty exposure.
- Monitor risk limits and scenario analysis.
- Review trade activity and operational information.
- Interact with an AI assistant for business-oriented queries.
- View anomaly alerts and analytical insights.

The application will initially use clearly labelled simulated data while backend services and data integrations are developed.

## 2. Technology Stack

### Core Framework

| Technology         | Purpose                                         |
| ------------------ | ----------------------------------------------- |
| React 19           | Component-based user interface                  |
| TypeScript 6       | Static typing and maintainable application code |
| Vite 8             | Development server and production build         |
| React Router DOM 7 | Client-side routing                             |

### Styling and UI

| Technology     | Purpose                        |
| -------------- | ------------------------------ |
| Tailwind CSS 4 | Utility-first styling          |
| Lucide React   | Consistent interface icons     |
| Recharts       | Charts and data visualizations |

### Data and State Management

| Technology     | Purpose                                               |
| -------------- | ----------------------------------------------------- |
| Axios          | HTTP communication with backend APIs                  |
| TanStack Query | Server-state management, caching, and synchronization |

### Forms and Validation

| Technology          | Purpose                                                    |
| ------------------- | ---------------------------------------------------------- |
| React Hook Form     | Form state management                                      |
| Zod                 | Runtime schema validation                                  |
| @hookform/resolvers | Integration between React Hook Form and validation schemas |

### Code Quality and Testing

| Technology            | Purpose                          |
| --------------------- | -------------------------------- |
| ESLint 10             | Static code analysis             |
| typescript-eslint     | TypeScript linting               |
| Prettier              | Consistent code formatting       |
| Vitest                | Unit and component testing       |
| React Testing Library | Component behavior testing       |
| User Event            | User interaction testing         |
| jsdom                 | Browser-like testing environment |

### Development Workflow

| Technology  | Purpose                                                                |
| ----------- | ---------------------------------------------------------------------- |
| Git         | Version control                                                        |
| GitHub      | Source code hosting                                                    |
| Husky       | Git hooks (configured dependency; hooks to be implemented)             |
| lint-staged | Staged-file checks (configured dependency; workflow to be implemented) |

## 3. Project Structure

The frontend will follow a feature-oriented architecture. This keeps business functionality separated and makes the application easier to extend.

Planned structure:

```text
frontend/
│
├── public/
│
├── src/
│   ├── app/
│   │   ├── config/
│   │   ├── providers/
│   │   └── router/
│   │
│   ├── components/
│   │   ├── ui/
│   │   └── shared/
│   │
│   ├── features/
│   │   ├── dashboard/
│   │   ├── market-data/
│   │   ├── portfolio/
│   │   ├── risk/
│   │   ├── trade-management/
│   │   └── ai-assistant/
│   │
│   ├── layouts/
│   │
│   ├── hooks/
│   │
│   ├── lib/
│   │
│   ├── services/
│   │
│   ├── types/
│   │
│   ├── utils/
│   │
│   ├── test/
│   │
│   ├── App.tsx
│   ├── App.css
│   ├── index.css
│   └── main.tsx
│
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
└── vite.config.ts
```

This is the target organization, not a claim that every directory or feature has already been implemented.

### Architecture Principles

- **Feature-oriented organization:** Keep components, hooks, types, and business logic close to their respective features.
- **Reusable components:** Build shared UI components instead of duplicating interface logic.
- **Separation of concerns:** Keep API communication, presentation, and business logic separate.
- **Type safety:** Use TypeScript types and interfaces for application data.
- **Maintainability:** Prefer small, focused components and predictable data flows.
- **Testability:** Design components and utilities so their behavior can be tested independently.

## 4. Application Modules

The following modules are planned.

| Module               | Responsibility                                    |
| -------------------- | ------------------------------------------------- |
| Overview Dashboard   | Portfolio KPIs, market summaries, and alerts      |
| Market Intelligence  | Commodity prices, trends, and market data         |
| Portfolio Management | Positions, valuations, and P&L                    |
| Risk Analytics       | Exposure, risk limits, and scenario analysis      |
| Trade Management     | Trade records and transaction workflows           |
| AI Assistant         | Natural-language queries and AI-assisted analysis |
| Settings             | User preferences and application configuration    |

## 5. Backend Integration

The frontend is intended to communicate with backend APIs through a centralized API layer.

Planned integration approach:

- Axios for HTTP requests.
- TanStack Query for fetching, caching, and synchronizing server data.
- Shared TypeScript types for API request and response contracts.
- Centralized API configuration and error handling.
- Environment variables for backend URLs and environment-specific configuration.
- Authentication and authorization integration when the backend is available.

The planned backend stack includes Python, FastAPI, Pydantic, PostgreSQL, and supporting analytical services.

The frontend will not independently calculate authoritative financial risk figures. Financial calculations and risk metrics will be supplied by deterministic backend services.

## 6. Development Setup

### Prerequisites

Install the following:

- Node.js 22 or compatible supported version.
- npm.
- Git.
- Visual Studio Code or another TypeScript-compatible editor.

Verify the installation:

```bash
node --version
npm --version
git --version
```

### Clone the Repository

```bash
git clone https://github.com/upadhyayvibhu/tradepilot-platform.git
cd tradepilot-platform/frontend
```

### Install Dependencies

```bash
npm install
```

### Start Development Server

```bash
npm run dev
```

Vite will display the local development URL in the terminal, typically:

```text
http://localhost:5173
```

## 7. Available Commands

Run these commands from the `frontend` directory.

| Command                | Description                               |
| ---------------------- | ----------------------------------------- |
| `npm run dev`          | Start the development server              |
| `npm run build`        | Type-check and generate production build  |
| `npm run preview`      | Preview the production build locally      |
| `npm run typecheck`    | Run TypeScript project checks             |
| `npm run lint`         | Run ESLint                                |
| `npm run lint:fix`     | Automatically fix supported lint issues   |
| `npm run format`       | Format project files with Prettier        |
| `npm run format:check` | Verify formatting without modifying files |
| `npm test`             | Start Vitest in watch mode                |
| `npm run test:run`     | Execute tests once                        |

### Recommended Verification

Before committing changes, run:

```bash
npm run format:check
npm run typecheck
npm run lint
npm run test:run
npm run build
```

All checks should pass before a change is merged.

## 8. Environment Configuration

Environment-specific configuration will be managed through Vite environment variables.

Example future configuration:

```env
VITE_API_BASE_URL=http://localhost:8000/api
```

Create a local `.env` file when API integration is implemented.

**Security rules:**

- Never commit `.env` files.
- Never place API keys, private credentials, or secrets in frontend environment variables.
- Variables prefixed with `VITE_` are exposed to client-side code.
- Sensitive API credentials must remain on the backend.
- Use `.env.example` to document required configuration without including real secrets.

## 9. Testing Strategy

Testing will be introduced at multiple levels.

### Unit Tests

Test independent utilities, data formatting, validation schemas, and reusable logic.

### Component Tests

Test rendered components, user interactions, loading states, empty states, and error states.

### Integration Tests

Test interactions between features, API layers, and application components using controlled test data.

### Financial Display Validation

Pay particular attention to:

- Currency formatting.
- Decimal precision.
- Positive and negative P&L presentation.
- Percentage calculations.
- Missing and invalid data.
- Date and timezone handling.
- Risk threshold indicators.

Financial calculations must be validated against backend results and known test cases.

## 10. Git Workflow

The repository uses a branch-based development workflow.

| Branch      | Purpose                            |
| ----------- | ---------------------------------- |
| `main`      | Stable integration branch          |
| `develop`   | Active development and integration |
| `feature/*` | Individual feature development     |

### Feature Development

Create a feature branch from `develop`:

```bash
git switch develop
git pull origin develop
git switch -c feature/dashboard
```

After implementation and verification:

```bash
git add .
git commit -m "feat(dashboard): implement dashboard layout"
git push -u origin feature/dashboard
```

Open a pull request targeting `develop`.

After review and successful checks, merge into `develop`. Merge tested and stable development changes into `main` through the agreed release workflow.

### Commit Message Convention

Use conventional commit prefixes:

| Prefix     | Usage                   |
| ---------- | ----------------------- |
| `feat`     | New functionality       |
| `fix`      | Bug fixes               |
| `chore`    | Tooling and maintenance |
| `refactor` | Code restructuring      |
| `test`     | Tests                   |
| `docs`     | Documentation           |
| `style`    | Formatting and styling  |

Examples:

```text
feat(market-data): add commodity price chart
feat(portfolio): implement portfolio summary
fix(risk): correct exposure display formatting
test(dashboard): add KPI component tests
chore(frontend): update development dependencies
```

## 11. Implementation Roadmap

### Phase 1 — Frontend Foundation

- [x] Initialize React and TypeScript with Vite.
- [x] Configure Tailwind CSS.
- [x] Configure ESLint and Prettier.
- [x] Configure Vitest and React Testing Library.
- [x] Add TypeScript project checks.
- [x] Verify production build.
- [ ] Configure Git hooks and lint-staged.
- [ ] Add CI workflow through GitHub Actions.

### Phase 2 — Application Shell

- [ ] Create responsive application layout.
- [ ] Implement sidebar navigation.
- [ ] Implement top navigation bar.
- [ ] Configure application routes.
- [ ] Establish reusable UI components.
- [ ] Implement consistent theme and design tokens.

### Phase 3 — Dashboard

- [ ] Portfolio overview cards.
- [ ] Daily and cumulative P&L.
- [ ] Gross and net exposure.
- [ ] Commodity market watchlist.
- [ ] Market price charts.
- [ ] Risk alerts and activity summaries.

### Phase 4 — Business Modules

- [ ] Market Intelligence.
- [ ] Portfolio Management.
- [ ] Risk Analytics.
- [ ] Trade Management.
- [ ] Operations Visibility.

### Phase 5 — AI Assistant

- [ ] AI assistant interface.
- [ ] Conversation history.
- [ ] Structured analytical responses.
- [ ] Tool execution status and evidence display.
- [ ] Error handling and response feedback.

### Phase 6 — Backend Integration and Deployment

- [ ] Connect FastAPI services.
- [ ] Integrate authentication.
- [ ] Integrate real or historical market data.
- [ ] Implement API error and loading states.
- [ ] Add end-to-end testing.
- [ ] Configure CI/CD.
- [ ] Deploy the frontend.

## 12. Engineering Standards

The following standards guide frontend development:

1. Use TypeScript instead of untyped JavaScript for application code.
2. Avoid `any`; prefer explicit types and safe narrowing.
3. Keep components focused and reusable.
4. Avoid unnecessary global state.
5. Use TanStack Query for server-state management.
6. Validate external API data at appropriate boundaries.
7. Handle loading, empty, error, and success states.
8. Keep secrets and sensitive business logic out of the browser.
9. Write meaningful tests for important business-facing behavior.
10. Run all quality checks before merging.
11. Do not present simulated market or portfolio figures as real data.
12. Keep financial calculations deterministic and traceable.

## 13. Current Project Status

The initial frontend development environment has been configured and committed.

**Current baseline:**

- React and TypeScript application initialized.
- Tailwind CSS configured.
- Routing, API, data-fetching, forms, charts, and validation dependencies installed.
- ESLint and Prettier configured.
- Vitest and Testing Library configured.
- TypeScript checks, linting, formatting, tests, and production build verified.

The application dashboard, business modules, backend integration, and AI assistant remain planned implementation work.

## 14. Disclaimer

TradePilot is an educational and portfolio software engineering project. It is not a live brokerage platform, financial advisory service, or production trading system.

Any simulated market data, portfolio values, risk metrics, and analytical outputs must be identified as simulated or illustrative.

---

## Author

**Vibhuti Upadhyay**

- GitHub: [@upadhyayvibhu](https://github.com/upadhyayvibhu)
- LinkedIn: [upadhyay-upadhyay-dev](https://www.linkedin.com/in/upadhyay-upadhyay-dev/)

**Repository:** [tradepilot-platform](https://github.com/upadhyayvibhu/tradepilot-platform)
