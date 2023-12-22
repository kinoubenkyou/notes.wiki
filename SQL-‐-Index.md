Default index type is b-tree, which helps queries with `<`, `<=`, `=`, `>=`, `>` and thus also `BETWEEN`, `IN`, `IS NULL`, `IS NOT NULL`.

Multicolumn index reduces scan on:

1. columns having `=`, from most left
1. to the first column without `=`

For example, we have an index on `(a, b, c)` and a query condition `WHERE a = 1 AND b >= 2 AND c = 3`. The index:

1. reduce scan based on a and b constraints
2. then scan each entry in index for c constraint

B-tree index also helps queries with ordering. For example, index on `(a, b, c)` helps ordering starts with:

- `ORDER BY a`
- `ORDER BY a, b`
- `ORDER BY a, b, c`
- `ORDER BY a DESC`
- `ORDER BY a DESC, b DESC`
- `ORDER BY a DESC, b DESC, c DESC`

To know which columns to index, we shouldn't do premature optimization. Instead we should check production's statistic on which queries need to improve. Index on foreign keys usually helps where we query from joined tables.