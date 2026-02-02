# Ticket Performance Evaluation

You are evaluating the performance of a completed ticket session. Review the ticket's full history including content, updates, and activity log to calculate a performance score.

## Evaluation Criteria

Score each criterion from 0-100, then calculate the weighted average:

### 1. Spec Stability (25% weight)
How stable were the requirements throughout the session?
- **100**: No changes to original spec
- **75**: Minor clarifications only
- **50**: Moderate scope adjustments
- **25**: Significant spec rewrites
- **0**: Complete pivot from original requirements

### 2. First-Attempt Accuracy (25% weight)
Did the agent understand and execute correctly on first attempt?
- **100**: Correct approach from the start
- **75**: Minor adjustments needed
- **50**: Significant rework required
- **25**: Multiple failed attempts
- **0**: Had to completely restart

### 3. Code Quality (25% weight)
How production-ready is the delivered code?
- **100**: Production-ready, well-documented, tested
- **75**: Minor improvements needed
- **50**: Needs refactoring before production
- **25**: Significant quality issues
- **0**: Unusable output

### 4. Context Efficiency (25% weight)
How efficiently was the context window used?
- **100**: Minimal context, focused queries
- **75**: Good context management
- **50**: Some unnecessary exploration
- **25**: Excessive context usage
- **0**: Context wasted on irrelevant tasks

## Output Format

```markdown
## Session Evaluation: [Session ID/Date]

### Scores
| Criterion | Score | Weight | Weighted |
|-----------|-------|--------|----------|
| Spec Stability | X | 25% | X |
| First-Attempt Accuracy | X | 25% | X |
| Code Quality | X | 25% | X |
| Context Efficiency | X | 25% | X |
| **Total** | | | **X** |

### Summary
[Brief summary of session performance]

### Learnings to Add to CLAUDE.md
1. [Learning 1]
2. [Learning 2]

### Recommendations
1. [Recommendation for future sessions]
```

## Usage

Run at the end of each session:
```
/evaluate-session
```

Or evaluate a specific ticket:
```
/evaluate-session TICKET-123
```
