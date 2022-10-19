
## Janssen's FIDO2 server

Janssen's FIDO2 server - a component inside the Janssen project that enables users of RPs to register their Security key and subsequently authenticate themselves using that security key. 
1. The FIDO2 server uses REST endpoints to communicate with an RP via an https connection.
2. The FIDO2 server implements the [FIDO Metadata Service (MDS3)]((https://fidoalliance.org/metadata/metadata-service-overview/)) defined by FIDO Alliance.
3. The FIDO2 server stores user data into the same persistence store as the Jans-Auth server. (LDAP, MYSQL, Couchbase etc.)

### Components of the FIDO2 ecosystem

 1. User
 2. WebAuthn API
 3. Protocol
 4. CTAP2 : Simple and lightweight hardware protocol. It has 2 operational commands:
	 a. - authenticatorMakeCredential
	 b. - authenticatorGetAssertion
Two meta commands
	a. -  authenticatorGetInfo
	b. -  authenticatorCancel
 5.  6. 
### Terminology

Janssen's FIDO server is a standalone server communicates with the RP using an API. The API consists of 2 main functions
1. Registration
2. Authentication


FIDO2 as an open standard for authentication is based on public key cryptography. FIDO2 authenticators implement the Client-to-Authenticator Protocol (CTAP). Browsers implement the W3C WebAuthn sepcifications.

## WebAuthn

**WebAuthn** - a gobal web standard for password-less authentication, can be used by any web application running in browsers (that support WebAuthn API) like Google Chrome, Mozilla Firefox, Microsoft Edge, Apple Safari, Opera, Microsoft edge. This authentication binds users to security keys or hardware devices like phones and laptops and uses of public key cryptography thus protecting users from phishing attacks. 

## Based on Public key cryptography
a. User device mints new key pair and the public key is given to the server.
b. The server asks the user's device to sign data to verify the user.

### Advantages of using FIDO2 + WebAuthn 
1. Good user experience (passwordless login)
2. better security - usage of securitiy keys as strong, un-phishable credentials (The key tells the server which URL the user is pointed to)


### Terminology:

WebAuthn API: enables clients to make requests to authenticators. The client requests the authenticator to create a key, provide an assertion about a key, report capabilities and manage a PIN.


TODO features:
1. manage a PIN (using Web Authn)
2. Insert a device, report capabilities

An assertion is signed using the key pair for a service, which was generated during registration. 

An attestation is signed using the attestation private key and attestation certificate that were burned into all models of the same device

## Features
### Supported attestation types
* Basic
* Self
* Attestation CA (a.k.a Privacy CA)
* None
* Anonymization CA
### Supported attestation formats
* Packed (FIDO2)
* Tpm (Windows10 devices)
* Android key attestation
* Android SafetyNet (Any Android devices running 7+)
* FIDO U2F (Legacy U2F authenticators)
* Apple Anonymous
* None
### Metadata service integration
FIDO MDSv3

```mermaid
sequenceDiagram

title Registering a Security Key

autonumber 1

Browser->>RP (e.g. Casa):Register

RP (e.g. Casa)->>Browser: Challenge, RP, user

Browser->>Security  Key: Prompt Authenticator for creating credentials (key pair)

Security  Key->>User:Prompt for verification

User->>Security  Key:Performs action (Test for User Presence (TUP))

Security  Key->>Browser:Credentials response

Browser->>RP (e.g. Casa):Forward credentials response

RP (e.g. Casa)->>RP (e.g. Casa):Parse and validate credentials response

RP (e.g. Casa)->>Browser: Validated credentials

RP (e.g. Casa)->>FIDO2  server: Signed credentials , user and Public key

FIDO2  server->>  RP (e.g. Casa):registration success

```

```mermaid
sequenceDiagram
title Registering a FIDO2 authenticator

participant User
participant Browser
participant WebAuthn API (Browser)


participant Security key

participant Jans AS





User->Browser:Initiate sign-in
Jans AS ->Browser: Prompt message \n**"Register security key"**
User->Browser:User agrees


autonumber 1
WebAuthn API (Browser) <-Jans AS: send challenge
WebAuthn API (Browser) ->Security key: username, challenge, web-app domain name
Security key->WebAuthn API (Browser): sign (challenge, web-app domain name)
WebAuthn API (Browser)->Jans AS:signed (challenge, web-app domain name)
WebAuthn API (Browser)->server
```