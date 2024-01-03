Cross-site request forgery (CSRF or XSRF) is the type of attacks where users unintentionally send malicious requests to servers.

For example, a user clicks a disguised button on an attacker's website, which submits a malicious `<form>`, such as changing password, to another website.

To prevent this, a token is generated for each session and stored in the server (Synchronizer Token Pattern approach) or in the client's cookies (Double Submit Cookies approach). The token is included in request bodies (as `<form>`'s `<input>`) or headers (by Ajax, Fetch API) so the server can verify it with the stored one.

||server data store|request cookie|request header|request body|vulnerable|
|-|-|-|-|-|-|
||x|x| | |x|
|Synchronizer Token Pattern|x| |x| | |
|Synchronizer Token Pattern|x| | |x| |
|Double Submit Cookies| |x|x| | |
|Double Submit Cookies| |x| |x| |

Storing the token in cookies helps reduce cost for the server, but attackers might be able to set the cookies through other vulnerabilities, such as Exploiting Subdomains or Man-in-the-middle HTTP Connection.