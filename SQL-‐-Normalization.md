Normalization in relational database includes multiple steps to reduce data redundancy.

For example, with this initial database:

|title*|format*|tags|author|price|author nationality|
|-|-|-|-|-|-|
|Clean Code|paperback|nonfiction, programming|Robert C. Martin|46.99|US|
|Clean Code|kindle|nonfiction, programming|Robert C. Martin|35.99|US|

1st normal form requires columns contain only single-value data.

In the example database, `tags` should be separated into rows:

|title*|format*|author|price|author nationality|
|-|-|-|-|-|
|Clean Code|paperback|Robert C. Martin|46.99|US|
|Clean Code|kindle|Robert C. Martin|35.99|US|

|title*|tag*|
|-|-|
|Clean Code|nonfiction|
|Clean Code|programming|

2nd normal form requires non-key attributes to depend on the whole key, which means the combination of all key attributes.

In the example database, `author` and `author nationality` only depend on `title`, which is just part of the key `title`-`format`. They should be separated to a table with only `title` as the key:

|title*|format*|price|
|-|-|-|
|Clean Code|paperback|46.99|
|Clean Code|kindle|35.99|

|title*|author|author nationality|
|-|-|-|
|Clean Code|Robert C. Martin|US|

|title*|tag*|
|-|-|
|Clean Code|nonfiction|
|Clean Code|programming|

3rd normal form requires non-key attributes to not depend on other non-key attributes.

In the example database, `author nationality` depends on `author`. They should be separated to another table:

|title*|format*|price|
|-|-|-|
|Clean Code|paperback|46.99|
|Clean Code|kindle|35.99|

|title*|author*|
|-|-|
|Clean Code|Robert C. Martin|

|author*|author nationality|
|-|-|
|Robert C. Martin|US|

|title*|tag*|
|-|-|
|Clean Code|nonfiction|
|Clean Code|programming|