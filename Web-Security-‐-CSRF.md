Cross-site request forgery (CSRF or XSRF) is the type of attacks where an user executes unwanted actions on web applications.

For example, the user clicks on a link on an attacker's website, which is actually a malicious POST request to our website. Our system cannot know if the request is intended by the user, even with authentication, because browsers automatically included credentials to the request.

To prevent the attack, we can use Synchronizer Token Pattern or Double Submit Cookies.

