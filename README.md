
## Project Overview

In this lab, I compared two NoSQL databases:

* MongoDB 
* Apache Cassandra (wide-column store)

I stored the same e-commerce dataset in both systems and executed similar queries to understand their differences.

---

## Schema

### MongoDB 

MongoDB allowed inserting data **without defining a schema first**.
This makes it very flexible and easy to use.

Best when data structure changes often and rapid development is needed

---

### Cassandra 

Cassandra required defining the schema **before inserting data**.
You must think about how data will be queried in advance.

Best when Data structure is stable and High performance and scalability are required

---

## Query Limitation — Cassandra 

When I tried this query in Cassandra:

```sql
SELECT * FROM orders WHERE customer = 'Alice';
```

I got an error:

> "Cannot execute this query as it might involve data filtering and thus may have unpredictable performance. If you want to execute this query despite the performance unpredictability, use ALLOW FILTERING"

---


Cassandra requires queries to use the **partition key**.

In this table:

* Partition key = `country`

So this works:

```sql
SELECT * FROM orders WHERE country = 'Cambodia';
```

But this fails:

```sql
SELECT * FROM orders WHERE customer = 'Alice';
```

Because Cassandra is optimized for fast distributed queries, not flexible filtering.

---

##  Use Cases — When to Use What?

### MongoDB 

* Social media apps
* E-commerce platforms
* Prototyping and startups

When flexibility matters

---

### Cassandra 

* Banking systems
* Large-scale analytics
* Logging and monitoring systems

When scalability and performance matter

---

