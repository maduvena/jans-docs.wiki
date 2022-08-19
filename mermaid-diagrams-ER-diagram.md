```

erDiagram
    jansConfiguration {
        string doc_id PK ""
        string ou  "casa,jans-conf-api,jans-scim, jans-fido2"
        string jansConfDyn "json configuration for the app"
    }

    jansPerson {
        string doc_id PK "eg - username1 username2"
        string dn "eg: inum=username1,ou=person,o=jans"
        string displayName
        string inum 
        string memberOf FK "array of Group names in JSON"
        string mail
        string uid
        string userPassword
        string jansAdminUIRole FK "...."
    }

```