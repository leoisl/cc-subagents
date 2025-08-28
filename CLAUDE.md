# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the Claude Code Subagents repository containing 47 specialized AI agents for the Claude Code CLI. Each agent is a standalone markdown file with YAML front-matter defining its capabilities and specialized domain knowledge.

## Repository Structure

```
.claude/
└── agents/          # Contains all 47 agent definition files (*.md)
```

## Agent Definition Format

Each agent follows this structure:
```yaml
---
name: agent-name
description: Detailed usage description with examples
model: sonnet/opus  # Model selection based on complexity
color: optional     # UI color (optional)
tools: Tool1, Tool2 # Specific tool restrictions (optional)
---

[Agent instructions and expertise areas in markdown]
```

## Working with Agents

### Adding New Agents
1. Create a new `.md` file in `.claude/agents/`
2. Include YAML front-matter with `name`, `description`, and optionally `model`, `color`, `tools`
3. Add detailed instructions after the front-matter
4. Include specific examples in the description field

### Modifying Existing Agents
- Preserve the YAML front-matter structure
- Maintain consistency with existing agent patterns
- Test modifications locally before committing

## Agent Categories

The repository contains agents across 8 main categories:
- Backend & API Development (8 agents)
- Frontend & UI Development (7 agents)
- Database & Data Management (6 agents)
- DevOps & Infrastructure (4 agents)
- Testing & Quality Assurance (4 agents)
- Security & Authentication (5 agents)
- Programming Languages (3 agents)
- Specialized Tools & Productivity (10 agents)

## Installation Methods

The repository supports two installation approaches documented in README.md:
1. **Global installation**: Copy or symlink agents to `~/.claude/agents/`
2. **Local installation**: Copy agents to project's `.claude/agents/`

## Key Agent Characteristics

- **Model Selection**: Most agents use `sonnet` for efficiency; complex agents like `security-auditor` use `opus`
- **Tool Restrictions**: Some agents specify allowed tools to maintain focus
- **Examples**: All agents include practical usage examples with context
- **Specialization**: Each agent has deep, focused expertise in its domain