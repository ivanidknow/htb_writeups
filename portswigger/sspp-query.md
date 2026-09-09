# Server-side parameter pollution in a query string

- **Platform:** PortSwigger Web Security Academy
- **Lab:** [Exploiting server-side parameter pollution in a query string](https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-a-query-string)
- **Class:** Server-side parameter pollution (query string)

## What I did

I tested the PortSwigger lab on SSPP in a query string. On POST `/forgot-password` I sent delimiter payloads to see if my input reached an internal API. After I tried `%26` (a URL-encoded ampersand), the server returned "Parameter is not supported," which showed the injection worked. I then enumerated the internal parameter `field=reset_token` and retrieved a reset token for the administrator account.

## Root cause

The app concatenates the username into an internal API URL without encoding. Encoded `&` became a real `&` and added a new parameter.

## Impact

With that token I reset the administrator password and took over the account.

## Fix

Do not concatenate into URLs. Use a parameterized API call or URL-encode values.
