1. jans-ldap-graph

```
graph TD
    A[ou=jans] --> B(ou=agama)
    A[ou=jans] --> C(ou=attributes)
    A[ou=jans] --> D(ou=authorizations)
    A[ou=jans] --> E(ou=cache)
    A[ou=jans] --> F(ou=ciba)
    A[ou=jans] --> G(ou=clients)
    A[ou=jans] --> H(ou=groups)
    A[ou=jans] --> I(ou=metric)
    A[ou=jans] --> J(ou=par)
    A[ou=jans] --> K(ou=people)
    A[ou=jans] --> L(ou=push)
    A[ou=jans] --> M(ou=resetPasswordRequests)
    A[ou=jans] --> N(ou=scope)
    A[ou=jans] --> O(ou=scripts)
    A[ou=jans] --> P(ou=sector_identifiers)
    A[ou=jans] --> Q(ou=sessions)
    A[ou=jans] --> R(ou=stat)
    A[ou=jans] --> S(ou=tokens)
    A[ou=jans] --> T(ou=trustRelationships)
    A[ou=jans] --> U(ou=uma)
    U --> W[ou=pct]
    U --> X[ou=resources]
    A[ou=jans] --> V(ou=configuration)
    V --> V1[ou=admin-ui]
    V --> V2[ou=casa]
    V --> V3[ou=jans-auth]
    V --> V4[ou=jans-config-api]
    V --> V5[ou=jans-fido2]
    V --> V6[ou=jans-scim]

```