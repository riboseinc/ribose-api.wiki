1. Login at https://www.ribose.com
2. Run this in JS console to obtain the authentication token.
```js
$.getJSON('https://app-<infra-id>.ribose.com/settings/general/info')
.done(function(x){console.log(x.authentication_token)})
```
