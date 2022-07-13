## 1. OpenID Discovery endpoint / Well-known endpoint
Open your browser and type the following URL - `https://<janssen.server.hostname>/.well-known/openid-configuration`

## 2. Client creation
Steps:
1. Download this [json file](https://raw.githubusercontent.com/JanssenProject/jans/main/jans-config-api/server/src/test/resources/feature/openid/clients/client.json), update the values and save it as client.json
1. Run curl command

`curl -X POST https://my.jans.server/jans-auth/restv1/register -H "Content-Type: application/json"  -d @/some/directory/client.json`

Alternatively, fill the contents in of the json as done below:
```
curl -X POST https://my.jans.server/jans-auth/restv1/register -H "Content-Type: application/json" --data-binary @- <<DATA
{
"redirect_uris": [
    "https://client.example.org/cb"
  ],
  "software_statement":"eyJ0....",
  "jwks_uri":"https://my.server/jwks"
}
DATA
```


Further reading

## 2. Enable and modify an authentication script
Steps:
1. Download this json file, update the values and save it as script.json
1. Run curl command
1. Or run cli command
Further reading

## 3. add scope to client
## 4. get grant_types for client
## 5. add OpenID scope and map to database attribute
## 6. Add users
## 7. Obtain and Access Token or ID token
