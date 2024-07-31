3rd normal form requires non-key attributes to not depend on other non-key attributes.

Example:

|title*|author|author nationality|
|-|-|-|
|Clean Code|Robert C. Martin|US|

Normalize:

|title*|author|
|-|-|
|Clean Code|Robert C. Martin|

|author*|author nationality|
|-|-|
|Robert C. Martin|US|