---
tags:
  - administration
  - auth-server
  - endpoint
  - introspection
  - accessTokenAsJwt
  - introspectionScriptBackwardCompatibility
---

### Introspection endpoint

The URI to invoke the [Introspection Endpoint](https://datatracker.ietf.org/doc/html/rfc7662) in Janssen Auth Server can be found by checking the `introspection_endpoint` claim of the OpenID Connect configuration response, typically deployed at `https://<my.jans.server>/.well-known/openid-configuration`

` "introspection_endpoint" : "https://<my.jans.server>/jans-auth/restv1/introspection" `

#### A. GET:

```
curl -X 'GET'   'https://<my.jans.server>/jans-auth/restv1/introspection?token=368fea2b-be14-4d30-bd57-bcc4cde2033c&response_as_jwt=false'   -H 'accept: application/json' -H   "Authorization: Bearer 111d51a4-2828-4b47-abce-77034cddcfb5"

```
Response:
```
{
    "sub": "",
    "iss": "https://maduvena-bold-jennet.gluu.info",
    "active": true,
    "token_type": "Bearer",
    "client_id": "1800.df1bb233-10b8-40ed-bbb9-07da50892a35",
    "aud": "1800.df1bb233-10b8-40ed-bbb9-07da50892a35",
    "nbf": null,
    "scope": "https://jans.io/oauth/config/scripts.write",
    "acr_values": null,
    "cnf": null,
    "exp": 1668705523,
    "iat": 1668705223,
    "jti": null,
    "username": null
}
```
#### B. POST:
By using the power of a custom script, the introspection_endpoint be used to modify claims of an Access token as JWT. The POST method is used to achieve this.

Example:
```
curl -X 'POST' \
  'https://maduvena-closing-gibbon.gluu.info/jans-auth/restv1/introspection' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'token=eyJra....3ZkB-Ajwg'  
  -H "Authorization: Bearer eyJra...BpKo7g"
```
Response:
```
{
    "sub": "",
    "iss": "https://maduvena-closing-gibbon.gluu.info",
    "active": true,
    "token_type": "Bearer",
    "client_id": "3000.5829c1f8-7554-41ab-a7d6-3513a5e9c4ad",
    "aud": "3000.5829c1f8-7554-41ab-a7d6-3513a5e9c4ad",
    "nbf": null,
    "scope": "",
    "acr_values": null,
    "cnf": null,
    "exp": 1668941216,
    "iat": 1668781885,
    "jti": null,
    "username": null
}
```


### Customizing the behavior of AS using interception script

1. Configure the Client using steps explained in the [link](#curl-commands-to-configure-jans-auth-server)
  Update the following parameters for the client
  - `accessTokenAsJwt = true`
  - Run Introspection Script Before AccessToken As Jwt Creation And Include Claims = true

2. Configure the Janssen AS using steps explained in the [link](#curl-commands-to-configure-jans-auth-server).
In order to be run and Introspection script should be associated with an OpenID Client (used for obtaining the token). Another way of doing this is by setting the ` introspectionScriptBackwardCompatibility` global Auth Server JSON Configuration Property to true. In this case the Auth Server will run all scripts and will do so by ignoring client configuration.

3. Script
  [Introspection Script Guide](../../../script-catalog/introspection/README.md)

4. As the access token has sufficient entropy, and a short lifetime, authentication should not be required.
Configure the Janssen AS using steps explained in the [link](#curl-commands-to-configure-jans-auth-server) to reflect `introspectionSkipAuthorization=true` (default value false)

### Testing

1. [Reference](https://github.com/JanssenProject/jans/blob/main/jans-auth-server/client/src/test/java/io/jans/as/client/ws/rs/IntrospectionWsHttpTest.java)

2. Swagger doc - https://github.com/JanssenProject/jans/blob/main/jans-auth-server/docs/swagger.yaml

3. Useful tool - [jwt.io](https://jwt.io/) to inspect a JWT

### References

1. How is UpdateTokenType script different? - [Article](https://github.com/JanssenProject/jans/blob/main/docs/script-catalog/update_token/sample-script/README.md)
