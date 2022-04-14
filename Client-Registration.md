# Contents
1. Overview
2. Custom script
3. Useful links
4. Sample script script for testing

# Overview

OpenID Connect defines a standard API for Dynamic Client Registration. The registration URL can be found at the configuration endpoint `https://<hostname>/.well-known/openid-configuration`

The Janssen Authorization Server uses `ClientRegistrationType` interception scripts to enable you to customize the behavior of the OpenID Provider during client registration. Examples of business customizations in the client registration script are validating certificates against a certificate directory, manage client claims, modify scopes, perform validation and checks.

# Prerequisites:

### Jans-auth config parameters

1. `dynamicRegistrationEnabled` : `true`
2. `dynamicRegistrationExpirationTime` : `true`

### Adding Redirect URIs to Client
If the redirect URI to be added to a client is in the same domain as the server, the URI can be added via the Add Redirect URI field in the Client Registration form.
If the URI is in a different domain, it must be added via a sector identifier.

# Custom script


# Client CRUD operations