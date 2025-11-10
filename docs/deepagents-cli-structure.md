# DeepAgents CLI Structure

The `libs/deepagents-cli` directory is a Python package that provides an interactive command-line interface for the DeepAgents framework. Here's the breakdown:

## Directory Layout

```
libs/deepagents-cli/
├── deepagents_cli/          # Main package directory
│   ├── __init__.py          # Package entry point, exports cli_main
│   ├── __main__.py          # Enables 'python -m deepagents_cli' execution
│   ├── main.py              # Core CLI loop and entry point
│   ├── agent.py             # Agent creation, management, and configuration
│   ├── agent_memory.py      # Long-term memory middleware
│   ├── execution.py         # Task execution and streaming logic
│   ├── config.py            # Configuration, colors, model creation
│   ├── input.py             # Input handling with prompt_toolkit
│   ├── commands.py          # Slash command handlers (/help, /clear, etc.)
│   ├── tools.py             # Custom tools (http_request, web_search)
│   ├── ui.py                # UI rendering (todos, diffs, file ops)
│   ├── file_ops.py          # File operation tracking and diff generation
│   ├── token_utils.py       # Token counting utilities
│   ├── default_agent_prompt.md  # Default agent system prompt
│   └── py.typed             # PEP 561 marker for type checking
├── tests/                   # Test suite
│   ├── test_file_ops.py
│   └── test_placeholder.py
├── pyproject.toml           # Package metadata and dependencies
├── Makefile                 # Build and test commands
└── README.md                # Package documentation
```

## Core Components

### 1. Entry Points (`__init__.py`, `__main__.py`, `main.py`)

- **`cli_main()`** in `main.py:202`: Main entry point registered in pyproject.toml as console scripts
- Handles argument parsing (agent selection, auto-approve mode)
- Commands: `list`, `help`, `reset`, and default interactive mode
- Checks dependencies before starting

### 2. Agent Management (`agent.py`)

- **`create_agent_with_config()`** at `agent.py:141`: Creates agents with:
  - CompositeBackend for filesystem operations (workspace + long-term memory)
  - ResumableShellToolMiddleware for shell command execution
  - AgentMemoryMiddleware for persistent memory in `~/.deepagents/<agent-name>/`
  - Human-in-the-loop (HITL) interrupts for destructive operations
- **`list_agents()`** at `agent.py:18`: Lists available agents from `~/.deepagents/`
- **`reset_agent()`** at `agent.py:49`: Resets agent to default or copies from another agent
- **`get_system_prompt()`** at `agent.py:82`: Generates base system prompt with memory instructions

### 3. Task Execution (`execution.py`)

- **`execute_task()`** at `execution.py:161`: Main execution loop that:
  - Parses file mentions (`@file` syntax)
  - Streams AI responses with dual-mode streaming (messages + updates)
  - Handles tool calls and displays them with icons
  - Manages HITL approval/rejection workflow
  - Tracks token usage
  - Handles interrupts (Ctrl+C) gracefully
- **`prompt_for_tool_approval()`** at `execution.py:40`: Interactive approval UI with arrow key navigation

### 4. Configuration (`config.py`)

- Color scheme definitions
- ASCII art banner
- **`create_model()`** at `config.py:83`: Creates OpenAI or Anthropic model based on API keys
- **`get_default_coding_instructions()`** at `config.py:73`: Loads default agent prompt
- `SessionState` class for tracking auto-approve mode and exit confirmation

### 5. Input System (`input.py`)

- **`create_prompt_session()`** at `input.py:176`: Creates prompt_toolkit session with:
  - File completion after `@` symbol
  - Command completion after `/` prefix
  - Ctrl+C double-tap protection
  - Ctrl+T to toggle auto-approve
  - Ctrl+E to open external editor
  - Enter submits, Alt+Enter for newlines
  - Dynamic toolbar showing mode status
- **`parse_file_mentions()`** at `input.py:104`: Extracts @file references from input

### 6. Commands (`commands.py`)

- **`handle_command()`** at `commands.py:12`: Processes slash commands:
  - `/clear` - Resets conversation and token tracker
  - `/help` - Shows help information
  - `/tokens` - Displays token usage
  - `/quit`, `/exit` - Exits CLI
- **`execute_bash_command()`** at `commands.py:53`: Handles `!command` syntax for direct shell execution

### 7. Custom Tools (`tools.py`)

- **`http_request()`** at `tools.py:17`: Makes HTTP requests to APIs
- **`web_search()`** at `tools.py:92`: Searches web using Tavily API (if configured)
- Tavily client initialization at `tools.py:10`

### 8. UI Rendering (`ui.py`)

- `TokenTracker` class for session token tracking
- **`render_todo_list()`**: Displays todo items with status
- **`render_file_operation()`**: Shows file edits with diffs
- **`render_diff_block()`**: Renders unified diffs
- **`format_tool_display()`**: Formats tool calls for display
- Help text rendering functions

### 9. File Operations (`file_ops.py`)

- `FileOpTracker` class for tracking file modifications
- **`build_approval_preview()`**: Generates previews for HITL approval
- Diff generation for file edits

### 10. Memory System (`agent_memory.py`)

- `AgentMemoryMiddleware` class for persistent agent memory
- Manages `/memories/` virtual filesystem backed by `~/.deepagents/<agent>/`

## Key Features

1. **Multi-agent support**: Each agent has separate memory in `~/.deepagents/<agent-name>/`
2. **Human-in-the-loop**: Approval required for shell, file writes, edits, web search, and subagents
3. **Auto-approve mode**: Bypass HITL with `--auto-approve` or Ctrl+T toggle
4. **File mentions**: Reference files with `@path/to/file` syntax
5. **Slash commands**: Built-in commands like `/clear`, `/help`, `/tokens`
6. **Bash mode**: Execute shell commands with `!command` prefix
7. **Rich UI**: Syntax highlighting, diffs, progress indicators, todos
8. **Token tracking**: Per-session token usage monitoring
9. **Persistent memory**: Long-term knowledge storage in `/memories/`
10. **Model flexibility**: Supports both OpenAI and Anthropic models

## Package Configuration (`pyproject.toml`)

- Package name: `deepagents-cli` v0.0.8
- Console scripts: `deepagents` and `deepagents-cli` → `deepagents_cli:cli_main`
- Dependencies: deepagents (workspace), rich, requests, prompt-toolkit, langchain-openai, tavily-python, python-dotenv
- Includes default_agent_prompt.md as package data
- Ruff configured for linting with Google-style docstrings

## Architecture Flow

```
User Input → prompt_toolkit (input.py)
    ↓
Command Router (commands.py, main.py)
    ↓
Task Execution (execution.py)
    ↓
Agent Processing (agent.py with deepagents core)
    ↓
Tool Calls (tools.py + deepagents built-in tools)
    ↓
HITL Approval (execution.py) [if needed]
    ↓
Tool Execution & Streaming Results
    ↓
UI Rendering (ui.py) → Terminal Display
```

## Usage Examples

**Start CLI with default agent:**
```bash
deepagents
```

**Use specific agent:**
```bash
deepagents --agent my-coding-agent
```

**Auto-approve mode (no HITL prompts):**
```bash
deepagents --auto-approve
```

**List all agents:**
```bash
deepagents list
```

**Reset agent to default:**
```bash
deepagents reset --agent my-agent
```

**Copy agent configuration:**
```bash
deepagents reset --agent new-agent --target existing-agent
```

## File Locations

- **Agent directories**: `~/.deepagents/<agent-name>/`
- **Agent prompt**: `~/.deepagents/<agent-name>/agent.md`
- **Long-term memory**: `~/.deepagents/<agent-name>/memories/`
- **Package location**: `libs/deepagents-cli/`

This CLI provides a polished, interactive experience for using DeepAgents with rich terminal UI, file operations, web search, and persistent memory across sessions.
