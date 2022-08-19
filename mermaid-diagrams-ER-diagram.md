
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
        string memberOf FK "JSON array of dn from jansGrp"
        string mail
        string uid
        string userPassword
        string jansAdminUIRole FK "...."
    }
jansPerson ||--o{ jansGrp: belongs-to 
jansGrp ||--o{ jansPerson : contains 
    
jansGrp {
    string doc_id PK "60B7"
    string dn "inum=60B7,ou=groups,o=jans"
    string displayName
    string member FK "json array of dn from jansPerson" 
    string inum "inum=60B7"
    string owner FK "dn from jansPerson"

}

```