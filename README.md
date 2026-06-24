# AsyncNodes

<p align="center">
  <strong>AI Workflow Automation & Agent Orchestration Platform</strong>
</p>

<p align="center">
  Build workflows visually. Execute them reliably.
</p>

---

## What is AsyncNodes?

AsyncNodes is an open-source workflow automation platform that allows users to build, execute, monitor, and manage complex workflows using a visual node-based interface.

The platform combines workflow automation, AI agents, event-driven execution, third-party integrations, and durable workflow state into a single system.

Users can create workflows that:

* Respond to webhooks
* Run on schedules
* Process data
* Call external APIs
* Coordinate multiple AI agents
* Interact with Slack, Gmail, Telegram, and other services
* Handle long-running executions
* Recover from failures automatically

Unlike simple flowchart builders, AsyncNodes executes real backend workflows and maintains execution state, logs, outputs, retries, and monitoring data throughout the workflow lifecycle.

---

## Features

### Visual Workflow Builder

Build workflows on a drag-and-drop canvas.

* Node-based workflow design
* Zoomable and pannable canvas
* Visual connections
* Node grouping
* Workflow versioning
* Reusable workflow patterns

```mermaid
flowchart LR
    A[Webhook Trigger]
    B[AI Analysis]
    C[Condition]
    D[Slack Notification]
    E[Email Notification]

    A --> B
    B --> C
    C --> D
    C --> E
```

---

### Workflow Execution Engine

The execution engine is responsible for orchestrating workflow runs.

Features include:

* Dependency-based execution
* Durable execution state
* Background processing
* Concurrent execution support
* Retry handling
* Checkpoint recovery
* Execution persistence

```mermaid
flowchart TD
    Trigger --> Queue
    Queue --> Worker
    Worker --> Node1
    Node1 --> Node2
    Node2 --> Node3
    Node3 --> Complete
```

---

### AI Agent Workflows

AsyncNodes includes first-class support for AI-powered workflows.

Supported providers:

* OpenAI
* Anthropic
* Groq

Capabilities:

* Custom prompts
* Agent instructions
* Structured outputs
* Tool execution
* Context passing
* Multi-agent workflows

```mermaid
flowchart LR
    A[Research Agent]
    B[Analysis Agent]
    C[Writer Agent]
    D[Publisher]

    A --> B
    B --> C
    C --> D
```

---

### Multi-Agent Orchestration

Agents can collaborate through workflow state.

```mermaid
flowchart TD
    Input --> Research

    Input --> MarketAnalysis

    Research --> Planner
    MarketAnalysis --> Planner

    Planner --> Writer
    Writer --> Publish
```

---

### Triggers

Workflows can be started through multiple trigger mechanisms.

#### Manual

Execute workflows directly from the dashboard.

#### Scheduled

Run workflows automatically using cron schedules.

Examples:

* Daily reports
* Weekly summaries
* Data synchronization
* Health checks

#### Webhooks

Expose public endpoints that trigger workflows when events are received.

```mermaid
sequenceDiagram
    participant User
    participant Webhook
    participant Workflow
    participant Slack

    User->>Webhook: HTTP Request
    Webhook->>Workflow: Start Execution
    Workflow->>Slack: Send Notification
```

#### Event-Based

Start workflows based on integration events.

Examples:

* New Slack Message
* Incoming Email
* Telegram Command

---

## Node System

Every workflow consists of nodes.

Each node follows the same execution contract.

```mermaid
flowchart LR
    Input --> Process
    Process --> Output
    Output --> NextNode
```

### Node Categories

| Category          | Purpose                          |
| ----------------- | -------------------------------- |
| Trigger Nodes     | Start workflow execution         |
| AI Nodes          | Execute LLM and agent operations |
| Logic Nodes       | Conditions, branching, loops     |
| Integration Nodes | External services                |
| Data Nodes        | Transform and manipulate data    |
| Output Nodes      | Deliver workflow results         |

---

## Execution Lifecycle

Every workflow execution progresses through several stages.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Running
    Running --> Completed
    Running --> Failed
    Failed --> Retrying
    Retrying --> Running
    Completed --> [*]
```

---

## Failure Recovery

AsyncNodes preserves execution state throughout workflow execution.

When a workflow fails:

* Completed nodes remain recorded
* Outputs remain accessible
* Execution state is preserved
* Failed executions can be retried

```mermaid
flowchart LR
    Node1[Success]
    Node2[Success]
    Node3[Failed]
    Retry[Retry Node3]

    Node1 --> Node2
    Node2 --> Node3
    Node3 --> Retry
```

---

## Integrations

### Google Workspace

* Gmail
* Google Sheets
* Google Drive

### Slack

* Send messages
* Receive events
* Workflow triggers

### Telegram

* Bot automation
* Command handling
* Notifications

---

## Architecture

```mermaid
flowchart TB

    User[Frontend]

    User --> API

    API --> WorkflowService

    WorkflowService --> ExecutionEngine
    WorkflowService --> TriggerService

    TriggerService --> Scheduler
    TriggerService --> Webhooks

    ExecutionEngine --> Queue

    Queue --> Worker1
    Queue --> Worker2
    Queue --> Worker3

    Worker1 --> Integrations
    Worker2 --> AIProviders
    Worker3 --> Database

    Integrations --> Slack
    Integrations --> Gmail
    Integrations --> Telegram

    AIProviders --> OpenAI
    AIProviders --> Anthropic
    AIProviders --> Groq
```

---

## Repository Structure

```text
asyncnodes/
│
├── apps/
│   ├── web/
│   ├── api/
│   └── worker/
│
├── packages/
│   ├── workflow-engine/
│   ├── execution-runtime/
│   ├── node-sdk/
│   ├── ai/
│   ├── integrations/
│   └── ui/
│
├── infrastructure/
│   ├── docker/
│   ├── kubernetes/
│   └── terraform/
│
├── docs/
│   ├── architecture/
│   ├── api/
│   └── guides/
│
└── tests/
```

---

## Tech Stack

### Frontend

* Next.js
* React
* TypeScript
* TailwindCSS
* React Flow

### Backend

* Node.js
* TypeScript
* NestJS

### Database

* PostgreSQL

### Queue & Background Jobs

* Redis
* BullMQ

### Infrastructure

* Docker
* Kubernetes

### AI Providers

* OpenAI
* Anthropic
* Groq

---

## Getting Started

### Clone Repository

```bash
git clone https://github.com/your-org/asyncnodes.git
cd asyncnodes
```

### Install Dependencies

```bash
pnpm install
```

### Configure Environment

```bash
cp .env.example .env
```

### Start Development

```bash
pnpm dev
```

### Start Workers

```bash
pnpm worker
```

---

## Contributing

Contributions are welcome.

Areas currently under active development:

* Workflow Engine
* Node SDK
* AI Runtime
* Integrations
* Monitoring Dashboard
* Distributed Execution

---

## License

MIT License
