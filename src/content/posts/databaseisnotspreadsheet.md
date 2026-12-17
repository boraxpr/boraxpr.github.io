---
title: 'A Database Is Not Excel: Why Breaking Single Source of Truth Always Costs You Twice'
published: 2026-12-17
tags: ["Architecture", "Database", "Tech Debt"]
---

A database is not Excel, and you cannot design it like a spreadsheet.

A database is a Single Source of Truth. Universities teach this in the first year or two, yet once people start working, most of them forget it completely. Even though I wasn't paying that much attention in class, I still remember the basics: Data Redundancy, Data Inconsistency, and Data Anomalies.

This is really about moving from **Feature Thinking** (how do I finish this ticket) to **End-to-End Thinking** across the entire SDLC, including long-term maintenance.

## From a Single Table to Distributed System Problems

The underlying failure mode is identical. It just scales up.

### Micro Level (Inside a Single Table)

The moment you cram everything into one table like Excel or create two columns to store the same fact, you have **Data Redundancy**. Every update has to touch two places. The moment someone forgets or only updates one side, the data breaks and you get **Data Inconsistency**.

Once your data falls out of sync, the three classic anomalies follow right behind it:
- **Update Anomaly:** Updating a value in one row misses the others, leaving the table contradicting itself.
- **Insertion Anomaly:** You cannot insert a new record without attaching unrelated data alongside it.
- **Deletion Anomaly:** Deleting one row accidentally wipes out unrelated information that happened to live on that same row.

### Macro Level (Across Systems)

These problems do not magically disappear when you split into microservices or connect APIs across systems. They just get ten times worse.

When two databases owned by two separate systems store the same fact, you are counting down to **Data Drift**. Most people thinking short-term assume they need a local copy of every related column from a third party inside their own database. What they actually build is a permanent verification burden. You never truly know if the data is fresh, and worse, you cannot predict the second-order effects when your business logic processes *new* input against *stale* data. That is how you create a spaghetti monster-day-one legacy by design.

Instead of building features, the team ends up writing batch reconciliation jobs to diff data across systems, or adding manual flags for someone to double-check, inventing brand-new manual work out of thin air.

## A Simple Rule

Do not copy data unless a hard technical constraint forces you to.

- If possible, fetch data on demand through APIs so the upstream system stays the Single Source of Truth.
- Microservices do not always require separate database servers. For a small team, running a single DB instance with separate schemas and strict ownership rules is far more practical than splitting DBs on day one and paying the distributed-systems tax (no ACID transactions, no SQL `JOIN`s, constant reconciliation).
- If copying is genuinely unavoidable-for example, a cold-tier Data Warehouse with no REST API, or strict rate limits - treat it as an explicit trade-off. Store only the fields you actually need, and use native sync tools like Azure Data Factory instead of writing a custom worker that creates more maintenance debt.

Every time someone says, "We can just pull a copy into our own database," remember it is not free. It is ongoing reconciliation and support work you will keep paying for as long as the system lives.