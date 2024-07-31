2nd normal form requires non-key attributes to depend on the whole key, which means the combination of all key attributes.

Example:

|title*|format*|author|price|
|-|-|-|-|
|Clean Code|paperback|Robert C. Martin|46.99|
|Clean Code|kindle|Robert C. Martin|35.99|

Normalized:

|title*|format*|price|
|-|-|-|
|Clean Code|paperback|46.99|
|Clean Code|kindle|35.99|

|title*|author|
|-|-|
|Clean Code|Robert C. Martin|