Cross-site request forgery (CSRF or XSRF) is the type of attacks where an user executes unwanted actions on web applications.

For example, a user clicks a button on an attacker's website, which actually submits a `<form>` as a malicious request to our website. If our website uses cookie-based authentication, the malicious request will be authenticated as browsers automatically include all cookies of the request's domain. This can also happen where authentication isn't required, such as sending from a protected network.

To prevent this, we can use Synchronizer Token Pattern or Double Submit Cookies approach.

In Synchronizer Token Pattern:

1. The client starts a session
1. The server generates and stores a token

then either

3. The client requests a `<form>` and the server responses one with an `<input>` (preferably hidden) containing the token
4. The client submit the form as request with the body still containing the token

or

3. The client requests and the server responses the token
4. The client builds a request with a header containing the token and sends to the server

then

5. Server verify the token from the request with the one in its data store

In Double Submit Cookies:

1. The client starts a session with a request
2. The server generates a token and include it in response cookies

then either

3. The client requests a `<form>` and the server responses one with an `<input>` (preferably hidden) containing the token
4. The client submit the form as request with both the body and the cookies containing the token

or

3. The client builds a request with a header copying the token from the cookies and sends to the server

then

5. Server verify the token from the request cookies with the one in the body or the headers

||server store|request cookie|request header|request body|vulnerable|
|-|-|-|-|-|-|
||x|x| | |x|
|Synchronizer Token Pattern|x| |x| | |
|Synchronizer Token Pattern|x| | |x| |
|Double Submit Cookies| |x|x| | |
|Double Submit Cookies| |x| |x| |
|| | |x|x| |]

In both approaches, the token has to be included in the request body or the headers to prove that the request is intended by the user, because attackers cannot do this with their `<form>`. They cannot access the server or our domain's cookies from their domain on the client, so they don't know the token. Request headers also cannot be set through `<form>`.

Synchronizer Token Pattern stores the token on the server while Double Submit Cookies stores it on the client's cookies. The later doesn't cost the server storage but the cookies might be set by attackers through other vulnerabilities, such as Exploiting Subdomains or Man-in-the-middle HTTP Connection.

Verifying token in the headers with one in the body would require the request to have a body, which requests with DELETE method shouldn't have.