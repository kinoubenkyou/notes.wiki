SQL Injection is the type of attacks where SQL queries are modified through user inputs to become malicious.

For example, the server create an SQL string with:

```python
"SELECT * FROM items WHERE owner_id = " + user_id + " AND name = '" + user_input + "';"
```

Users should only be able to filter their own items with `user_input`, and shouldn't find other users' item because `user_id` provided by the server. However, an attacker can input `' OR 'a' = 'a` and the query is created as:

```sql
SELECT * FROM items WHERE owner_id = 0 AND name = '' OR 'a' = 'a';
```

The WHERE clause always resolves to `TRUE` and the attacker gets all data regardless of `user_id`.

To prevent this, query should be made through Stored Procedures or Prepared Statements. Both approaches allow calling with parameters and are implemented to escape the parameters by themselves.

Stored Procedures are predefined SQL statements at databases, while Prepared Statements are interfaces that are called with statements and parameters separatedly at servers.

Web frameworks usually include an Object Relational Mapper (ORM), which maps databases' data with servers' model objects, and are implemented already with security measures.