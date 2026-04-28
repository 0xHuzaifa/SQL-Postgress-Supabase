# Day 1 — PostgreSQL + Supabase + Data Modeling (Production Mindset)

## Overview

Day 1 was not just about installing PostgreSQL. The real objective was to:

* Think in **relational models**, not just tables
* Understand **data integrity and constraints**
* Design a **production-ready schema (3NF)**
* Execute a full **data flow from user → invoice**

---

# 1. Environment Setup

## 1.1 Running PostgreSQL with Docker

We used Docker to run PostgreSQL in a production-like isolated environment.

```bash
docker run --name postgres-dev \
  -e POSTGRES_PASSWORD=postgres \
  -p 5432:5432 \
  -d postgres:15
```

Verify container:

```bash
docker ps
```

---

## 1.2 Connecting to PostgreSQL

Instead of installing `psql` locally, we used the container directly:

```bash
docker exec -it postgres-dev psql -U postgres
```

---

## 1.3 Creating Database

```sql
CREATE DATABASE saas_dev;
\c saas_dev
```

---

## 1.4 Supabase Setup

* Created a project
* Used SQL Editor for running queries
* Treated it as a **cloud production environment**

---

# 2. Core Data Modeling Mindset

## Key Principle

We are NOT designing tables.
We are designing **relationships between entities**.

---

## Identified Entities

* Users
* Teams
* Memberships (join table)
* Subscriptions
* Invoices

---

## Relationships

* A user can belong to multiple teams

* A team can have multiple users
  → Many-to-many → requires **join table**

* A team has subscriptions → one-to-many

* A subscription has invoices → one-to-many

---

# 3. Normalization (3NF)

We ensured:

* No duplicate data
* No unnecessary derived fields
* Each column depends only on the primary key

---

# 4. Schema Design

## Enable UUID Support

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
```

---

## Users

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email TEXT UNIQUE NOT NULL,
  full_name TEXT,
  created_at TIMESTAMP DEFAULT now()
);
```

---

## Teams

```sql
CREATE TABLE teams (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  owner_id UUID REFERENCES users(id) ON DELETE CASCADE,
  created_at TIMESTAMP DEFAULT now()
);
```

---

## Memberships (Join Table)

```sql
CREATE TABLE memberships (
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  team_id UUID REFERENCES teams(id) ON DELETE CASCADE,
  role TEXT CHECK (role IN ('admin', 'member')) DEFAULT 'member',
  joined_at TIMESTAMP DEFAULT now(),
  PRIMARY KEY (user_id, team_id)
);
```

---

## Subscriptions

```sql
CREATE TABLE subscriptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  team_id UUID REFERENCES teams(id) ON DELETE CASCADE,
  plan TEXT NOT NULL,
  status TEXT CHECK (status IN ('active', 'canceled', 'past_due')),
  start_date DATE,
  end_date DATE
);
```

---

## Invoices

```sql
CREATE TABLE invoices (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  subscription_id UUID REFERENCES subscriptions(id) ON DELETE CASCADE,
  amount NUMERIC(10,2) NOT NULL,
  status TEXT CHECK (status IN ('paid', 'unpaid', 'failed')),
  issued_at TIMESTAMP DEFAULT now()
);
```

---

# 5. Data Flow Execution (End-to-End)

## Step 1 — Create User

```sql
INSERT INTO users (email, full_name)
VALUES ('huzaifa@gmail.com', 'Huzaifa')
RETURNING id;
```

---

## Issue Faced

Error:

```
duplicate key value violates unique constraint "users_email_key"
```

### Meaning:

* Email must be unique
* User already exists

---

## Correct Approach

Fetch existing user:

```sql
SELECT id FROM users WHERE email = 'huzaifa@gmail.com';
```

---

## Upsert Pattern (Production-Level)

```sql
WITH inserted AS (
  INSERT INTO users (email, full_name)
  VALUES ('huzaifa@gmail.com', 'huzaifa')
  ON CONFLICT (email)
  DO NOTHING
  RETURNING id
)
SELECT id FROM inserted
UNION
SELECT id FROM users WHERE email = 'huzaifa@gmail.com';
```

---

## Step 2 — Create Team

```sql
INSERT INTO teams (name, owner_id)
VALUES ('My SaaS Team', 'USER_ID')
RETURNING id;
```

---

## Step 3 — Add Membership

```sql
INSERT INTO memberships (user_id, team_id, role)
VALUES ('USER_ID', 'TEAM_ID', 'admin');
```

---

## Step 4 — Create Subscription

```sql
INSERT INTO subscriptions (team_id, plan, status, start_date)
VALUES ('TEAM_ID', 'pro', 'active', CURRENT_DATE)
RETURNING id;
```

---

## Step 5 — Create Invoice

```sql
INSERT INTO invoices (subscription_id, amount, status)
VALUES ('SUBSCRIPTION_ID', 29.99, 'paid');
```

---

# 6. Why Membership is Separate

## Core Reason

Because:

* A user can join multiple teams
* A team can have multiple users

This is a **many-to-many relationship**

---

## Why Not Store Inside Teams?

You would lose:

* flexibility
* role management
* scalability
* query simplicity

---

## Real-World Analogy

* User = person
* Team = company
* Membership = employment contract

The relationship must be stored separately.

---

# 7. Validation Queries

```sql
SELECT * FROM users;
SELECT * FROM teams;
SELECT * FROM memberships;
SELECT * FROM subscriptions;
SELECT * FROM invoices;
```

---

# 8. Key Learnings

## Technical

* How to run PostgreSQL in Docker
* How to connect using `psql`
* How to design relational schemas
* How to enforce constraints
* How to handle unique conflicts

---

## Conceptual

* Think in relationships, not tables
* Use join tables for many-to-many
* Data integrity > convenience
* SQL is state-dependent

---

# 9. Common Mistakes Avoided

* Storing arrays/JSON for relationships ❌
* Skipping foreign keys ❌
* Ignoring constraints ❌
* Duplicating data ❌

---

# 10. Final Outcome

By the end of Day 1:

* You built a **production-grade schema**
* You executed a **full SaaS data flow**
* You handled **real database errors**
* You understood **why systems are designed this way**

---

# Next Step

Move to:

**Day 2 — Advanced SELECTs, JOINs, and querying real relationships**
