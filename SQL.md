# SQL Examples

Learn SQL concepts with examples demonstrating querying, data manipulation, and analysis patterns. Examples aim for ANSI SQL but always note dialect differences.

## Example Sets

*   **[Basic Examples](../blob/main/SQL/basic-examples.md):**
    *   **Covers:** Core DML/DDL (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `CREATE TABLE`), filtering (`WHERE`), joins (`INNER`, `LEFT`), aggregation (`GROUP BY`, `HAVING`), subqueries, Common Table Expressions (CTEs with `WITH`), basic window functions (ranking, `LAG`/`LEAD`), `CASE WHEN` logic, and `NULL` handling (`COALESCE`, `IS NULL`).
    *   **View:** [SQL/basic-examples.md](../blob/main/SQL/basic-examples.md)

*   **[Advanced Examples](../blob/main/SQL/advanced-examples.md):**
    *   **Covers:** Recursive CTEs (for hierarchies/graphs), pivoting and unpivoting data (rows to columns and vice versa), sessionization (grouping user events), cohort analysis (retention tracking), querying complex types (JSON, arrays with functions like `UNNEST`), and built-in statistical functions (`STDDEV`, `PERCENTILE`). Also mentions concepts like advanced indexing, materialized views, and stored procedures.
    *   **View:** [SQL/advanced-examples.md](../blob/main/SQL/advanced-examples.md)

## Snippets

Individual SQL script files corresponding to the examples can be found in the [SQL/snippets/](../tree/main/SQL/snippets) directory of the repository. These are listed in the `llm.json` index file.