# Claude Code Best Practices Template

A comprehensive starter template for maximizing productivity with Claude Code, based on tips from Boris Cherny (@bcherny) and the Anthropic team.

## Quick Start

### Option 1: Clone and Install Global Command

```bash
# Clone the repo
git clone https://github.com/sanrasta/Claude_Best_Practices.git

# Install the global command
sudo ln -sf $(pwd)/Claude_Best_Practices/init-claude-project /usr/local/bin/init-claude

# Now use in any project
cd my-new-project
init-claude
```

### Option 2: View the Landing Page

```bash
cd Claude_Best_Practices
npm start
```

Then open http://localhost:3000

---

## Using This Template for New Projects

### Method 1: Simple Copy (Recommended)

The easiest way to start a new project using this template:

```bash
# 1. Copy the template to your new project
cp -r /path/to/Claude_Ideal_Model_Template ~/my-new-project

# 2. Navigate to the new project
cd ~/my-new-project

# 3. Remove the landing page (optional - keep it as reference if you want)
rm index.html package.json

# 4. Initialize git (if needed)
git init

# 5. Customize CLAUDE.md for your project
# Open CLAUDE.md and update:
#   - Project Name
#   - Description  
#   - Tech Stack
#   - Project-specific rules

# 6. Start Claude Code
claude
```

### Method 2: Create a Reusable Script

Create a script to automate new project setup:

```bash
# Create the script
cat > ~/bin/new-claude-project << 'EOF'
#!/bin/bash

PROJECT_NAME=$1
TEMPLATE_PATH="$HOME/santi_FAYA/Claude_Ideal_Model_Template"

if [ -z "$PROJECT_NAME" ]; then
  echo "Usage: new-claude-project <project-name>"
  exit 1
fi

# Copy template
cp -r "$TEMPLATE_PATH" "$HOME/$PROJECT_NAME"
cd "$HOME/$PROJECT_NAME"

# Remove landing page files (keep the structure)
rm -f index.html package.json

# Initialize git
git init

echo "✓ Created new Claude project: $PROJECT_NAME"
echo "Next steps:"
echo "  1. cd ~/$PROJECT_NAME"
echo "  2. Edit CLAUDE.md with your project details"
echo "  3. Run 'claude' to start"
EOF

# Make it executable
chmod +x ~/bin/new-claude-project

# Usage
new-claude-project my-awesome-app
```

### Method 3: Git Template

Set up as a git template repository:

```bash
# 1. Initialize the template as a git repo
cd /path/to/Claude_Ideal_Model_Template
git init
git add .
git commit -m "Initial template"

# 2. Push to GitHub (optional)
gh repo create claude-template --private --source=. --push

# 3. Clone for new projects
git clone https://github.com/yourusername/claude-template my-new-project
cd my-new-project
rm -rf .git  # Remove template git history
git init     # Start fresh
```

---

## Template Structure

```
.
├── CLAUDE.md                    # Project memory (Claude reads this first!)
├── README.md                    # This file
├── index.html                   # Visual reference guide (optional)
├── package.json                 # npm scripts for landing page
├── .gitignore                   # Standard ignores
└── .claude/
    ├── settings.json            # Claude Code settings
    ├── skills/                  # Reusable skills
    │   ├── techdebt/SKILL.md    # Find & fix code duplication
    │   └── bigquery/SKILL.md    # Data & analytics queries
    ├── commands/
    │   └── evaluate-session.md  # Score session performance
    └── worktrees/               # For parallel Claude sessions
        └── .gitkeep
```

---

## What Each File Does

### CLAUDE.md
**This is the most important file.** Claude reads it at the start of every session.

Contains:
- Project overview and tech stack
- Code style and architecture rules
- Common mistakes to avoid (add these as you work!)
- Useful commands and quick references
- Session evaluation criteria

**Key habit:** After every correction, tell Claude: *"Update CLAUDE.md so you don't make that mistake again."*

### .claude/skills/
Reusable skill templates that Claude can execute. Create a new skill:

```bash
mkdir -p .claude/skills/my-skill
touch .claude/skills/my-skill/SKILL.md
```

Skill structure:
```markdown
# Skill Name

## Purpose
What this skill does.

## Trigger
When to use it.

## Instructions
Step-by-step instructions for Claude.

## Example
Example usage and output.
```

### .claude/commands/
Custom slash commands. Create a command:

```bash
touch .claude/commands/my-command.md
```

### .claude/worktrees/
Directory for git worktrees (parallel Claude sessions):

```bash
# Create a worktree
git worktree add .claude/worktrees/feature-x origin/main

# Start Claude in that worktree
cd .claude/worktrees/feature-x && claude

# List worktrees
git worktree list

# Remove when done
git worktree remove .claude/worktrees/feature-x
```

---

## The 10 Principles (Quick Reference)

| # | Principle | Key Action |
|---|-----------|------------|
| 1 | **Parallel Execution** | Use 3-5 git worktrees with separate Claude sessions |
| 2 | **Plan Mode** | Press `shift+Tab` before complex tasks |
| 3 | **CLAUDE.md Memory** | Update after every correction |
| 4 | **Custom Skills** | Create skills for repeated tasks |
| 5 | **Bug Fixing** | Paste Slack/error links, say "fix" |
| 6 | **Power Prompts** | "Grill me", "Prove it works" |
| 7 | **Environment** | Use Ghostty, monitor context usage |
| 8 | **Subagents** | Append "use subagents" for heavy tasks |
| 9 | **Data & Analytics** | Use bq CLI through Claude |
| 10 | **Learning Mode** | Enable "explanatory" output style |

---

## Customizing for Your Project

### Step 1: Update CLAUDE.md

Open `CLAUDE.md` and fill in:

```markdown
## Project Overview

**Project Name:** My Awesome App
**Description:** A React app that does amazing things
**Tech Stack:** React, TypeScript, Node.js, PostgreSQL
```

### Step 2: Add Project-Specific Rules

```markdown
## Project-Specific Rules

### Code Style
- Use functional components with hooks
- Prefer named exports over default exports
- Use absolute imports from `@/`

### Architecture
- All API calls go through `/services`
- State management with Zustand
- Follow the repository pattern for data access
```

### Step 3: Track Mistakes

As you work, add mistakes to avoid:

```markdown
## Common Mistakes to Avoid

- ❌ Don't use `var` - always use `const` or `let`
- ❌ Don't forget to handle loading states
- ❌ Don't commit .env files
- ❌ Always use the `useCallback` pattern for event handlers
```

### Step 4: Add Useful Commands

```markdown
## Useful Commands

- Run tests: `npm test`
- Start dev server: `npm run dev`
- Build: `npm run build`
- Lint: `npm run lint`
- Database migration: `npm run db:migrate`
```

---

## Adding New Skills

### Example: Create a PR Review Skill

```bash
mkdir -p .claude/skills/pr-review
```

Create `.claude/skills/pr-review/SKILL.md`:

```markdown
# PR Review Skill

## Purpose
Review pull requests for code quality, security, and best practices.

## Trigger
Use when:
- User asks to review a PR
- Before merging code

## Instructions

### Step 1: Analyze Changes
1. Review the diff
2. Check for:
   - Breaking changes
   - Security issues
   - Performance concerns
   - Missing tests
   - Documentation updates needed

### Step 2: Provide Feedback
Format as:
- ✅ Good: [What's done well]
- ⚠️ Concern: [Potential issues]
- 🔴 Blocker: [Must fix before merge]

### Step 3: Summary
Provide overall assessment: Approve / Request Changes / Comment
```

---

## Session Workflow

### Starting a Session

1. Claude reads `CLAUDE.md` automatically
2. Start with plan mode for complex tasks (`shift+Tab`)
3. Be specific about what you want

### During the Session

1. Challenge Claude: "Prove this works"
2. Use subagents for heavy exploration
3. Monitor context usage

### Ending a Session

1. Run `/techdebt` to find issues
2. Run `/evaluate-session` to score
3. Update `CLAUDE.md` with learnings

---

## Resources

- [Claude Code Documentation](https://code.claude.com)
- [Extend Claude with Skills](https://code.claude.com/docs/skills)
- [Boris Cherny's Tips Thread](https://twitter.com/bcherny)

---

## License

MIT - Use this template freely for any project.
