# Deep Agents - Project Notes

## Overview
Deep Agents is a Python package that enables creation of sophisticated AI agents capable of handling complex, multi-step tasks. Inspired by Claude Code, Deep Research, and Manus applications.

## Core Architecture

### The Four Pillars
1. **Planning Tool** - Todo list management for task decomposition
2. **Sub Agents** - Specialized agents for context isolation
3. **File System** - Memory management and context offloading
4. **Detailed Prompting** - Comprehensive system instructions

## Key Components

### Middleware Architecture
- **TodoListMiddleware** - Task planning and tracking
- **FilesystemMiddleware** - File operations (ls, read_file, write_file, edit_file)
- **SubAgentMiddleware** - Subagent spawning and management

### Agent Capabilities
- Break down complex tasks into manageable steps
- Track progress and adapt plans dynamically
- Offload context to prevent window overflow
- Spawn specialized subagents for isolated tasks
- Maintain long-term memory across threads

## Quick Start Example

```python
from deepagents import create_deep_agent

agent = create_deep_agent(
    tools=[your_tools],
    system_prompt="Your custom instructions",
)

result = agent.invoke({
    "messages": [{"role": "user", "content": "Your task"}]
})
```

## Development Notes

### Model Support
- Default: `claude-sonnet-4-5-20250929`
- Supports any LangChain chat model
- Per-subagent model configuration available

### Integration Options
- Works with MCP tools via langchain-mcp-adapters
- Full LangGraph compatibility (streaming, HITL, memory, Studio)
- Human-in-the-loop via interrupt_on configuration

## Best Practices

1. **Custom System Prompts** - Always provide use-case specific instructions
2. **Tool Selection** - Choose tools that match your agent's domain
3. **Subagent Design** - Use subagents for context isolation and specialization
4. **Middleware Composition** - Mix and match middleware based on requirements

## Resources
- Documentation: https://docs.langchain.com/oss/python/deepagents/overview
- Examples: See `examples/` directory
- LangChain Middleware: https://docs.langchain.com/oss/python/langchain/middleware

---
*Generated for the Deep Agents project*
