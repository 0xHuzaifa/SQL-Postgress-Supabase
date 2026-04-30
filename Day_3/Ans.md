---

# Section 1 — Learning Objectives

## Primary Goals

By the end of Day 3, the following skills were achieved:

* Understanding relational joins deeply
* Predicting join outputs before execution
* Understanding row matching behavior
* Implementing:

  * INNER JOIN
  * LEFT JOIN
  * RIGHT JOIN
  * FULL OUTER JOIN
  * CROSS JOIN
  * Self joins
* Understanding cardinality
* Reading execution plans using `EXPLAIN`
* Building multi-table activity timelines

---

# Section 2 — Core Concepts Learned

---

# 2.1 What a JOIN Actually Is

A join is not simply:

```text id="w7o13f"
"combining tables"
```

A join is:

> A row-matching operation between datasets based on a condition.

---

# 2.2 Internal Execution Model

Conceptually, PostgreSQL processes joins like:

```text id="k4r7hm"
FOR each row in table A:
    FOR each row in table B:
        IF join condition matches:
            return combined row
```

The query planner later optimizes this using:

- Hash Join
- Merge Join
- Nested Loop Join

But logically, all joins follow row matching behavior.

---

# 2.3 Cardinality

Before writing joins, cardinality must be understood.

---

## Relationship Types

| Relationship         | Type |
| -------------------- | ---- |
| user → profile       | 1:1  |
| team → subscriptions | 1:M  |
| users ↔ teams        | M:M  |

---

## Why Cardinality Matters

Cardinality affects:

- performance
- duplication
- analytics correctness
- row counts
- memory usage

---

# Section 3 — INNER JOIN

---

# 3.1 Query

```sql id="ygt6w3"
SELECT
  t.name,
  s.plan,
  s.status
FROM teams t
INNER JOIN subscriptions s
ON t.id = s.team_id;
```

---

# 3.2 What This Query Does

This query:

- starts from `teams`
- matches subscriptions using foreign keys
- returns only rows where relationship exists

---

# 3.3 Execution Flow

### Step 1

Read `teams`

### Step 2

Read `subscriptions`

### Step 3

Match rows where:

```sql id="pm94wo"
t.id = s.team_id
```

### Step 4

Return matched rows only

---

# 3.4 Outcome

- Teams without subscriptions disappear
- Only valid relationships remain

---

# Section 4 — LEFT JOIN

---

# 4.1 Query

```sql id="btpzy4"
SELECT
  t.name,
  s.id
FROM teams t
LEFT JOIN subscriptions s
ON t.id = s.team_id
WHERE s.id IS NULL;
```

---

# 4.2 Purpose

Find teams that do not have subscriptions.

---

# 4.3 Execution Flow

### Step 1

Return ALL rows from `teams`

### Step 2

Attempt matching rows in `subscriptions`

### Step 3

If no match exists:

- right-side columns become `NULL`

---

# 4.4 Why `WHERE s.id IS NULL`

This filters only unmatched rows.

Meaning:

- no subscription exists

---

# 4.5 Outcome

This query identifies:

- inactive teams
- onboarding gaps
- missing billing setups

Very common in SaaS analytics systems.

---

# Section 5 — RIGHT JOIN

---

# 5.1 Concept

RIGHT JOIN is the reverse of LEFT JOIN.

Returns:

- all rows from right table
- matching rows from left table

---

# 5.2 Industry Practice

RIGHT JOIN is less common because:

- harder to read
- LEFT JOIN is clearer and more standardized

Most production systems prefer LEFT JOIN.

---

# Section 6 — FULL OUTER JOIN

---

# 6.1 Query

```sql id="bnt7ul"
SELECT
  t.name,
  s.plan
FROM teams t
FULL OUTER JOIN subscriptions s
ON t.id = s.team_id;
```

---

# 6.2 Purpose

Return:

- all teams
- all subscriptions
- matched where possible

---

# 6.3 Outcome

Useful for:

- reconciliation systems
- migration comparisons
- auditing mismatches

---

# Section 7 — CROSS JOIN

---

# 7.1 Query

```sql id="6xkw41"
SELECT
  u.email,
  t.name
FROM users u
CROSS JOIN teams t;
```

---

# 7.2 What CROSS JOIN Does

Produces:

```text id="mwm5gb"
EVERY row from users × EVERY row from teams
```

---

# 7.3 Example

If:

- users = 3
- teams = 2

Result:

```text id="qvuzdh"
3 × 2 = 6 rows
```

---

# 7.4 Why CROSS JOIN Matters

Useful for:

- combinations
- scheduling systems
- simulations
- matrix generation

---

# 7.5 Risks

Accidental CROSS JOINs can create:

- millions of rows
- memory issues
- performance failures

---

# Section 8 — Self Join

---

# 8.1 Schema Update

```sql id="2l8ok0"
ALTER TABLE users
ADD COLUMN manager_id UUID REFERENCES users(id);
```

---

# 8.2 Purpose

Allows hierarchical relationships:

- employee → manager

---

# 8.3 Update Manager Relationship

```sql id="kt55ws"
UPDATE users
SET manager_id = (
  SELECT id FROM users
  WHERE email = 'user1@test.com'
)
WHERE email = 'user2@test.com';
```

---

# 8.4 Self Join Query

```sql id="f2ob7p"
SELECT
  e.email AS employee,
  m.email AS manager
FROM users e
LEFT JOIN users m
ON e.manager_id = m.id;
```

---

# 8.5 Execution Flow

### Alias Meaning

```text id="fcvfyk"
e = employee
m = manager
```

Same table used twice.

---

# 8.6 Outcome

Created hierarchical query relationships.

Used heavily in:

- org charts
- referral systems
- category trees
- threaded comments

---

# Section 9 — Execution Plans (EXPLAIN)

---

# 9.1 Query

```sql id="a4ezuv"
EXPLAIN
SELECT
  t.name,
  SUM(i.amount)
FROM teams t
JOIN subscriptions s
ON t.id = s.team_id
JOIN invoices i
ON s.id = i.subscription_id
GROUP BY t.name;
```

---

# 9.2 Purpose

Analyze:

- query execution
- scan types
- join strategy
- estimated cost

---

# 9.3 Concepts Observed

---

## Seq Scan

Sequential table scan.

Means:

- PostgreSQL reads entire table

---

## Hash Join

PostgreSQL creates hash map for fast matching.

Common for medium/large joins.

---

## Cost Estimates

Planner estimates:

- CPU work
- memory usage
- I/O cost

---

# 9.4 Outcome

Introduced performance-oriented SQL thinking.

---

# Section 10 — Mini Project: User Activity Timeline

---

# 10.1 Query

```sql id="3n3g4l"
SELECT
  u.email,
  t.name AS team_name,
  s.plan,
  i.amount,
  i.issued_at
FROM users u
JOIN membership m
ON u.id = m.user_id
JOIN teams t
ON t.id = m.team_id
JOIN subscriptions s
ON t.id = s.team_id
JOIN invoices i
ON s.id = i.subscription_id
ORDER BY i.issued_at DESC;
```

---

# 10.2 Purpose

Build a relational activity timeline showing:

- user
- team
- subscription
- invoice
- timestamp

---

# 10.3 Execution Flow

### Step 1

Users joined with memberships

### Step 2

Memberships joined with teams

### Step 3

Teams joined with subscriptions

### Step 4

Subscriptions joined with invoices

### Step 5

Results sorted by newest invoice

---

# 10.4 Outcome

Simulated:

- dashboard activity feed
- billing timeline
- analytics event stream

Very close to real production systems.

---

# Section 11 — Common Mistakes Learned

---

# 11.1 Missing Join Conditions

Bad example:

```sql id="b5vsgv"
FROM users, teams
```

Creates accidental CROSS JOIN.

---

# 11.2 Wrong Cardinality Assumptions

Incorrect joins can:

- duplicate revenue
- inflate analytics
- produce incorrect reports

---

# 11.3 LEFT JOIN Filtering Mistakes

Incorrect filtering after LEFT JOIN can accidentally turn it into INNER JOIN.

---

# 11.4 Using SELECT \*

Production systems should:

- select only needed columns
- reduce memory usage
- reduce network overhead

---

# Section 12 — Key Technical Learnings

By the end of Day 3:

---

## SQL Skills Acquired

- Deep understanding of joins
- Understanding relational execution
- Understanding row multiplication
- Reading execution plans
- Writing hierarchical self joins
- Building multi-table pipelines

---

## Engineering Mindset Acquired

Transitioned from:

```text id="1j9cnx"
"How do I combine tables?"
```

To:

```text id="2m7yvq"
"What relationships exist and how will row cardinality behave?"
```

---

# Section 13 — Final Outcome

At the completion of Day 3:

- Relational thinking improved significantly
- Query execution understanding deepened
- Multi-table analytical pipelines became understandable
- Join behavior became predictable
- Execution plan analysis was introduced

This day established the foundation for:

- query optimization
- indexing
- performance tuning
- advanced analytics
- scalable reporting systems
