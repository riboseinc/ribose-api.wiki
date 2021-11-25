1. Login at https://www.ribose.com
2. Inspect the network requests to find out `<infra-id>` which is a 7-character alphanumeric string.
3. Run this in JS console to obtain the authentication token.
```js
$.getJSON('https://app-<infra-id>.ribose.com/settings/general/info')
.done(function(x){console.log(x.authentication_token)})
```
