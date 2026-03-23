# CLAUDE.md — Bytebot Codebase Guide

This document helps AI assistants (Claude and others) understand the Bytebot codebase, its architecture, conventions, and development workflows.

---

## Project Overview

**Bytebot** is an open-source AI Desktop Agent platform. It provides a virtualized Ubuntu desktop environment that AI models (Claude, GPT, Gemini) can autonomously control to complete real-world computing tasks. Users interact via a web UI to assign tasks; the AI agent executes them by controlling the desktop (mouse, keyboard, screenshots).

---

## Repository Structure

```
bytebot/
├── packages/
│   ├── shared/             # @bytebot/shared — shared TypeScript types and utilities
│   ├── bytebot-agent/      # Main NestJS orchestrator service (port 9991)
│   ├── bytebot-agent-cc/   # Alternative agent using Claude Code SDK
│   ├── bytebotd/           # Desktop daemon — runs inside Ubuntu container (port 9990)
│   ├── bytebot-ui/         # Next.js web interface (port 9992)
│   └── bytebot-llm-proxy/  # LiteLLM-based proxy for multi-model routing
├── docker/                 # Docker Compose files for all deployment variants
├── helm/                   # Kubernetes Helm chart
├── docs/                   # MDX documentation (API reference, guides, concepts)
├── static/                 # Static assets
└── .github/workflows/      # CI/CD pipelines (build per package, multi-arch)
```

---

## Technology Stack

| Layer | Technology |
|-------|------------|
| Agent backend | TypeScript, NestJS 11, Prisma 6, Socket.IO 4 |
| AI providers | Anthropic SDK (`@anthropic-ai/sdk`), OpenAI SDK, Google GenAI |
| Desktop control | nut-js (fork 4.2), uiohook-napi 1.5 (mouse/keyboard via NAPI) |
| Frontend | React 19, Next.js 15, Tailwind CSS 4, react-vnc 3.1 |
| Database | PostgreSQL 16 with Prisma ORM |
| Desktop OS | Ubuntu 22.04, XFCE, x11vnc, noVNC/websockify |
| Build tooling | TypeScript 5.7, SWC compiler, ESLint 9, Prettier 3.4 |
| Testing | Jest 29, ts-jest |
| Deployment | Docker (multi-arch amd64/arm64), Kubernetes/Helm |

---

## Package Details

### `packages/shared`
- Exports common TypeScript types, enums, and interfaces used across services
- Must be built before any other package: `cd packages/shared && npm run build`
- Published as `@bytebot/shared` and referenced via `file:` protocol in sibling packages

### `packages/bytebot-agent`
- NestJS application, the core orchestrator
- Manages tasks, AI model interactions, and desktop action dispatching
- Uses Prisma with PostgreSQL; run migrations on startup
- Key modules: `tasks`, `agent`, `messages`, `summaries`, `files`, `computer-use`
- Communicates with `bytebotd` over HTTP for computer actions
- Emits real-time events via Socket.IO

**Key files:**
- `src/tasks/tasks.service.ts` — task lifecycle management
- `src/agent/` — AI provider abstraction (Anthropic, OpenAI, Gemini)
- `prisma/schema.prisma` — database schema
- `src/computer-use/` — proxies desktop control commands to bytebotd

### `packages/bytebot-agent-cc`
- Alternative agent implementation using the Claude Code SDK (`@anthropic-ai/claude-code`)
- Simpler architecture, intended for Claude-native workflows
- Same environment variables as bytebot-agent

### `packages/bytebotd`
- Runs inside the Ubuntu desktop Docker container
- Exposes HTTP API at port 9990 for computer-use actions (screenshot, click, type, scroll, etc.)
- Uses nut-js for mouse/keyboard control; requires native build
- Endpoints: `POST /computer-use`, `GET /websockify` (VNC proxy)

### `packages/bytebot-ui`
- Next.js 15 app with React 19
- Proxies API calls to bytebot-agent (9991) and VNC to bytebot-desktop (9990)
- Custom Express server (`server.mjs`) handles `/api/*` and `/websockify` proxying
- Main pages: task list, task detail, embedded VNC desktop view

### `packages/bytebot-llm-proxy`
- LiteLLM-based proxy for routing requests to multiple LLM providers
- Set `BYTEBOT_LLM_PROXY_URL` in the agent to use it

---

## Database Schema (Prisma)

Located at `packages/bytebot-agent/prisma/schema.prisma`.

```
Task         — id, description, type, status, priority, control, model (JSON), timestamps
Message      — id, role (USER|ASSISTANT), content (JSON — Anthropic content blocks), taskId
Summary      — id, content, taskId, parentSummaryId (hierarchical summaries)
File         — id, name, type (MIME), size, data (base64), taskId
```

**Enums:**
- `TaskType`: `IMMEDIATE | SCHEDULED`
- `TaskStatus`: `PENDING | RUNNING | NEEDS_HELP | NEEDS_REVIEW | COMPLETED | CANCELLED | FAILED`
- `TaskPriority`: `LOW | MEDIUM | HIGH | URGENT`
- `Role`: `USER | ASSISTANT`

---

## API Endpoints

### Agent API (port 9991)

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/tasks` | Create a new task |
| `GET` | `/tasks` | List tasks (supports pagination) |
| `GET` | `/tasks/models` | List available AI models |
| `GET` | `/tasks/:id` | Get task by ID |
| `GET` | `/tasks/:id/messages` | Get messages (paginated) |
| `POST` | `/tasks/:id/messages` | Add a message (guide or resume) |
| `GET` | `/tasks/:id/messages/raw` | Raw message content |
| `GET` | `/tasks/:id/messages/processed` | Processed message content |
| `DELETE` | `/tasks/:id` | Delete task |
| `POST` | `/tasks/:id/takeover` | Switch control to user |
| `POST` | `/tasks/:id/resume` | Return control to AI agent |
| `POST` | `/tasks/:id/cancel` | Cancel running task |

### Desktop API (port 9990)

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/computer-use` | Execute a computer action |
| `GET` | `/websockify` | VNC WebSocket proxy |

---

## Environment Variables

### `bytebot-agent` / `bytebot-agent-cc`
```
DATABASE_URL                  # PostgreSQL connection string
ANTHROPIC_API_KEY             # Required for Claude models
OPENAI_API_KEY                # Optional, for GPT models
GEMINI_API_KEY                # Optional, for Gemini models
BYTEBOT_DESKTOP_BASE_URL      # Default: http://localhost:9990
BYTEBOT_LLM_PROXY_URL         # Optional LiteLLM proxy URL
BYTEBOT_ANALYTICS_ENDPOINT    # Optional analytics
PORT                          # Default: 9991
NODE_ENV                      # development | production
```

### `bytebot-ui`
```
BYTEBOT_AGENT_BASE_URL        # Default: http://localhost:9991
BYTEBOT_DESKTOP_VNC_URL       # Default: ws://localhost:9990/websockify
NEXT_PUBLIC_API_URL           # Public-facing API URL
PORT                          # Default: 9992
HOSTNAME                      # Default: localhost
NODE_ENV                      # development | production
```

---

## Development Workflows

### Prerequisites
- Node.js 20+
- PostgreSQL 16 (or use Docker)
- For bytebotd: Linux with X11 (or run in Docker)

### Build Order
Always build `shared` before other packages:
```bash
cd packages/shared && npm run build
```

### Running Services Locally
```bash
# Each in a separate terminal:
cd packages/bytebot-agent && npm run start:dev
cd packages/bytebotd && npm run start:dev      # Requires Linux/X11
cd packages/bytebot-ui && npm run dev
```

### Docker Compose (Recommended)
```bash
cp docker/.env.example docker/.env
# Add API keys to docker/.env

# Standard stack
docker compose -f docker/docker-compose.yml up -d

# Development (with hot reload volumes)
docker compose -f docker/docker-compose.development.yml up -d

# With LLM proxy
docker compose -f docker/docker-compose.proxy.yml up -d

# Claude Code variant
docker compose -f docker/docker-compose-claude-code.yml up -d
```

Access points:
- UI: `http://localhost:9992`
- Agent API: `http://localhost:9991`
- Desktop / VNC: `http://localhost:9990`

### Kubernetes/Helm
```bash
helm install bytebot ./helm \
  --set agent.env.ANTHROPIC_API_KEY=sk-ant-...
```

### Database Migrations
```bash
cd packages/bytebot-agent
npx prisma migrate dev       # Dev (creates migration files)
npx prisma migrate deploy    # Production (applies pending migrations)
npx prisma generate          # Regenerate Prisma client after schema changes
```

### Testing
```bash
npm test                     # Single run
npm run test:watch           # Watch mode
npm run test:cov             # With coverage report
npm run test:e2e             # End-to-end tests
```

### Linting & Formatting
```bash
npm run lint                 # ESLint with auto-fix
npm run format               # Prettier formatting
```

---

## Code Conventions

### NestJS Patterns (bytebot-agent)
- **Modules**: Feature-based (`TasksModule`, `AgentModule`, `MessagesModule`)
- **Services**: Business logic in `*.service.ts`, injected via `@Injectable()`
- **Controllers**: HTTP endpoints in `*.controller.ts`
- **DTOs**: Input validation in `*.dto.ts` using `class-validator`
- **Gateways**: WebSocket handlers in `*.gateway.ts` using Socket.IO
- **Error handling**: Throw `HttpException` with `HttpStatus` codes

### File & Class Naming
- Files: `camelCase.service.ts`, `camelCase.controller.ts`, `camelCase.dto.ts`
- Classes: `PascalCase` (e.g., `TasksService`, `CreateTaskDto`)
- Enums/Types: `PascalCase` (e.g., `TaskStatus`, `ComputerAction`)
- Database models: `PascalCase` singular (e.g., `Task`, `Message`)

### TypeScript
- Strict mode enabled in all packages
- Avoid `any` — use proper types or generics
- Message content is typed as Anthropic content block format (`Json` in Prisma, typed in shared)

### Shared Types
- Add common types/enums to `packages/shared/src/` and export from the package index
- Rebuild shared after changes: `cd packages/shared && npm run build`

---

## CI/CD

GitHub Actions workflows in `.github/workflows/`:
- `build-agent.yaml` — triggers on changes to `packages/bytebot-agent/**`
- `build-desktop.yaml` — triggers on changes to `packages/bytebotd/**`
- `build-ui.yaml` — triggers on changes to `packages/bytebot-ui/**`

All workflows build multi-architecture Docker images (`linux/amd64`, `linux/arm64`) and push to `ghcr.io`.

---

## Key Architectural Notes

1. **AI Provider Abstraction**: `bytebot-agent` wraps Anthropic, OpenAI, and Gemini behind a common `BytebotAgentService` interface. The model used is stored as JSON in the `Task` record.

2. **Computer Control Flow**: UI → Agent API (`/computer-use`) → bytebotd HTTP API → nut-js → X11 desktop.

3. **Task Lifecycle**: Tasks move through `PENDING → RUNNING → (NEEDS_HELP | NEEDS_REVIEW | COMPLETED | CANCELLED | FAILED)`. The `control` field tracks whether the AI or human has the keyboard/mouse.

4. **Message Storage**: Messages store Anthropic content block format in a JSON column, enabling multi-modal (text + images/screenshots) conversation history.

5. **VNC Streaming**: The desktop container runs x11vnc + websockify; the UI uses react-vnc to render the desktop in a browser canvas in real-time.

6. **Summaries**: Long task histories are compressed into `Summary` records (hierarchical) to manage context window limits when interacting with LLMs.

7. **Shared Memory**: Desktop container uses `shm_size: "2g"` for X11 display buffer requirements.
