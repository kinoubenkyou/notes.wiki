Cross-site request forgery (CSRF or XSRF) is the type of attacks where an user executes unwanted actions on web applications.

For example, a user clicks a button on an attacker's website, which actually submits a `<form>` as a malicious POST request to our website. If our website uses cookie-based authentication, the malicious request will be authenticated as browsers automatically include all cookies of the request's domain. This can also happen where authentication isn't required, such as sending from a protected network.

To prevent this, we need a token to verify that the request is sent by our client. There are two approaches.

In Synchronizer Token Pattern, the server generates and stores a token for each session. When the client requests a `<form>` to submit later, the token is included as an `<input>` (preferably hidden). This puts the token in the POST request body, which attackers cannot do the same for their `<form>` because they don't know the token. The token is verified with the one the server stored to prevent the attack.

Beside request body, the token can also be included in request headers, by Ajax or Fetch API for example, as attackers also cannot set request headers through HTML `<form>`.

In Double Submit Cookies, the server also generates a token for each session but doesn't store it. Instead the client get it through cookies when a session starts. The token still has to be included in request body or request headers to prove that the POST request isn't intended by the attacker. The server verifies the token with the one in cookies instead of its data store.


||server store|request cookie|request header|request body|vulnerable|
|-|-|-|-|-|-|
||x|x| | |x|
|Synchronizer Token Pattern|x| |x| | |
|Synchronizer Token Pattern|x| | |x| |
|Double Submit Cookies| |x|x| | |
|Double Submit Cookies| |x| |x| |
|| | |x|x| |]

???