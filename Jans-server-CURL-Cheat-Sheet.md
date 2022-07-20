## 1. OpenID Discovery endpoint / Well-known endpoint
```
curl https://jans-ui.jans.io/.well-known/openid-configuration
```
## 2. Client creation
Steps:
1. Download this [json file](https://raw.githubusercontent.com/JanssenProject/jans/main/jans-config-api/server/src/test/resources/feature/openid/clients/client.json), update the values and save it as client.json
1. Run curl command

```
curl -X POST https://my.jans.server/jans-auth/restv1/register -H "Content-Type: application/json"  -d @/some/directory/client.json
```

Further reading

## 2. Enable an authentication script
Steps:
1. Obtain a token
```
curl -u $TESTCLIENT:$TESTCLIENTSECRET https://<your.jans.server>/jans-auth/restv1/token -d  "grant_type=client_credentials&scope=https://jans.io/oauth/config/scripts.write" 

```
2. Enable the script
```
curl https://<your.jans.server>//jans-config-api/api/v1/config/scripts/name/name_of_the_script
```
Examples of `name_of_the_script`

| displayName |
|---|
| smpp  |
| otp |
| duo |
| fido2 |
| super_gluu |
| twilio_sms |
| smpp |
| otp |
| duo |
| fido2 |
| super_gluu |
## 3. add scope to client
## 4. get grant_types for client
## 5. add OpenID scope and map to database attribute
## 6. Add users
## 7. Obtain and Access Token or ID token
