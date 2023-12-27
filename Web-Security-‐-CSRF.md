Cross-site request forgery (CSRF or XSRF) is the type of attacks where an user executes unwanted actions on web applications.

For example, a user clicks a link on an attacker's website, which is actually a malicious POST request to our website. If our website uses cookie-based authentication, the malicious request will be authenticated as browsers automatically include all cookies of the request's domain. Another case is where authentication isn't required, such as sending from a protected network.

To prevent this, we need a token to verify the request and there are different approaches for this.

In Synchronizer Token Pattern approach, the server generates a token per session, stores it in the server's data store and also sends to the client. When the client sends an user-intended POST request, the token should be included in the request body (in `<form>` responsed from the server earlier, etc.) or request headers (Ajax, Fetch API, etc.). It shouldn't be in the request cookies as they are automatically included by browsers, even for malicious requests.

In Double Submit Cookies approach,


---


There several places for the token:

|server store|request cookie|request header|request body|vulnerable|Synchronizer Token Pattern|Double Submit Cookies|
|-|-|-|-|-|-|-|
|x|x| | |x| | |
|x| |x| | |x| |
|x| | |x| |x| |
| |x|x| | | |x|
| |x| |x| | |x|
| | |x|x| | | |

Using server store and request cookie is vulnerable because cookies are automatically included and should match server store for intended requests.


---


In Synchronizer Token Pattern approach:

1. client start session and send request
1. server generate, store and send token to client in non-cookie part of response
1. client get and send token to server in non-cookie part of request
1. server get and compare token in its store and in request

Double Submit Cookies:

1. client start session and send request
1. server generate and send token to client in cookies of response
1. client get token

or

1. client generate token

then

1. client send token to server in cookies and non-cookie part of response
1. server get and compare token in cookies and non-cookie part

