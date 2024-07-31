Normalization in relational database includes multiple steps to reduce data redundancy.

For example, with this initial database:

|title*|format*|tags|author|price|
|-|-|-|-|-|
|Clean Code|paperback|nonfiction, programming|Robert C. Martin|46.99|
|Clean Code|kindle|nonfiction, programming|Robert C. Martin|35.99|

1st normal form requires columns contain only single-value data.

In the example database, `tags` should be separated into rows:

|title*|format*|author|price|
|-|-|-|-|
|Clean Code|paperback|Robert C. Martin|46.99|
|Clean Code|kindle|Robert C. Martin|35.99|

|title*|tag*|
|-|-|
|Clean Code|nonfiction|
|Clean Code|programming|

2nd normal form requires non-key attributes to depend on the whole key, which means the combination of all key attributes.

In the example database, `author` only depends on `title`, which is just part of the key `title`-`format`. `author` should be separated to a table with only `title` as the key:

|title*|format*|price|
|-|-|-|
|Clean Code|paperback|46.99|
|Clean Code|kindle|35.99|

|title*|author|
|-|-|
|Clean Code|Robert C. Martin|

|title*|tag*|
|-|-|
|Clean Code|nonfiction|
|Clean Code|programming|


