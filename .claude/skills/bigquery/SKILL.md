# BigQuery Analytics Skill

> Use Claude for data and analytics queries directly in your coding session.

## Purpose

Execute BigQuery queries using the `bq` CLI to pull and analyze metrics on the fly without leaving your development environment.

## Prerequisites

- Google Cloud SDK installed
- `bq` CLI configured with appropriate credentials
- Access to relevant BigQuery datasets

## Trigger

Use when:
- User asks about metrics, analytics, or data
- Need to verify data for a feature
- Debugging data-related issues
- Generating reports

## Instructions

### Step 1: Understand the Query

Parse the user's request and identify:
- Target dataset/table
- Metrics needed
- Time range
- Filters or groupings

### Step 2: Construct the Query

```sql
-- Example: Daily active users last 7 days
SELECT
  DATE(timestamp) as date,
  COUNT(DISTINCT user_id) as daily_active_users
FROM `project.dataset.events`
WHERE timestamp >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
GROUP BY date
ORDER BY date DESC
```

### Step 3: Execute via bq CLI

```bash
bq query --use_legacy_sql=false '
  SELECT ...
'
```

### Step 4: Format Results

Present results in a readable format:
- Tables for structured data
- Charts description for visual data
- Key insights highlighted

## Common Queries

### User Metrics
```sql
-- Daily active users
-- Weekly retention
-- User growth rate
```

### Performance Metrics
```sql
-- API latency percentiles
-- Error rates
-- Request volume
```

### Business Metrics
```sql
-- Conversion rates
-- Revenue trends
-- Feature adoption
```

## Example Usage

```
User: How many users signed up last week?

Claude: Let me query that for you.

Running: bq query --use_legacy_sql=false '
  SELECT COUNT(*) as signups
  FROM `project.analytics.users`
  WHERE created_at >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
'

Result: 1,247 new users signed up in the last 7 days.

Breakdown by day:
| Date       | Signups |
|------------|---------|
| 2026-02-01 | 203     |
| 2026-01-31 | 189     |
| 2026-01-30 | 176     |
| ...        | ...     |
```

## Best Practices

1. Always use `--use_legacy_sql=false` for standard SQL
2. Limit results when exploring: `LIMIT 100`
3. Use parameterized queries for dynamic values
4. Cache frequent queries in CLAUDE.md for reuse
