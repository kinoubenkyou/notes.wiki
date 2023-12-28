Cross-site request forgery (CSRF or XSRF) is the type of attacks where an user executes unwanted actions on web applications.

For example, a user clicks a button on an attacker's website, which actually submits a `<form>` as a malicious POST request to our website. If our website uses cookie-based authentication, the malicious request will be authenticated as browsers automatically include all cookies of the request's domain. This can also happen where authentication isn't required, such as sending from a protected network.

To prevent this, we can use Synchronizer Token Pattern or Double Submit Cookies approach.

In Synchronizer Token Pattern:

1. The server generates a token for each session and stores it

either

1. The client requests a `<form>` and the server responses one with an `<input>` (preferably hidden) containing the token
1. The client submit the form as POST request with body still containing the token

or

1. The client requests and the server responses the token
1. The client builds a POST request with a header containing the token and sends to the server

then

1. Server verify the token from the request with the one in its data store

||server store|request cookie|request header|request body|vulnerable|
|-|-|-|-|-|-|
||x|x| | |x|
|Synchronizer Token Pattern|x| |x| | |
|Synchronizer Token Pattern|x| | |x| |
|Double Submit Cookies| |x|x| | |
|Double Submit Cookies| |x| |x| |
|| | |x|x| |]

???