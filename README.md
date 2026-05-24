Antigravity Monorepo Architecture
Tech Stack
Frontend: ReactJS + TailwindCSS + Vite
Backend: Node.js + Express
Database: PostgreSQL / MySQL
ORM: Prisma
Cache: Redis
Validation: Zod
State Management: Zustand
Server State Management: TanStack Query
Monorepo Tooling: Turborepo + PNPM Workspaces
API Style: REST

Recommended Monorepo Structure
antigravity/
│
├── apps/
│   │
│   ├── web/                                 # React Frontend
│   │   ├── public/
│   │   │
│   │   └── src/
│   │       │
│   │       ├── app/
│   │       │   ├── routes/
│   │       │   ├── layouts/
│   │       │   ├── providers/
│   │       │   ├── store/
│   │       │   └── query/
│   │       │
│   │       ├── features/                    # Feature-driven architecture
│   │       │   │
│   │       │   ├── auth/
│   │       │   │   ├── api/
│   │       │   │   ├── components/
│   │       │   │   ├── hooks/
│   │       │   │   ├── pages/
│   │       │   │   ├── schemas/
│   │       │   │   ├── store/
│   │       │   │   ├── types/
│   │       │   │   └── utils/
│   │       │   │
│   │       │   ├── users/
│   │       │   ├── sponsors/
│   │       │   ├── dashboard/
│   │       │   ├── analytics/
│   │       │   └── events/
│   │       │
│   │       ├── shared/
│   │       │   ├── components/
│   │       │   ├── hooks/
│   │       │   ├── lib/
│   │       │   ├── constants/
│   │       │   ├── helpers/
│   │       │   ├── types/
│   │       │   └── schemas/
│   │       │
│   │       ├── styles/
│   │       ├── assets/
│   │       └── main.tsx
│   │
│   └── api/                                 # Express Backend
│       └── src/
│           │
│           ├── config/
│           │   ├── db/
│           │   ├── redis/
│           │   ├── env/
│           │   └── logger/
│           │
│           ├── core/
│           │   ├── middleware/
│           │   ├── errors/
│           │   ├── responses/
│           │   ├── validators/
│           │   └── security/
│           │
│           ├── modules/
│           │   │
│           │   ├── auth/
│           │   │   ├── auth.controller.ts
│           │   │   ├── auth.service.ts
│           │   │   ├── auth.repository.ts
│           │   │   ├── auth.routes.ts
│           │   │   ├── auth.validation.ts
│           │   │   ├── auth.cache.ts
│           │   │   ├── auth.utils.ts
│           │   │   └── auth.constants.ts
│           │   │
│           │   ├── users/
│           │   ├── sponsors/
│           │   ├── analytics/
│           │   ├── notifications/
│           │   └── events/
│           │
│           ├── prisma/
│           │   ├── schema.prisma
│           │   ├── migrations/
│           │   └── seeders/
│           │
│           ├── integrations/
│           │   ├── mail/
│           │   ├── payments/
│           │   ├── storage/
│           │   └── queues/
│           │
│           ├── utils/
│           ├── app.ts
│           └── server.ts
│
├── packages/
│   │
│   ├── ui/                                  # Shared UI Components
│   ├── shared-types/
│   ├── api-client/
│   ├── constants/
│   ├── utils/
│   ├── zod-schemas/
│   ├── eslint-config/
│   └── ts-config/
│
├── infra/
│   ├── docker/
│   ├── nginx/
│   ├── kubernetes/
│   └── terraform/
│
├── scripts/
│
├── .github/
│   └── workflows/
│
├── turbo.json
├── pnpm-workspace.yaml
├── docker-compose.yml
├── package.json
├── .env
└── README.md


Frontend Architecture
Feature-oriented frontend architecture:
features/
  auth/
  users/
  events/
  sponsors/

Each feature owns:
components
API logic
Zustand stores
hooks
schemas
business utilities

State Management Strategy
Zustand
Use Zustand for:
UI state
modal state
auth state
filters
local app state
Example:
store/
  auth.store.ts
  ui.store.ts
  theme.store.ts


Server State Strategy
TanStack Query
Use TanStack Query for:
API caching
background refetching
optimistic updates
pagination
infinite scrolling
server synchronization
Recommended structure:
features/
  users/
    api/
    hooks/

Example:
useUsersQuery.ts
useCreateUserMutation.ts


Validation Strategy
Zod
Use Zod for:
request validation
form validation
DTO validation
API response typing
Recommended:
schemas/
  auth.schema.ts
  user.schema.ts

Shared reusable schemas:
packages/
  zod-schemas/


Backend Module Structure
Example:
modules/
  sponsors/
    sponsor.controller.ts
    sponsor.service.ts
    sponsor.repository.ts
    sponsor.routes.ts
    sponsor.validation.ts
    sponsor.cache.ts

Responsibilities:
controller → request/response
service → business logic
repository → Prisma queries
validation → Zod schemas
cache → Redis logic
utils → helper functions

Prisma Architecture
Recommended Prisma structure:
prisma/
  schema.prisma
  migrations/
  seeders/

Never place Prisma queries directly inside controllers.
Use repository layer:
controller
  ↓
service
  ↓
repository
  ↓
Prisma


Redis Usage Strategy
Use Redis for:
- authentication sessions
- API response caching
- rate limiting
- analytics aggregation
- queues
- websocket scaling
- temporary tokens

Recommended structure:
config/redis/
cache/
queues/


API Flow
Recommended request lifecycle:
Route
  ↓
Middleware
  ↓
Zod Validation
  ↓
Controller
  ↓
Service
  ↓
Repository
  ↓
Prisma / Redis


Shared Packages
packages/
  ui/
  api-client/
  zod-schemas/
  shared-types/

Benefits:
reusable DTOs
reusable validation
shared typings
reusable UI system

TailwindCSS Structure
styles/
  globals.css
  themes/
  tokens/

Recommended:
TailwindCSS v4
CSS variables
design token system
reusable utilities

Recommended Tooling
Monorepo
Turborepo
PNPM Workspaces
Frontend
React 19
Vite
Zustand
TanStack Query
Zod
React Hook Form
Backend
Node.js 22+
Express
Prisma
Redis

Enterprise-Level Best Practices
Do
Keep modules isolated
Use the repository pattern
Use Prisma repositories
Cache heavy APIs in Redis
Use Zod everywhere
Separate UI state from server state
Use a feature-driven frontend
Keep TanStack Query logic inside hooks
Avoid
business logic in controllers
massive shared folders
direct Prisma calls in routes
global state for server data
duplicated validation schemas
fat utility folders

Ideal For
SaaS products
Event platforms
Enterprise dashboards
Multi-tenant systems
High-scale applications
Product engineering teams

