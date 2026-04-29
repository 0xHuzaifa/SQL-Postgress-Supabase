Day 2 is where you stop “writing queries” and start **composing data pipelines inside SQL**. The difference is readability, correctness, and scalability.

---

# 🚀 DAY 2 — Advanced SELECT & Query Composition

## 1) 🎯 Learning Objectives

By the end of today, you should be able to:

- Structure complex queries using **CTEs (`WITH`)**
- Use **subqueries (correlated & non-correlated)** intentionally—not randomly
- Apply **window functions** for ranking, trends, and time-based analysis
- Refactor messy SQL into **clean, production-grade queries**
- Write analytics queries directly on transactional data

---

# 2) 🧠 Key Concepts (Deep + Practical)

## 🔹 CTEs (`WITH`) — Your Primary Tool

CTEs are not just syntactic sugar. They are:

> A way to break complex logic into **named, testable steps**

### Example (Bad vs Good)

❌ Messy:

```sql
SELECT *
FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY team_id ORDER BY issued_at DESC) rn
  FROM invoices
) t
WHERE rn = 1;
```

✅ Clean:

```sql
WITH ranked_invoices AS (
  SELECT *,
         ROW_NUMBER() OVER (PARTITION BY subscription_id ORDER BY issued_at DESC) AS rn
  FROM invoices
)
SELECT *
FROM ranked_invoices
WHERE rn = 1;
```

👉 Think: **SQL = pipeline, not one giant statement**

---

## 🔹 Subqueries

### 1. Non-correlated (runs once)

```sql
SELECT *
FROM users
WHERE id IN (
  SELECT owner_id FROM teams
);
```

👉 Used for filtering with precomputed sets

---

### 2. Correlated (runs per row — expensive)

```sql
SELECT u.email,
       (SELECT COUNT(*)
        FROM memberships m
        WHERE m.user_id = u.id) AS team_count
FROM users u;
```

👉 Avoid when possible → replace with JOIN + GROUP BY

---

## 🔹 Window Functions (Critical for Analytics)

These do **calculations across rows without collapsing them**

---

### ROW_NUMBER()

```sql
ROW_NUMBER() OVER (PARTITION BY subscription_id ORDER BY issued_at DESC)
```

👉 Get latest invoice per subscription

---

### RANK()

```sql
RANK() OVER (ORDER BY total_spent DESC)
```

👉 Rank customers (ties allowed)

---

### LAG()

```sql
LAG(amount) OVER (PARTITION BY subscription_id ORDER BY issued_at)
```

👉 Compare current vs previous invoice

---

# 3) 🛠️ Hands-On Tasks (Production-Oriented)

Use your existing schema (`users`, `teams`, `memberships`, `subscriptions`, `invoices`)

---

## Task 1 — Latest Invoice per Subscription

👉 Requirement:
Get the most recent invoice for each subscription

---

## Task 2 — Total Revenue per Team

```sql
JOIN → subscriptions → invoices
GROUP BY team
```

---

## Task 3 — User Team Count

👉 Replace correlated subquery with optimized JOIN

---

## Task 4 — Detect Payment Trends

Use:

- `LAG()` to compare invoice amounts
- Identify increasing/decreasing patterns

---

## Task 5 — Rewrite a Messy Query

Take:

```sql
SELECT t.name, SUM(i.amount)
FROM teams t
JOIN subscriptions s ON t.id = s.team_id
JOIN invoices i ON s.id = i.subscription_id
GROUP BY t.name;
```

Refactor into:

- CTE 1 → invoices joined
- CTE 2 → aggregation
- final SELECT

👉 Focus: readability > brevity

---

# 4) 🧪 Mini Project — Analytics Queries

---

## 💰 1. Top Paying Customers (Last 30 Days)

### Goal:

Find top teams by revenue

---

### Production Query

```sql
WITH recent_invoices AS (
  SELECT i.*
  FROM invoices i
  WHERE i.issued_at >= NOW() - INTERVAL '30 days'
),
team_revenue AS (
  SELECT s.team_id,
         SUM(i.amount) AS total_revenue
  FROM recent_invoices i
  JOIN subscriptions s ON s.id = i.subscription_id
  GROUP BY s.team_id
),
ranked AS (
  SELECT t.name,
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

## ⚠️ 2. Churn Risk Users

### Idea:

Users whose subscriptions are:

- `past_due` OR
- no recent invoices

---

### Query

```sql
WITH inactive_subscriptions AS (
  SELECT s.*
  FROM subscriptions s
  LEFT JOIN invoices i
    ON s.id = i.subscription_id
    AND i.issued_at >= NOW() - INTERVAL '30 days'
  WHERE i.id IS NULL
     OR s.status = 'past_due'
),
at_risk_users AS (
  SELECT DISTINCT m.user_id
  FROM inactive_subscriptions s
  JOIN memberships m ON m.team_id = s.team_id
)
SELECT u.email
FROM at_risk_users a
JOIN users u ON u.id = a.user_id;
```

---

# 5) ⚠️ Common Mistakes (Serious Ones)

### ❌ Using correlated subqueries everywhere

→ kills performance

---

### ❌ Not using CTEs

→ unreadable, unmaintainable SQL

---

### ❌ Confusing GROUP BY with window functions

- GROUP BY → collapses rows
- Window → keeps rows

---

### ❌ No filtering early

→ scanning unnecessary data

---

### ❌ Writing “clever” SQL instead of readable SQL

→ future you will hate you

---

# 6) ✅ Expected Outcomes

By end of Day 2, you should:

### Technical

- Write multi-step queries using CTEs
- Use window functions confidently
- Replace subqueries with joins when needed
- Build analytics queries from transactional data

---

### Engineering Mindset

- Think in **data transformations**
- Optimize for **clarity first, performance second**
- Understand **query execution impact**

---

# 🔥 Final Reality Check

If you can:

- Explain why a CTE improves readability
- Use `ROW_NUMBER()` without guessing
- Build “Top customers last 30 days” from scratch

👉 You’re already ahead of most developers.


