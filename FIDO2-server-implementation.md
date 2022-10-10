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