# Databases & SQL - Exit Exam Notes

## 1. Normalization Forms
- **1NF**: Atomic values, no repeating groups
- **2NF**: 1NF + no partial dependency (all non-key attributes depend on whole primary key)
- **3NF**: 2NF + no transitive dependency
- **BCNF**: Every determinant is a candidate key

## 2. Relational Algebra (High Frequency)
- **Selection (σ)**: Filters rows
- **Projection (π)**: Filters columns
- **Join (⋈)**: Combines tables based on condition
- **Union (∪)**, **Intersection (∩)**, **Difference (−)**

## 3. SQL Essentials
- `SELECT`, `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`
- `INNER JOIN` vs `LEFT JOIN` vs `RIGHT JOIN`
- `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`
- **ACID Properties**: Atomicity, Consistency, Isolation, Durability

## 4. Quick Review Questions
- [ ] Difference between DROP, DELETE, and TRUNCATE?
- [ ] What is a functional dependency?
- [ ] Explain the difference between a clustered and non-clustered index.