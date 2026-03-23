# Bytebot - AI Assistant Guide

## Project Overview

Bytebot is an open-source AI desktop agent platform that provides a virtual Linux desktop environment controllable by AI models. It supports multiple AI providers (Claude, OpenAI, Gemini) and enables autonomous task execution through desktop automation.

## Repository Structure

```
bytebot/
├── packages/
│   ├── shared/              # Shared TypeScript types and utilities (@bytebot/shared)
│   ├── bytebot-agent/       # NestJS AI orchestration & task management backend (port 9991)
│   ├── bytebot-agent-cc/    # Variant of bytebot-agent with Claude Code MCP integration
│   ├── bytebot-ui/          # Next.js 15 frontend UI (port 9992)
│   ├── bytebotd/            # NestJS virtual desktop daemon (port 9990)
│   └── bytebot-llm-proxy/   # Optional LiteLLM proxy for 100+ AI providers
├── docker/                  # Docker Compose configurations and Dockerfiles
├── helm/                    # Kubernetes Helm charts
├── docs/                    # Documentation site (MDX)
└── static/                  # Static assets
```

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Backend | TypeScript, NestJS, Node.js 20 |
| Frontend | TypeScript, React 19, Next.js 15 |
| Database | PostgreSQL 16, Prisma ORM |
| Real-time | Socket.io |
| Desktop | Ubuntu 22.04, XFCE, noVNC, websockify |
| AI SDKs | `@anthropic-ai/sdk`, `openai`, `@google/genai` |
| Styling | Tailwind CSS 4, Radix UI |
| Testing | Jest, ts-jest |
| Linting | ESLint 9 (flat config), Prettier 3 |
| Build | TypeScript compiler, NestJS CLI |
| Container | Docker, Kubernetes/Helm |

## Architecture

### Service Ports
- **9990** — `bytebotd`: Desktop daemon (noVNC websocket, computer-use API)
- **9991** — `bytebot-agent`: REST API + WebSocket (task management, AI orchestration)
- **9992** — `bytebot-ui`: Web frontend
- **5432** — PostgreSQL database

### Data Flow
1. User creates a task via the UI or REST API
2. `bytebot-agent` picks up the task, calls the selected AI model
3. The AI model issues computer-use tool calls (click, type, screenshot, etc.)
4. `bytebotd` executes desktop actions and returns screenshots/results
5. The agent iterates until the task is complete
6. Real-time updates are streamed via Socket.io to the UI

## Package Details

### `packages/shared`
- Exports shared TypeScript types consumed by all other packages
- `types/computerAction.types.ts` — All desktop action types (mouse, keyboard, file ops, app launch)
- `types/messageContent.types.ts` — Message content block types (text, image, tool_use, tool_result, thinking, etc.)
- Always build or reference this first when changing shared types

### `packages/bytebot-agent`
Key modules under `src/`:
- `agent/` — Core agent loop: `agent.processor.ts` (main loop), `agent.computer-use.ts`, `agent.tools.ts`
- `tasks/` — Task CRUD (`tasks.service.ts`), REST controller, Socket.io gateway
- `messages/` — Message history management
- `anthropic/`, `openai/`, `google/` — AI provider integrations (each has service, constants, tools, module)
- `prisma/` — Database access layer
- `summaries/` — Task summarization

### `packages/bytebotd`
Key modules under `src/`:
- `computer-use/` — Desktop control implementation (screenshots, input simulation)
- `input-tracking/` — Keyboard/mouse event tracking
- `mcp/` — Model Context Protocol server integration
- `nut/` — nut-tree-fork automation library integration

### `packages/bytebot-ui`
- `app/` — Next.js App Router pages: home, tasks, desktop
- `app/api/` — API route handlers that proxy to `bytebot-agent`
- `components/` — React components organized by domain (vnc/, tasks/, messages/, screenshot/, ui/)
- `server.ts` — Custom Express server with proxy middleware

### `packages/bytebot-agent-cc`
- Mirrors `bytebot-agent` but integrates `@anthropic-ai/claude-code` for Claude Code MCP capabilities

## Database Schema

Managed via Prisma (schema at `packages/bytebot-agent/prisma/schema.prisma`):

| Model | Description |
|-------|-------------|
| `Task` | Task with status, priority, type, model config, error, result |
| `Message` | Conversation messages with JSON content blocks and role |
| `Summary` | Hierarchical task summaries |
| `File` | Uploaded files stored as base64 |

### Task Statuses
`PENDING` → `RUNNING` → `COMPLETED` / `FAILED` / `CANCELLED`
Also: `NEEDS_HELP` (paused for user input), `NEEDS_REVIEW`

### Task Types
`COMPUTER_USE`, `CLAUDE_CODE`

## Development Workflow

### Setup
```bash
# Start all services with Docker Compose
cd docker
cp .env.example .env  # Set API keys
docker compose up
```

### Running Individual Packages (Development)
```bash
# Terminal 1: shared (build once or watch)
cd packages/shared && npm run build

# Terminal 2: bytebotd
cd packages/bytebotd && npm run start:dev

# Terminal 3: bytebot-agent
cd packages/bytebot-agent && npm run start:dev

# Terminal 4: bytebot-ui
cd packages/bytebot-ui && npm run dev
```

### Database Migrations
```bash
# Development (generates Prisma client + runs migrations)
cd packages/bytebot-agent && npm run prisma:dev

# Production (runs migrations only)
npm run prisma:prod
```

### Building
```bash
npm run build        # TypeScript compile
npm run format       # Prettier formatting
npm run lint         # ESLint (with auto-fix)
npm run test         # Jest tests
npm run test:cov     # Test coverage
```

## Code Conventions

### TypeScript
- Target: ES2021, module system: CommonJS
- Strict null checks enabled
- Decorator metadata enabled (required by NestJS)
- `tsconfig.build.json` excludes test files for production builds

### Formatting
- **Prettier**: single quotes, trailing commas everywhere (`"trailingComma": "all"`)
- **ESLint**: flat config (`eslint.config.mjs`), TypeScript ESLint + Prettier integration
- Run `npm run format` before committing

### NestJS Patterns
- Modules use `@Module({ imports, controllers, providers, exports })`
- Services are `@Injectable()` providers
- Controllers use `@Controller('route')` with HTTP method decorators
- WebSocket gateways use `@WebSocketGateway`
- Use `@nestjs/config` for environment configuration

### API Design
- REST endpoints follow NestJS conventions
- Task updates are broadcast via Socket.io in addition to REST responses
- Payload limit: 50MB (for image/file uploads)
- CORS enabled in development

### AI Provider Integration
When adding a new AI provider, follow the existing pattern:
1. Create `packages/bytebot-agent/src/<provider>/` directory
2. Add `<provider>.service.ts`, `<provider>.constants.ts`, `<provider>.tools.ts`, `<provider>.module.ts`
3. Register in `app.module.ts`

### Content Blocks
Messages use Anthropic-compatible content blocks:
- `TextContentBlock` — Plain text
- `ImageContentBlock` — Base64 images (screenshots)
- `ToolUseContentBlock` — Computer action requests
- `ToolResultContentBlock` — Action results
- `ThinkingContentBlock` — AI reasoning steps

## Environment Variables

### `bytebot-agent`
| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string |
| `ANTHROPIC_API_KEY` | Claude API key |
| `OPENAI_API_KEY` | OpenAI API key |
| `GEMINI_API_KEY` | Google Gemini API key |
| `BYTEBOT_DESKTOP_BASE_URL` | URL of bytebotd (default: `http://localhost:9990`) |
| `BYTEBOT_ANALYTICS_ENDPOINT` | Optional analytics endpoint |

### `bytebot-ui`
| Variable | Description |
|----------|-------------|
| `BYTEBOT_AGENT_BASE_URL` | URL of bytebot-agent (default: `http://localhost:9991`) |
| `BYTEBOT_DESKTOP_VNC_URL` | WebSocket URL for noVNC (default: `ws://localhost:9990/websockify`) |
| `NEXT_PUBLIC_API_URL` | Public-facing agent URL (used by browser) |

## Testing

Tests use Jest with `ts-jest`:
- Test files: `**/*.spec.ts` (unit), `**/*.e2e-spec.ts` (e2e)
- Config: `jest.json` (unit) and `jest.e2e.json` (e2e) per package
- Run from package directory: `npm run test`

## Docker & Deployment

### Docker Compose Files
| File | Purpose |
|------|---------|
| `docker-compose.yml` | Full stack (default) |
| `docker-compose.core.yml` | Core services only |
| `docker-compose.development.yml` | Development overrides with hot reload |
| `docker-compose.proxy.yml` | With LLM proxy service |
| `docker-compose-claude-code.yml` | Claude Code variant |

### CI/CD (GitHub Actions)
Workflows in `.github/workflows/`:
- `build-agent.yaml` — Builds and pushes agent Docker image to GHCR on `main` branch changes
- `build-ui.yaml` — Same for UI
- `build-desktop.yaml` — Same for desktop
- Multi-platform builds: `linux/amd64` and `linux/arm64`

### Kubernetes
Helm chart in `helm/` with values files for different deployment profiles (`values.yaml`, `values-simple.yaml`, `values-proxy.yaml`).

## Computer Use Actions

Desktop actions available via `bytebotd` (defined in `packages/shared/src/types/computerAction.types.ts`):

| Action | Description |
|--------|-------------|
| `screenshot` | Capture desktop screenshot |
| `click_mouse` | Click at coordinates (left/right/middle, single/double) |
| `move_mouse` | Move cursor to coordinates |
| `scroll` | Scroll at position |
| `type_text` | Type text string |
| `press_keys` | Press keyboard shortcuts |
| `wait` | Pause execution |
| `file_*` | File system operations |
| `launch_*` | Launch applications (firefox, terminal, vscode, etc.) |

## Key Files Reference

| File | Purpose |
|------|---------|
| `packages/bytebot-agent/src/main.ts` | Agent entry point (port 9991) |
| `packages/bytebot-agent/src/agent/agent.processor.ts` | Core agent loop |
| `packages/bytebot-agent/src/tasks/tasks.service.ts` | Task business logic |
| `packages/bytebotd/src/main.ts` | Desktop daemon entry point (port 9990) |
| `packages/bytebot-ui/src/server.ts` | UI custom server with proxy |
| `packages/shared/src/types/computerAction.types.ts` | Desktop action type definitions |
| `packages/bytebot-agent/prisma/schema.prisma` | Database schema |
| `docker/docker-compose.yml` | Primary Docker Compose config |
