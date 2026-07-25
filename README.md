<!--
SEO Keywords: Claude Code, AI coding assistant, Anthropic Claude, TypeScript CLI, coding tools, AI pair programmer, terminal AI, code generation, autonomous coding, agentic AI, developer productivity, CLI tools, AI software development
-->

<div align="center">

# Claude Code Tooling

**AI Coding Assistant Tooling for Claude/Anthropic — TypeScript-Powered CLI**

*AI Pair Programmer · Autonomous Agent Tools · Terminal-Based Workflow · Bash/File/Code Operations*

[![TypeScript](https://img.shields.io/badge/typescript-5.x-blue?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/react-ink-pink?logo=react&logoColor=white)](https://github.com/vadimdemedes/ink)
[![Node.js](https://img.shields.io/badge/node.js-18%2B-green?logo=node.js&logoColor=white)](https://nodejs.org/)
[![License](https://img.shields.io/badge/license-MIT-green?logo=opensourceinitiative)](LICENSE)

<p align="center">
  <strong>AI Agent Tools</strong> | <strong>Terminal UI</strong> | <strong>Bash Integration</strong> | <strong>File Operations</strong> | <strong>Code Intelligence</strong>
</p>

</div>

---

## Overview

**Claude Code Tooling** is a comprehensive TypeScript implementation of AI coding assistant capabilities, providing the tool infrastructure, CLI interface, and agent coordination layer for Claude-powered coding workflows. This project implements the full spectrum of tools an AI coding agent needs — from bash execution and file editing to code search and LSP integration — all within a rich terminal UI built with Ink.

The tooling provides autonomous coding agents with structured access to the filesystem, shell, code search, and editing capabilities, enabling AI pair programming directly from your terminal.

---

## Features

### Agent Tools
- **BashTool** — Execute shell commands with safety controls and output capture
- **FileReadTool** — Read file contents with offset/limit pagination
- **FileEditTool** — Precise file editing with search/replace patterns
- **FileWriteTool** — Create and write files atomically
- **GlobTool** — Fast file pattern matching across the workspace
- **GrepTool** — Powerful content search with regex support
- **AgentTool** — Delegate subtasks to sub-agents
- **LSPTool** — Language Server Protocol integration for code intelligence
- **AskUserQuestionTool** — Interactive user prompts and clarifications
- **BriefTool** — Summarize and compress context
- **ConfigTool** — Configuration management
- **Plan Mode Tools** — Enter/Exit worktree and plan mode for structured workflows

### CLI & Terminal Interface
- **Ink-Based UI** — React-powered terminal interface with rich components
- **Interactive Helpers** — Dialog launchers, REPL interface, and interactive prompts
- **Structured I/O** — NDJSON-safe output and structured data exchange
- **Vim Mode** — Vim keybindings for terminal navigation
- **Command System** — Extensible command framework with handlers
- **Keybindings** — Customizable keyboard shortcuts
- **Voice Support** — Voice input integration

### Agent Coordination
- **Coordinator** — Orchestrate multi-step agent workflows
- **Query Engine** — Process and route queries efficiently
- **Task Management** — Task creation, tracking, and lifecycle management
- **Context Management** — Smart context window management with compression
- **Session History** — Persistent conversation and action history
- **Cost Tracking** — Token usage and cost monitoring hooks
- **State Management** — Global state with migrations and persistence
- **Memory System** — Session memory and auto-dream (memory consolidation)
- **Upstream Proxy** — Proxy for external API communication

### Services & Integrations
- **MagicDocs** — Intelligent documentation retrieval
- **Prompt Suggestion** — Context-aware prompt recommendations
- **Analytics** — Usage tracking and diagnostic reporting
- **Compact Service** — Context compaction for long sessions
- **Extract Memories** — Automatic memory extraction from sessions
- **Away Summary** — Generate summaries when away
- **Internal Logging** — Structured logging for debugging
- **Plugin System** — Extensible plugin architecture
- **Skill System** — Reusable skill modules for common tasks
- **Remote Support** — Remote session capabilities
- **Bridge/Buddy Systems** — Companion agent integration

### Screens & Components
- **Setup Wizard** — Onboarding and configuration flow
- **Project Onboarding** — Project-specific initialization state
- **REPL Launcher** — Interactive REPL interface
- **Output Styles** — Formatted output rendering
- **Native TypeScript Support** — First-class TS/TSX handling
- **Migrations** — State migrations across versions

---

## Tech Stack

| Category | Technology |
|----------|-----------|
| Language | TypeScript |
| Terminal UI | Ink (React for CLI) |
| Runtime | Node.js >= 18 |
| Code Quality | ESLint, Prettier |
| State Management | Custom state with migrations |
| LSP Integration | Language Server Protocol client |
| Plugin System | Custom plugin architecture |

---

## Quick Start

### Prerequisites

- Node.js >= 18
- npm or pnpm

### Installation

```bash
git clone https://github.com/yethikrishna/claude-code.git
cd claude-code
npm install
```

### Running the CLI

```bash
# Start interactive mode
tsx main.tsx

# Run with specific query
tsx query.ts "explain this codebase"

# Start REPL
tsx replLauncher.tsx
```

### Tool Usage

The tools are designed to be used by an AI agent, but can also be invoked programmatically:

```typescript
import { BashTool, FileReadTool, GrepTool } from './tools';

// Execute a bash command
const result = await BashTool.execute({ command: 'ls -la', cwd: './src' });

// Read a file
const content = await FileReadTool.execute({ file_path: './src/main.tsx' });

// Search for a pattern
const matches = await GrepTool.execute({ pattern: 'function', path: './src' });
```

---

## Project Structure

```
claude-code/
├── main.tsx                      # Main entry point
├── query.ts                      # Query processing
├── tools.ts                      # Tool definitions
├── tasks.ts                      # Task management
├── commands.ts                   # Command definitions
├── context.ts                    # Context management
├── cost-tracker.ts               # Cost tracking
├── costHook.ts                   # Cost tracking hooks
├── history.ts                    # Session history
├── setup.ts                      # Setup/onboarding
├── ink.ts                        # Ink UI setup
├── replLauncher.tsx              # REPL interface
├── dialogLaunchers.tsx           # Dialog components
├── interactiveHelpers.tsx        # Interactive UI helpers
├── projectOnboardingState.ts     # Project onboarding
├── outputStyles/                 # Output formatting styles
├── entrypoints/                  # Entry point modules
├── cli/                          # CLI implementation
│   ├── handlers/                 # Command handlers
│   ├── transports/               # I/O transports
│   ├── exit.ts                   # Exit handling
│   ├── print.ts                  # Output printing
│   ├── structuredIO.ts           # Structured I/O
│   ├── ndjsonSafeStringify.ts    # NDJSON utilities
│   ├── remoteIO.ts               # Remote I/O
│   └── update.ts                 # Auto-updates
├── assistant/                    # Assistant logic
│   └── sessionHistory.ts         # Session history tracking
├── tools/                        # Agent tools
│   ├── AgentTool/                # Sub-agent delegation
│   ├── BashTool/                 # Shell execution
│   ├── BriefTool/                # Context briefing
│   ├── ConfigTool/               # Configuration
│   ├── FileEditTool/             # File editing
│   ├── FileReadTool/             # File reading
│   ├── FileWriteTool/            # File writing
│   ├── GlobTool/                 # File globbing
│   ├── GrepTool/                 # Content search
│   ├── LSPTool/                  # LSP integration
│   ├── AskUserQuestionTool/      # User interaction
│   ├── EnterPlanModeTool/        # Plan mode entry
│   ├── ExitPlanModeTool/         # Plan mode exit
│   ├── EnterWorktreeTool/        # Worktree entry
│   └── ExitWorktreeTool/         # Worktree exit
├── commands/                     # CLI commands
├── components/                   # React UI components
├── context/                      # Context window management
├── coordinator/                  # Agent coordination
├── hooks/                        # React hooks
├── services/                     # Backend services
│   ├── api/                      # API client
│   ├── analytics/                # Analytics tracking
│   ├── compact/                  # Context compaction
│   ├── extractMemories/          # Memory extraction
│   ├── lsp/                      # LSP services
│   ├── AgentSummary/             # Agent summarization
│   ├── MagicDocs/                # Documentation retrieval
│   ├── PromptSuggestion/         # Prompt suggestions
│   ├── SessionMemory/            # Session memory
│   ├── autoDream/                # Memory consolidation
│   ├── internalLogging.ts        # Internal logging
│   ├── diagnosticTracking.ts     # Diagnostics
│   ├── claudeAiLimits.ts         # API limits
│   └── awaySummary.ts            # Away summaries
├── plugins/                      # Plugin system
├── skills/                       # Skill modules
├── screens/                      # UI screens
├── state/                        # State management
├── schemas/                      # Data schemas
├── types/                        # TypeScript types
├── utils/                        # Utilities
├── vim/                          # Vim mode
├── voice/                        # Voice input
├── native-ts/                    # Native TS support
├── memdir/                       # Memory directory
├── moreright/                    # Additional features
├── upstreamproxy/                # Upstream proxy
├── remote/                       # Remote session support
├── bridge/                       # Bridge system
├── buddy/                        # Buddy system
├── bootstrap/                    # Bootstrap logic
├── constants/                    # Constants
├── public/                       # Static assets
└── migrations/                   # State migrations
```

---

## Contributing

Contributions are welcome! Please fork the repository and submit pull requests.

---

## License

This project is licensed under the MIT License.

---

<div align="center">

**[Claude Code Tooling](https://github.com/yethikrishna/claude-code)** — AI coding assistant infrastructure for the terminal.

[Get Started](#quick-start) · [Report Bug](https://github.com/yethikrishna/claude-code/issues) · [Request Feature](https://github.com/yethikrishna/claude-code/issues)

</div>
