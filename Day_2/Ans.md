# Day 2 — Advanced SELECT & Query Composition (Execution Documentation)

## Overview

Day 2 focused on moving from basic querying to **production-grade SQL composition**.
The goal was not just to write queries, but to:

- Think in **data pipelines**
- Structure queries using **CTEs**
- Apply **window functions for analytics**
- Transform raw transactional data into **meaningful insights**

---

# 1. Data Preparation (Foundation for Analytics)

Before performing advanced queries, realistic relational data was created.

---

## 1.1 Insert Users

```sql
INSERT INTO users(email, full_name)
VALUES
('user1@test.com', 'User 1'),
('user2@test.com', 'User 2'),
('user3@test.com', 'User 3');
```

### Purpose:

- Create base entities for relationships

---

## 1.2 Insert Teams (Data-driven Insert)

```sql
INSERT INTO teams(name, owner_id)
SELECT 'Team A', id FROM users WHERE email = 'user1@test.com';

INSERT INTO teams(name, owner_id)
SELECT 'Team B', id FROM users WHERE email = 'user2@test.com';
```

### What Happens:

1. Query fetches `id` from users
2. Combines it with static value `'Team A'` / `'Team B'`
3. Inserts into `teams`

### Outcome:

- Teams are correctly linked to owners via foreign keys

---

## 1.3 Insert Membership (Many-to-Many Relationship)

```sql
INSERT INTO membership(user_id, team_id, role)
SELECT u.id, t.id, 'member'
FROM users u, teams t
WHERE u.email = 'user1@test.com' AND t.name = 'Team A';
```

### What Happens:

1. Cross join between users and teams
2. Filter selects specific user + team
3. Extracts IDs
4. Inserts relationship

### Outcome:

- User is linked to team with role
- Demonstrates many-to-many via join table

---

## 1.4 Insert Subscriptions (Bulk Insert)

```sql
INSERT INTO subscriptions(team_id, plan, status, start_date)
SELECT id, 'pro', 'active', CURRENT_DATE FROM teams;
```

### What Happens:

- For each team → create one subscription

### Outcome:

- One-to-many: team → subscription established

---

## 1.5 Insert Invoices (Time-based Data)

```sql
INSERT INTO invoices(subscription_id, amount, status, issued_at)
SELECT id, 20 + (RANDOM()*50), 'paid', NOW() - INTERVAL '10 days'
FROM subscriptions;

INSERT INTO invoices(subscription_id, amount, status, issued_at)
SELECT id, 30 + (RANDOM()*50), 'paid', NOW() - INTERVAL '2 days'
FROM subscriptions;
```

### What Happens:

- Generates:
  - Older invoices (10 days ago)
  - Recent invoices (2 days ago)

- Uses randomness for realistic amounts

### Outcome:

- Time-series dataset created
- Enables analytics and trend queries

---

# 2. Window Functions (ROW_NUMBER)

## Query

```sql
SELECT
  subscription_id,
  amount,
  issued_at,
  ROW_NUMBER() OVER (
    PARTITION BY subscription_id
    ORDER BY issued_at DESC
  ) AS rn
FROM invoices;
```

---

## Execution Breakdown

1. Group rows by `subscription_id`
2. Sort each group by `issued_at DESC`
3. Assign row numbers:
   - 1 → latest
   - 2 → older

---

## Outcome

- Each subscription now has ordered invoice history
- Enables selection of latest records

---

## CTE Version

```sql
WITH ranked AS (
  SELECT *,
         ROW_NUMBER() OVER (
           PARTITION BY subscription_id
           ORDER BY issued_at DESC
         ) AS rn
  FROM invoices
)
SELECT *
FROM ranked
WHERE rn = 1;
```

### Outcome:

- Extracts **latest invoice per subscription**
- Demonstrates clean query structuring

---

# 3. Aggregation (Revenue Calculation)

## Query

```sql
SELECT
  t.name,
  SUM(i.amount) AS total_revenue
FROM teams t
JOIN subscriptions s ON t.id = s.team_id
JOIN invoices i ON s.id = i.subscription_id
GROUP BY t.name;
```

---

## Execution Flow

1. Join teams → subscriptions → invoices
2. Combine relational data into one dataset
3. Group by team name
4. Sum invoice amounts

---

## Outcome

- Total revenue per team calculated
- Demonstrates relational joins + aggregation

---

## CTE Refactor

```sql
WITH invoice_data AS (
  SELECT
    t.id AS team_id,
    t.name,
    i.amount
  FROM teams t
  JOIN subscriptions s ON t.id = s.team_id
  JOIN invoices i ON s.id = i.subscription_id
),
team_totals AS (
  SELECT
    name,
    SUM(amount) AS total_revenue
  FROM invoice_data
  GROUP BY name
)
SELECT *
FROM team_totals;
```

---

## Outcome

- Query broken into logical steps:
  - Data collection
  - Aggregation

- Improved readability and maintainability

---

# 4. Trend Analysis (LAG Function)

## Query

```sql
SELECT
  subscription_id,
  amount,
  issued_at,
  LAG(amount) OVER (
    PARTITION BY subscription_id
    ORDER BY issued_at
  ) AS previous_amount
FROM invoices;
```

---

## Execution Flow

1. Group by subscription
2. Sort by time (old → new)
3. Fetch previous row value

---

## Outcome

- Compare current vs previous invoice
- Enables:
  - growth detection
  - decline detection

---

# 5. Mini Project — Top Paying Customers

## Query

```sql
WITH recent_invoices AS (
  SELECT *
  FROM invoices
  WHERE issued_at >= NOW() - INTERVAL '30 days'
),
team_revenue AS (
  SELECT
    s.team_id,
    SUM(i.amount) AS total_revenue
  FROM recent_invoices i
  JOIN subscriptions s ON s.id = i.subscription_id
  GROUP BY s.team_id
),
ranked AS (
  SELECT
    t.name,
    tr.total_revenue,
    RANK() OVER (ORDER BY tr.total_revenue DESC) AS rank
  FROM team_revenue tr
  JOIN teams t ON t.id = tr.team_id
)
SELECT *
FROM ranked
WHERE rank <= 5;
```

---

## Execution Pipeline

### Step 1 — Filter Data

- Only last 30 days invoices

### Step 2 — Aggregate

- Sum revenue per team

### Step 3 — Rank

- Apply ranking using window function

### Step 4 — Filter Top Results

- Return top 5 teams

---

## Outcome

- Identified highest revenue-generating teams
- Demonstrates full analytics pipeline

---

# 6. Mini Project — Churn Risk Users

## Query

```sql
WITH inactive AS (
  SELECT s.*
  FROM subscriptions s
  LEFT JOIN invoices i
    ON s.id = i.subscription_id
    AND i.issued_at >= NOW() - INTERVAL '30 days'
  WHERE i.id IS NULL
     OR s.status = 'past_due'
),
users_at_risk AS (
  SELECT DISTINCT m.user_id
  FROM inactive s
  JOIN membership m ON m.team_id = s.team_id
)
SELECT u.email
FROM users_at_risk a
JOIN users u ON u.id = a.user_id;
```

---

## Execution Flow

### Step 1 — Identify Inactive Subscriptions

- No recent invoices OR past_due status

### Step 2 — Map to Users

- Find users linked via memberships

### Step 3 — Return Emails

- Output final user list

---

## Outcome

- Identified users likely to churn
- Demonstrates real-world business logic in SQL

---

# 7. Key Learnings

## Technical Skills

- Writing structured queries using CTEs
- Using window functions for analytics
- Performing multi-table joins
- Converting raw data into insights

---

## Engineering Mindset

- SQL is a **data pipeline**, not just a query
- Always separate logic into stages
- Prefer readability over cleverness
- Use set-based operations instead of loops

---

# 8. Common Mistakes Avoided

- Overusing subqueries instead of joins
- Writing unreadable nested queries
- Ignoring time-based filtering
- Not structuring queries with CTEs

---

# 9. Final Outcome

By the end of Day 2:

- You can write **multi-step analytical queries**
- You understand **how queries execute internally**
- You can build **real-world business insights using SQL**
- You transitioned from:

  ❌ Writing queries
  → ✅ Designing query systems

---
