### Dynamic Client Registration (DCR)

OpenID Connect defines a standard API for Dynamic Client Registration - [RFC 7591: OAuth 2.0 Dynamic Client Registration Protocol (rfc-editor.org)](https://www.rfc-editor.org/rfc/rfc7591#section-3.1). 
The registration URL can be found at the configuration endpoint `https://<hostname>/.well-known/openid-configuration`.

### Enable DCR in the jans-auth server:

The Janssen Authorization server will serve a DCR request if the following configuration parameters are set:

1. `dynamicRegistrationEnabled` : `true` or `false`
2. `dynamicRegistrationExpirationTime` : Expiration time in seconds for clients created with dynamic registration, 0 or -1 means never expire

Configure the AS using steps explained in the [link](#curl-commands-to-configure-jans-auth-server)

### Handling JWT validation
[RFC-7591](https://tools.ietf.org/html/rfc7591#section-3.1) supports JWS as payload. The jans-auth-server has to be configured so that client registration requests are served in the following 2 cases.
1. **JWT validation of the DCR payload** : Here the entire request object itself is a JWT
	Example:
	```
	  curl -X POST -k -H 'Content-Type: application/jwt' \
	       -H 'Accept: application/json' \
	       -i 'https://my-jans-server/jans-auth/restv1/register'  \
	       --data 'eyJraWQiOiJrWTIyZXBUT......ueOg2HkjpggwAEP84jq9Q' 
	  ```
	 If DCR requests will contained a signed JWT as a request payload, then the following configuration properties to be set in the authorization server:
	- `dcrSignatureValidationEnabled` - enables DCR signature validation
	- `dcrSignatureValidationJwksUri` - specifies JWKS URI for all DCR's validations.
	- `dcrSignatureValidationJwks` - specifies JWKS for all DCR's validations.


1. **JWT validation of the software statement** : Here the Software statement alone is a JWT
   
	```
	     #!/bin/bash curl -X POST https://my.jans.server/jans-auth/restv1/register \
		              -H "Content-Type: application/json" \
			      --data-binary @- <<DATA \
			      { "redirect_uris": [ "https://client.example.org/cab1" ], \
			        "software_statement":"eyJ0eXAi........j3ouyeYOv8", \
			        "jwks_uri":"https://my.portal/portal/jwks" \
			      } DATA
	```
	Configuration Parameters:
	- `softwareStatementValidationType` - The value of this variable is one of the following: 
		- NONE - validation is skipped for software statement
		- SCRIPT - (default), invokes `getSoftwareStatementJwks` of dynamic registration script which has to return jwks.
		- JWKS - claim name within software statement that has inlined JWKS
		- JWKS_URI - claim name within software statement that points to JWKS URI that should lead to keys.
    - `dcrSignatureValidationSoftwareStatementJwksURIClaim` - specifies claim name inside software statement that should point to JWKS URI.
	- `dcrSignatureValidationSoftwareStatementJwksClaim` - specifies claim name inside software statement. Value of claim should point to inlined JWKS.

Configure the AS using steps explained in the [link](#curl-commands-to-configure-jans-auth-server)

### Customizing the behavior of OP during DCR using an interception script: 
The Janssen Authorization Server uses [`ClientRegistrationType`](https://github.com/JanssenProject/jans/blob/main/jans-core/script/src/main/java/io/jans/model/custom/script/type/client/ClientRegistrationType.java) interception scripts to enable you to customize the behavior of the OpenID Provider during client registration. Examples of business customizations in the client registration script are validating certificates against a certificate directory, manage client claims, modify scopes, perform validation and checks.

### Security Pointers
If `dynamicRegistrationEnabled` is enabled in the Authorization Server, assess the following points to minimize potential exposure of sensitive personal data:

1. `trustedClientEnabled` and `dynamicRegistrationPersistClientAuthorizations` properties determine whether clients are trusted and if consent if consent should be sought from the user before releasing their personal data to the RP

2. `dynamicRegistrationScopesParamEnabled ` - allows to quickly assess which scopes clients can potentially add to their registration entry without consent of OP's administrator; set Allow for dynamic registration property to False for all scopes you want to assign in a controlled fashion; in addition, make sure none of sensitive scopes have their type set to Default if dynamicRegistrationScopesParamEnabled is set to True (see below)

dynamicRegistrationScopesParamEnabled at Configuration > JSON Configuration > oxAuth - controls whether default scopes are globally enabled at this instance; scopes defined as default will be automatically added to any dynamically registered client entry

### CURL commands to configure Jans-auth server 
Jans-auth server is configured using [Jans Config Api](https://github.com/JanssenProject/jans/tree/main/jans-config-api) :
1. Obtain the access token 
   ```
      curl -u "put_client_id_here:put_config_api_client_secret_here" https://<your.jans.server>/jans-auth/restv1/token \
           -d  "grant_type=client_credentials&scope=https://jans.io/oauth/jans-auth-server/config/properties.write"
   ```
2. Patch jans-auth server configurations to reflect `anExampleConfigField` with the value `anExampleConfigField_value`
  
   ```
	curl -X PATCH -k -H 'Content-Type: application/json-patch+json' \ 
	   -i 'https://<your.jans.server>/jans-config-api/api/v1/jans-auth-server/config' \ 
	   -H "Authorization: Bearer put_access_token_here" --data '[
	      {
	       "op": "add",
	       "path": "anExampleConfigField",
	       "value": "anExampleConfigField_value"
	       }
	      ]'
   ```
 Example : Patch jans-auth server configurations to reflect `dynamicRegistrationEnabled` with value as `true`

      ```
	   curl -X PATCH -k -H 'Content-Type: application/json-patch+json' \ 
	   -i 'https://<your.jans.server>/jans-config-api/api/v1/jans-auth-server/config' \ 
	   -H "Authorization: Bearer put_access_token_here" --data '[
	      {
	       "op": "add",
	       "path": "dynamicRegistrationEnabled",
	       "value": "true"
	       }
	      ]'
       ```
	 