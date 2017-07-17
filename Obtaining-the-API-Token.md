1. Login at https://www.ribose.com
2. Run this in JS console to obtain the authentication token.
```js
$.getJSON('https://www.ribose.com/settings/general/info')
.done(function(x){console.log(x.authentication_token)})
```
3. `curl -H "X-Indigo-Token: ${MY_TOKEN}" -H "X-Indigo-Email: ${MY_USERNAME_OR_EMAIL}" <API_DESTINATION>`
