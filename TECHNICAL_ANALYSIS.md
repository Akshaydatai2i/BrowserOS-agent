# BrowserOS Technical Analysis & Developer Documentation

## 🔍 Phase 1: Codebase Overview

BrowserOS is a monorepo consisting of a server, two Chrome extensions, and supporting packages. It provides a platform for AI agents to interact with the browser using both standard CDP and high-level browser APIs.

### Key Components

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| `apps/server` | Core logic, agent loop, MCP server, tool execution. | Bun, Hono, Vercel AI SDK |
| `apps/agent` | User interface (Chrome extension). Chat & Agent modes. | WXT, React, Tailwind |
| `apps/controller-ext` | Bridge extension for privileged `chrome.*` APIs. | Webpack, Chrome Extension API |
| `packages/agent-sdk` | Client SDK for controlling the agent programmatically. | TypeScript |
| `packages/cdp-protocol` | Generated CDP types and API wrapper. | TypeScript |
| `packages/shared` | Constants, schemas, and shared utilities. | TypeScript |

### Entry Points

- **Server**: `apps/server/src/index.ts`
- **Agent UI**: `apps/agent/entrypoints/background/index.ts`
- **Controller Extension**: `apps/controller-ext/src/background/index.ts`
- **SDK**: `packages/agent-sdk/src/index.ts`

---

## 🔄 Phase 2: End-to-End Execution Flow

### Agent Action Flow (`agent.act()`)

The following diagram traces a natural language instruction from the SDK/UI through the system to the browser.

```mermaid
sequenceDiagram
    participant SDK as packages/agent-sdk/src/agent.ts
    participant Server as apps/server/src/api/routes/sdk.ts
    participant Agent as apps/server/src/agent/tool-loop/service.ts
    participant LLM as LLM Provider
    participant Tool as apps/server/src/tools/input.ts
    participant Browser as apps/server/src/browser/browser.ts
    participant CDP as apps/server/src/browser/backends/cdp.ts

    SDK->>Server: POST /sdk/act { instruction }
    Server->>Agent: ChatV2Service.processMessage()
    Agent->>LLM: Generate Thought + Tool Call
    LLM-->>Agent: tool_call: click(nodeId=42)
    Agent->>Tool: executeTool("click", { nodeId: 42 })
    Tool->>Browser: browser.click(pageId, nodeId)
    Browser->>CDP: Input.dispatchMouseEvent (via cdp-protocol)
    CDP-->>Browser: success
    Browser-->>Tool: success
    Tool-->>Agent: tool_result: success
    Agent->>LLM: Context + Result
    LLM-->>Agent: "I clicked the button."
    Agent-->>Server: SSE Stream (Text + Steps)
    Server-->>SDK: SSE Event Stream (parsed by sse-parser.ts)
```

#### Critical Points

1.  **Request Handling** (`apps/server/src/api/routes/sdk.ts`):
    Uses Hono's `stream` utility to provide real-time SSE updates to the client.
    ```typescript
    .post('/act', zValidator('json', ActRequestSchema), async (c) => {
      c.header('Content-Type', 'text/event-stream');
      return stream(c, async (honoStream) => {
        await chatService.executeAction({ ... });
      });
    })
    ```

2.  **Tool Loop** (`apps/server/src/agent/tool-loop/service.ts`):
    The server uses `ToolLoopAgent` from Vercel AI SDK to manage the iterative process of thinking and acting.

3.  **Context Compaction** (`apps/server/src/agent/tool-loop/compaction.ts`):
    Automatically truncates long tool outputs and applies a sliding window to fit within the LLM's context window.

---

## 🏗️ Phase 3: Architecture Deep Dive

### Architectural Patterns

- **Monorepo**: Uses Bun workspaces to manage multiple packages and apps with shared dependencies.
- **Layered Service Architecture**:
    - **Interface Layer**: Hono-based REST and SSE endpoints.
    - **Agent Layer**: State-aware agent sessions powered by Vercel AI SDK.
    - **Abstraction Layer**: Unified `Browser` class that masks the complexity of CDP vs Extension-based APIs.
- **Sidecar Extension**: `apps/controller-ext` runs alongside the browser to provide APIs that CDP doesn't natively expose.

### Inter-Service Communication

| Connection | Protocol | Port | Description |
|------------|----------|------|-------------|
| **UI ↔ Server** | HTTP / SSE | 9100 | Command and control, streaming agent responses. |
| **Server ↔ Chromium** | CDP (WS) | 9000 | Low-level DOM interaction, navigation, screenshots. |
| **Server ↔ Extension** | Custom WS | 9300 | High-level Chrome APIs (bookmarks, history). Server is WS host. |

---

## 📁 Phase 4: Detailed Directory & File Documentation

### `apps/server` (Core Service)

| File / Folder | Purpose | Key Insights / Main Exports |
|---------------|---------|-----------------------------|
| `src/agent/tool-loop/` | Core Agent Logic | `ai-sdk-agent.ts`: `AiSdkAgent.create()` initializes the AI loop. |
| `src/api/services/sdk/` | SDK Route Handlers | `browser.ts`: `BrowserService.navigate()`, `getActiveTab()`. |
| `src/browser/browser.ts` | Unified Browser API | `Browser` class: `goto()`, `click()`, `snapshot()`, `evaluate()`. |
| `src/tools/input.ts` | Input Tools | Tool definitions for `click`, `fill`, `hover`, `press_key`. |
| `src/tools/navigation.ts` | Navigation Tools | Tool definitions for `navigate_page`, `new_page`, `close_page`. |
| `src/tools/snapshot.ts` | Observation Tools | `take_snapshot`, `take_enhanced_snapshot`, `get_page_content`. |
| `src/lib/clients/llm/` | LLM Abstraction | `client.ts`: `LLMClient.generateText()`, `generateObject()`. |

### `apps/agent` (User UI Extension)

| File / Folder | Purpose | Key Insights |
|---------------|---------|--------------|
| `entrypoints/sidepanel/` | Chat Interface | The primary entry point for the user-facing agent chat panel. |
| `lib/browseros/adapter.ts` | BrowserOS Bridge | `BrowserOSAdapter` wraps `chrome.browserOS` APIs for screenshot and element interaction. |
| `lib/mcp/client.ts` | MCP Integration | Client for interacting with Model Context Protocol servers. |
| `lib/conversations/` | Session Management | Handles local storage and syncing of chat history. |

### `apps/controller-ext` (Bridge Extension)

| File / Folder | Purpose | Key Insights |
|---------------|---------|--------------|
| `src/actions/bookmark/` | Bookmarks Bridge | `GetBookmarksAction.ts`, `CreateBookmarkAction.ts` etc. mapping to `chrome.bookmarks`. |
| `src/actions/history/` | History Bridge | `SearchHistoryAction.ts` mapping to `chrome.history`. |
| `src/websocket/` | Server Connection | `WebSocketClient.ts` manages the connection to `apps/server` (port 9300). |

### `packages/agent-sdk` (Client SDK)

| File / Folder | Purpose | Key Insights |
|---------------|---------|--------------|
| `src/agent.ts` | Main SDK Entry | Exported `Agent` class for developers. |
| `src/methods/act.ts` | Action Implementation | Implements the execution loop and retry-on-verification-failure logic. |
| `src/utils/sse-parser.ts` | Streaming Parser | Parses the SSE stream from the server into `text-delta` and `tool-call` events. |

---

## 🔌 Phase 5: Runtime & Boot Flow

### Startup Sequence

1.  **Initialize Core Services**: `Application.initCoreServices()` sets up SQLite (`browseros.db`), Identity, and Metrics.
2.  **Start WebSocket Server**: `ControllerBackend` opens port 9300. `controller-ext` connects here.
3.  **Connect to CDP**: `CdpBackend` connects to port 9000 (standard Chromium debugging).
4.  **Register Tools**: `registry.ts` gathers all tools and registers them with the internal MCP server.
5.  **Start HTTP Server**: Bun starts the Hono server on port 9100.

---

## 🔁 Phase 6: Critical Flows Deep Dive

### `agent.act()` with Verification
1.  **Execution**: `executeAct()` sends instruction to server.
2.  **Verification**: After tool execution, `verifyInternal()` is called with the expectation.
3.  **Retry**: If verification fails, the agent retries (up to `maxRetries`) with the failure reason injected into the prompt.

### Extraction Flow (`agent.extract()`)
1.  Server captures page content via `browser_get_page_content` tool.
2.  Content is sent to the **Codegen Service** (`graph.browseros.com`).
3.  Service returns structured JSON data matching the provided Zod schema.

---

## 📊 Phase 7: Developer Navigation Guide

| If you want to... | Go to... |
|-------------------|----------|
| **Add a new browser tool** | `apps/server/src/tools/` (create new file) and register in `registry.ts`. |
| **Change the agent's persona** | `apps/server/src/agent/prompt.ts` (`buildSystemPrompt`). |
| **Modify how clicks are performed** | `apps/server/src/browser/mouse.ts` and `apps/server/src/browser/browser.ts`. |
| **Fix a streaming bug in SDK** | `packages/agent-sdk/src/utils/sse-parser.ts`. |
| **Add a new LLM provider** | `apps/server/src/agent/tool-loop/provider-factory.ts`. |
| **Modify the extension UI** | `apps/agent/entrypoints/sidepanel/` (React components). |

---

## 🛠️ Testing & Verification

- **Backend Tests**: `bun test apps/server/tests`
- **SDK Tests**: `bun test packages/agent-sdk/tests`
- **Controller Tests**: `npm test` in `apps/controller-ext`
- **Integration**: `bun run test:integration`

> **Note**: This documentation is optimized for new developer onboarding and follows the February 2025 codebase structure.
