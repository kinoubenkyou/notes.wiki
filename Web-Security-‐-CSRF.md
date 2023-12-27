Cross-site request forgery (CSRF or XSRF) is the type of attacks where an user executes unwanted actions on web applications.

For example, a user clicks a button on an attacker's website, which submits a form with malicious POST request to our website. If our website uses cookie-based authentication, the malicious request will be authenticated as browsers automatically include all cookies of the request's domain. This can also happen where authentication isn't required, such as sending from a protected network.

To prevent this, we need a token to verify that the request is sent by our client. ???


---


Attackers cannot set request headers through their HTML `<form>`. They also don't know the token so cannot include it in the request body.


---


There several places for the token:

||server store|request cookie|request header|request body|vulnerable|
|-|-|-|-|-|-|
||x|x| | |x|
|Synchronizer Token Pattern|x| |x| | |
|Synchronizer Token Pattern|x| | |x| |
|Double Submit Cookies| |x|x| | |
|Double Submit Cookies| |x| |x| |
|| | |x|x| |

Using server store and request cookie is vulnerable because cookies are automatically included and should match server store for intended requests.
