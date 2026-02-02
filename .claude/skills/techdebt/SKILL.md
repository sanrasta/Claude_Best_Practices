# /techdebt - Find and Eliminate Code Duplication

> Run this at the end of every session to maintain code quality.

## Purpose

Scan the codebase for duplicated code, dead code, and technical debt. Report findings and offer to fix them.

## Trigger

Use when:
- Ending a coding session
- Before creating a PR
- After major refactoring
- User asks about code quality or duplication

## Instructions

### Step 1: Scan for Duplications

Search for:
1. **Exact duplicates**: Identical code blocks across files
2. **Near duplicates**: Similar logic with minor variations
3. **Dead code**: Unused functions, imports, variables
4. **TODO/FIXME comments**: Unaddressed technical debt markers

### Step 2: Categorize Findings

Group by severity:
- 🔴 **Critical**: Bugs or security issues
- 🟠 **High**: Significant duplication (3+ occurrences)
- 🟡 **Medium**: Moderate duplication (2 occurrences)
- 🟢 **Low**: Minor issues, style inconsistencies

### Step 3: Report Format

```markdown
## Technical Debt Report

### Summary
- Files scanned: X
- Issues found: Y
- Estimated cleanup time: Z minutes

### Critical Issues
1. [Description] - [File:Line]

### Duplications Found
1. [Pattern description]
   - Location 1: [file:line]
   - Location 2: [file:line]
   - Suggested fix: [Extract to shared utility]

### Dead Code
1. [Unused function/variable] - [File:Line]

### Recommendations
1. [Actionable recommendation]
```

### Step 4: Offer Fixes

For each issue, offer:
- Automatic fix (if safe)
- Manual fix with guidance
- Deferral with TODO comment

## Example Usage

```
User: /techdebt
Claude: Scanning codebase for technical debt...

## Technical Debt Report

### Summary
- Files scanned: 47
- Issues found: 12
- Estimated cleanup time: 25 minutes

### Duplications Found
1. **Error handling pattern** duplicated 4 times
   - src/api/users.ts:45
   - src/api/posts.ts:32
   - src/api/comments.ts:28
   - src/api/likes.ts:19
   - Suggested fix: Extract to `src/utils/errorHandler.ts`

Would you like me to fix these issues?
```

## Best Practices

1. Run `/techdebt` before every PR
2. Address critical issues immediately
3. Track medium/low issues in your backlog
4. Update CLAUDE.md with recurring patterns to prevent
