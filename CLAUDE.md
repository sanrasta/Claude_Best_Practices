# CLAUDE.md - Project Memory & Guidelines

> This file is automatically read by Claude Code at the start of every session.
> Update this file after every correction to prevent repeated mistakes.

## Project Overview

**Project Name:** [Your Project Name]
**Description:** [Brief description of what this project does]
**Tech Stack:** [e.g., React, TypeScript, Node.js, etc.]

---

## Core Principles

### 1. Always Use Plan Mode for Complex Tasks
- Start every complex task in plan mode (`shift+Tab` to cycle)
- Pour energy into the plan so implementation can be 1-shot
- Consider having a second Claude instance review the plan

### 2. Leverage Parallel Execution
- Use git worktrees for parallel Claude sessions:
  ```bash
  git worktree add .claude/worktrees/feature-1 origin/main
  cd .claude/worktrees/feature-1 && claude
  ```
- Run 3-5 worktrees for maximum productivity

### 3. Use Subagents for Heavy Lifting
- Append "use subagents" to requests for more compute
- Offload individual tasks to keep main context clean
- Route permission requests to Opus 4.5 via hooks

---

## Project-Specific Rules

### Code Style
- [ ] Define your linting rules here
- [ ] Define naming conventions
- [ ] Define file organization patterns

### Architecture Decisions
- [ ] Document key architectural decisions
- [ ] Note any patterns to follow or avoid

### Testing Requirements
- [ ] Define testing expectations
- [ ] Note test file locations and patterns

---

## Common Mistakes to Avoid

<!-- Add mistakes here as they occur -->
<!-- Example:
- ❌ Don't use `var` - always use `const` or `let`
- ❌ Don't forget to handle loading states in async operations
- ❌ Don't commit .env files
-->

---

## Useful Commands

### Custom Slash Commands
```
/techdebt     - Find and kill duplicated code
/statusline   - Show context usage and git branch
```

### Quick References
- Run tests: `[your test command]`
- Start dev server: `[your dev command]`
- Build: `[your build command]`

---

## MCP Integrations

### Available MCPs
- [ ] Slack MCP - For bug threads and team communication
- [ ] BigQuery - For data and analytics queries
- [ ] Browser - For testing web applications

### MCP Usage Patterns
- Paste Slack bug threads and say "fix" for automatic debugging
- Use `bq` CLI for analytics queries directly in Claude

---

## Session Evaluation Criteria

Score each session from 0-100:

### 1. Spec Stability (25% weight)
- **100**: No changes to original spec
- **75**: Minor clarifications only
- **50**: Moderate scope adjustments
- **25**: Significant spec rewrites
- **0**: Complete pivot from original requirements

### 2. First-Attempt Accuracy (25% weight)
- **100**: Correct approach from the start
- **75**: Minor adjustments needed
- **50**: Significant rework required
- **25**: Multiple failed attempts
- **0**: Had to restart completely

### 3. Code Quality (25% weight)
- **100**: Production-ready, well-documented
- **75**: Minor improvements needed
- **50**: Needs refactoring
- **25**: Significant issues
- **0**: Unusable

### 4. Context Efficiency (25% weight)
- **100**: Minimal context used, focused queries
- **75**: Good context management
- **50**: Some unnecessary exploration
- **25**: Excessive context usage
- **0**: Context wasted on irrelevant tasks

---

## Learning Mode

Enable "Explanatory" or "Learning" output style in `/config` to have Claude explain the *why* behind its changes.

---

## Memories

<!-- Claude will update this section with learned preferences -->

### Learned Preferences
- 

### Project-Specific Patterns
- 

---

*Last updated: [Date]*
*Session count: [Number]*
