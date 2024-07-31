Rowset pagination queries with `OFFSET @page_size * (@page_number - 1) LIMIT @page_size`.

When `@page_number` is large the query is slow because `OFFSET` makes the database reads through each records.

Keyset pagination queries with `WHERE id > @current_page_last_id LIMIT @page_size`.

This requires an index that allows the database to jumps to `@current_page_last_id`.

Keyset approach can be used for next/previous page navigation, specific page requires rowset approach.