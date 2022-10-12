Dynamic registration custom attributes
Jans-auth server configurations dynamicRegistrationCustomAttributes: Each parameter is added as an item under dynamicRegistrationCustomAttributes. Each item must contain the name of the LDAP attribute storing the corresponding property's value (which is usually different from the displayed name of the property). By default, it allows setting only the "jansAuthTrustedClient" attribute which corresponds to the "Pre-Authorization" property.

Notes from Puja: here are steps to create custom attribute

Create new custom attribute in /opt/opendj/config/schema/77-customAttributes.ldif
Append newly created attribute in MAY section of jansClntCustomAttributes
restarted opendj
Append newly created attribute in auth-config, jansClntCustomAttributes
value of dynamicRegistrationCustomAttributes (attrib of client) is jansClntCustomAttributes
Ref - https://github.com/JanssenProject/jans/issues/2483

![](https://github.com/maduvena/jans-docs/raw/main/images/dcr-customattr.png)

Request
```
{
    "displayName":"Puja Test Client5",
    "clientSecret":"password",
    "frontChannelLogoutUri":"null",
    "frontChannelLogoutSessionRequired":false,
    "registrationAccessToken":"",
    "clientIdIssuedAt":"",
    "clientSecretExpiresAt":"",
    "redirectUris":[
        "https://jans.server.com/.well-known/abc_3"
    ],
    "claimRedirectUris":[
        
    ],
    "responseTypes":[
        
    ],
    "grantTypes":[
        "client_credentials"
    ],
    "applicationType":"web",
    "contacts":[
        
    ],
    "idTokenTokenBindingCnf":"",
    "jwksUri":"",
    "jwks":"",
    "sectorIdentifierUri":"",
    "subjectType":"pairwise",
    "idTokenSignedResponseAlg":"",
    "idTokenEncryptedResponseAlg":"",
    "idTokenEncryptedResponseEnc":"",
    "userInfoSignedResponseAlg":"",
    "userInfoEncryptedResponseAlg":"",
    "userInfoEncryptedResponseEnc":"",
    "requestObjectSigningAlg":"",
    "requestObjectEncryptionAlg":"",
    "requestObjectEncryptionEnc":"",
    "tokenEndpointAuthMethod":"client_secret_basic",
    "tokenEndpointAuthSigningAlg":"",
    "defaultMaxAge":0,
    "requireAuthTime":false,
    "defaultAcrValues":[
        
    ],
    "initiateLoginUri":"",
    "postLogoutRedirectUris":[
        
    ],
    "requestUris":[
        
    ],
    "scopes":[
        
    ],
    "claims":[
        
    ],
    "trustedClient":false,
    "lastAccessTime":0,
    "lastLogonTime":0,
    "persistClientAuthorizations":false,
    "includeClaimsInIdToken":false,
    "refreshTokenLifetime":0,
    "accessTokenLifetime":0,
    "customObjectClasses":null,
    "rptAsJwt":false,
    "accessTokenAsJwt":false,
    "accessTokenSigningAlg":"RS256",
    "disabled":false,
    "authorizedOrigins":[
        
    ],
    "softwareId":"",
    "softwareVersion":"",
    "softwareStatement":"",
    "attributes":{
        "tlsClientAuthSubjectDn":"",
        "runIntrospectionScriptBeforeAccessTokenAsJwtCreationAndIncludeClaims":false,
        "keepClientAuthorizationAfterExpiration":false,
        "allowSpontaneousScopes":false,
        "spontaneousScopes":null,
        "spontaneousScopeScriptDns":null,
        "updateTokenScriptDns":null,
        "backchannelLogoutUri":null,
        "backchannelLogoutSessionRequired":false,
        "additionalAudience":null,
        "postAuthnScripts":null,
        "consentGatheringScripts":null,
        "introspectionScripts":null,
        "rptClaimsScripts":null,
        "ropcScripts":null,
        "parLifetime":600,
        "requirePar":false,
        "jansAuthSignedRespAlg":"",
        "jansAuthEncRespAlg":"",
        "jansAuthEncRespEnc":"",
        "jansSubAttr":"",
        "redirectUrisRegex":"",
        "jansAuthorizedAcr":null,
        "jansDefaultPromptLogin":false
    },
    "backchannelTokenDeliveryMode":"",
    "backchannelClientNotificationEndpoint":"",
    "backchannelAuthenticationRequestSigningAlg":"",
    "backchannelUserCodeParameter":"",
    "expirationDate":"",
    "deletable":false,
    "jansId":"",
    "description":"",
    "authenticationMethod":"client_secret_basic",
    "tokenBindingSupported":false,
    "customAttributes":[
        {
            "name":"myCustomAttr1",
            "multiValued":false,
            "values":[
                "custom1_abc1"
            ]
        },
        {
            "name":"myCustomAttr2",
            "multiValued":false,
            "values":[
                "custom2_xyz2"
            ]
        },
        {
            "name":"passportNumber",
            "multiValued":false,
            "values":[
                123
            ]
        }
    ]
}

```

Response

```
{
    "dn": "inum=7681027b-6ae9-4481-8819-e9cd8bf57715,ou=clients,o=jans",
    "deletable": false,
    "clientSecret": "password",
    "frontChannelLogoutUri": "null",
    "frontChannelLogoutSessionRequired": false,
    "redirectUris": [
        "https://jans.server.com/.well-known/abc_3"
    ],
    "grantTypes": [
        "client_credentials"
    ],
    "applicationType": "web",
    "clientName": {
        "values": {
            "": "Puja Test Client5"
        },
        "value": "Puja Test Client5",
        "languageTags": [
            ""
        ]
    },
    "logoUri": {},
    "clientUri": {},
    "policyUri": {},
    "tosUri": {},
    "subjectType": "pairwise",
    "tokenEndpointAuthMethod": "client_secret_basic",
    "defaultMaxAge": 0,
    "scopes": [
        "inum=F0C4,ou=scopes,o=jans",
        "inum=43F1,ou=scopes,o=jans",
        "inum=C4F5,ou=scopes,o=jans",
        "inum=6D99,ou=scopes,o=jans",
        "inum=7D02,ou=scopes,o=jans",
        "inum=D491,ou=scopes,o=jans",
        "inum=C17A,ou=scopes,o=jans",
        "inum=0465-1DEA,ou=scopes,o=jans",
        "inum=10B2,ou=scopes,o=jans",
        "inum=764C,ou=scopes,o=jans",
        "inum=341A,ou=scopes,o=jans",
        "inum=7D01,ou=scopes,o=jans",
        "inum=6D90,ou=scopes,o=jans",
        "inum=C4F6,ou=scopes,o=jans"
    ],
    "trustedClient": false,
    "lastAccessTime": "1970-01-01T05:30:00",
    "lastLogonTime": "1970-01-01T05:30:00",
    "persistClientAuthorizations": false,
    "includeClaimsInIdToken": false,
    "refreshTokenLifetime": 0,
    "accessTokenLifetime": 0,
    "customAttributes": [
        {
            "name": "displayName",
            "multiValued": false,
            "values": [
                "Puja Test Client5"
            ],
            "value": "Puja Test Client5",
            "displayValue": "Puja Test Client5"
        },
        {
            "name": "myCustomAttr1",
            "multiValued": false,
            "values": [
                "custom1_abc1"
            ],
            "value": "custom1_abc1",
            "displayValue": "custom1_abc1"
        },
        {
            "name": "myCustomAttr2",
            "multiValued": false,
            "values": [
                "custom2_xyz2"
            ],
            "value": "custom2_xyz2",
            "displayValue": "custom2_xyz2"
        },
        {
            "name": "passportNumber",
            "multiValued": false,
            "values": [
                "123"
            ],
            "value": "123",
            "displayValue": "123"
        }
    ],
    "customObjectClasses": [
        "top",
        "jansClntCustomAttributes"
    ],
    "rptAsJwt": false,
    "accessTokenAsJwt": false,
    "accessTokenSigningAlg": "RS256",
    "disabled": false,
    "attributes": {
        "runIntrospectionScriptBeforeJwtCreation": false,
        "keepClientAuthorizationAfterExpiration": false,
        "allowSpontaneousScopes": false,
        "backchannelLogoutSessionRequired": false,
        "parLifetime": 600,
        "requirePar": false,
        "jansDefaultPromptLogin": false
    },
    "displayName": "Puja Test Client5",
    "authenticationMethod": "client_secret_basic",
    "tokenBindingSupported": false,
    "baseDn": "inum=7681027b-6ae9-4481-8819-e9cd8bf57715,ou=clients,o=jans",
    "inum": "7681027b-6ae9-4481-8819-e9cd8bf57715"
}

```

<iframe src="https://jsoncrack.com/widget?json=%5B%5B%22displayName%22%2C%22clientSecret%22%2C%22frontChannelLogoutUri%22%2C%22frontChannelLogoutSessionRequired%22%2C%22registrationAccessToken%22%2C%22clientIdIssuedAt%22%2C%22clientSecretExpiresAt%22%2C%22redirectUris%22%2C%22claimRedirectUris%22%2C%22responseTypes%22%2C%22grantTypes%22%2C%22applicationType%22%2C%22contacts%22%2C%22idTokenTokenBindingCnf%22%2C%22jwksUri%22%2C%22jwks%22%2C%22sectorIdentifierUri%22%2C%22subjectType%22%2C%22idTokenSignedResponseAlg%22%2C%22idTokenEncryptedResponseAlg%22%2C%22idTokenEncryptedResponseEnc%22%2C%22userInfoSignedResponseAlg%22%2C%22userInfoEncryptedResponseAlg%22%2C%22userInfoEncryptedResponseEnc%22%2C%22requestObjectSigningAlg%22%2C%22requestObjectEncryptionAlg%22%2C%22requestObjectEncryptionEnc%22%2C%22tokenEndpointAuthMethod%22%2C%22tokenEndpointAuthSigningAlg%22%2C%22defaultMaxAge%22%2C%22requireAuthTime%22%2C%22defaultAcrValues%22%2C%22initiateLoginUri%22%2C%22postLogoutRedirectUris%22%2C%22requestUris%22%2C%22scopes%22%2C%22claims%22%2C%22trustedClient%22%2C%22lastAccessTime%22%2C%22lastLogonTime%22%2C%22persistClientAuthorizations%22%2C%22includeClaimsInIdToken%22%2C%22refreshTokenLifetime%22%2C%22accessTokenLifetime%22%2C%22customObjectClasses%22%2C%22rptAsJwt%22%2C%22accessTokenAsJwt%22%2C%22accessTokenSigningAlg%22%2C%22disabled%22%2C%22authorizedOrigins%22%2C%22softwareId%22%2C%22softwareVersion%22%2C%22softwareStatement%22%2C%22attributes%22%2C%22backchannelTokenDeliveryMode%22%2C%22backchannelClientNotificationEndpoint%22%2C%22backchannelAuthenticationRequestSigningAlg%22%2C%22backchannelUserCodeParameter%22%2C%22expirationDate%22%2C%22deletable%22%2C%22jansId%22%2C%22description%22%2C%22authenticationMethod%22%2C%22tokenBindingSupported%22%2C%22customAttributes%22%2C%22a%7C0%7C1%7C2%7C3%7C4%7C5%7C6%7C7%7C8%7C9%7CA%7CB%7CC%7CD%7CE%7CF%7CG%7CH%7CI%7CJ%7CK%7CL%7CM%7CN%7CO%7CP%7CQ%7CR%7CS%7CT%7CU%7CV%7CW%7CX%7CY%7CZ%7Ca%7Cb%7Cc%7Cd%7Ce%7Cf%7Cg%7Ch%7Ci%7Cj%7Ck%7Cl%7Cm%7Cn%7Co%7Cp%7Cq%7Cr%7Cs%7Ct%7Cu%7Cv%7Cw%7Cx%7Cy%7Cz%7C10%7C11%7C12%22%2C%22Puja%20Test%20Client5%22%2C%22password%22%2C%22null%22%2C%22b%7CF%22%2C%22%22%2C%22https%3A%2F%2Fjans.server.com%2F.well-known%2Fabc_3%22%2C%22a%7C19%22%2C%22a%7C%22%2C%22client_credentials%22%2C%22a%7C1C%22%2C%22web%22%2C%22pairwise%22%2C%22client_secret_basic%22%2C%22n%7C0%22%2C%22RS256%22%2C%22tlsClientAuthSubjectDn%22%2C%22runIntrospectionScriptBeforeAccessTokenAsJwtCreationAndIncludeClaims%22%2C%22keepClientAuthorizationAfterExpiration%22%2C%22allowSpontaneousScopes%22%2C%22spontaneousScopes%22%2C%22spontaneousScopeScriptDns%22%2C%22updateTokenScriptDns%22%2C%22backchannelLogoutUri%22%2C%22backchannelLogoutSessionRequired%22%2C%22additionalAudience%22%2C%22postAuthnScripts%22%2C%22consentGatheringScripts%22%2C%22introspectionScripts%22%2C%22rptClaimsScripts%22%2C%22ropcScripts%22%2C%22parLifetime%22%2C%22requirePar%22%2C%22jansAuthSignedRespAlg%22%2C%22jansAuthEncRespAlg%22%2C%22jansAuthEncRespEnc%22%2C%22jansSubAttr%22%2C%22redirectUrisRegex%22%2C%22jansAuthorizedAcr%22%2C%22jansDefaultPromptLogin%22%2C%22a%7C1J%7C1K%7C1L%7C1M%7C1N%7C1O%7C1P%7C1Q%7C1R%7C1S%7C1T%7C1U%7C1V%7C1W%7C1X%7C1Y%7C1Z%7C1a%7C1b%7C1c%7C1d%7C1e%7C1f%7C1g%22%2C%22n%7C9g%22%2C%22o%7C1h%7C18%7C17%7C17%7C17%7C%7C%7C%7C%7C17%7C%7C%7C%7C%7C%7C%7C1i%7C17%7C18%7C18%7C18%7C18%7C18%7C%7C17%22%2C%22name%22%2C%22multiValued%22%2C%22values%22%2C%22a%7C1k%7C1l%7C1m%22%2C%22myCustomAttr1%22%2C%22custom1_abc1%22%2C%22a%7C1p%22%2C%22o%7C1n%7C1o%7C17%7C1q%22%2C%22myCustomAttr2%22%2C%22custom2_xyz2%22%2C%22a%7C1t%22%2C%22o%7C1n%7C1s%7C17%7C1u%22%2C%22passportNumber%22%2C%22n%7C1z%22%2C%22a%7C1x%22%2C%22o%7C1n%7C1w%7C17%7C1y%22%2C%22a%7C1r%7C1v%7C1z%22%2C%22o%7C13%7C14%7C15%7C16%7C17%7C18%7C18%7C18%7C1A%7C1B%7C1B%7C1D%7C1E%7C1B%7C18%7C18%7C18%7C18%7C1F%7C18%7C18%7C18%7C18%7C18%7C18%7C18%7C18%7C18%7C1G%7C18%7C1H%7C17%7C1B%7C18%7C1B%7C1B%7C1B%7C1B%7C17%7C1H%7C1H%7C17%7C17%7C1H%7C1H%7C%7C17%7C17%7C1I%7C17%7C1B%7C18%7C18%7C18%7C1j%7C18%7C18%7C18%7C18%7C18%7C17%7C18%7C18%7C1G%7C17%7C20%22%5D%2C%2221%22%5D" width="512" height="384" style="border: 2px solid #b9bbbe; border-radius: 6px;"></iframe>
