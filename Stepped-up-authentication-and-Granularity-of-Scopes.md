```mermaid

sequenceDiagram
title Mapping OAuth Scopes to ACR

actor Person
participant Browser
participant Website
participant Auth Server
participant API


Website->>Browser: html form
Person->>Browser: Update PII
Browser->>Website: POST
Website->>API: 1. request some endpoint
API->>API:  2. Enforce<br> presence of <br> 'otp' scope<br> in  access_token
API->>Website: 3. 401 Unauthorized<br>WWW-Authenticate: Bearer error="insufficient_user_authentication" 
Website->>Browser: 4. redirect to AS
Browser->>Auth Server:5. authorize?acr_values=otp<br>&client_id=1234<br>&scope=otp + other scopes<br>&response_type=code<br>&client_id=____<br>&redirect_uri=____<br>&state=_____<br>&nonce=____<br>&prompt=login

critical [Authn Script]
Auth Server->>Auth Server: 6.a Get userid,<br>scopes from session <br>return None if user<br>session is false
Auth Server->>Browser: 6.b Display OTP Page
Person->>Browser: 6.c enter OTP
Browser->>Auth Server: 6.d POST OTP form
Auth Server->>Auth Server: 6.e  validate OTP
end

Auth Server->>Browser: 7. redirect to callback
Browser->>Website: 8. callback URI
Website->>Auth Server: 9. /token + client creds
Auth Server->>Website: 10. access_token, id_token,<br>refresh_token
Website->>API: 11. request some endpoint<br>(with new access_token)
API->>Auth Server: 12. introspection or<br>obtain public key to<br>validate JWT signature


critical [Introspection Script]
Auth Server->>Auth Server: 13. Lookup associated<br>id_token and add a<br>new scope value<br>for each acr
end

Auth Server->>API: 14. JSON or JWKS
API->>API: 15. Enforce<br> presence of <br> 'otp' scope<br> in  access_token.

```
