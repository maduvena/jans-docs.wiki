## WebAuthn

**WebAuthn** - a gobal web standard for password-less authentication, can be used by any web application running in browsers (that support WebAuthn API) like Google Chrome, Mozilla Firefox, Microsoft Edge, Apple Safari, Opera, Microsoft edge. This authentication binds users to security keys or hardware devices like phones and laptops and uses of public key cryptography thus protecting users from phishing attacks. 

### Advantages of using FIDO2 + WebAuthn 
1. Good user experience (passwordless login)
2. better security - usage of securitiy keys (as compared to other mechanisms - compromised password creds, phishing attacks when using SMS OTP etc)

### Terminology:

WebAuthn API: enables clients to make requests to authenticators. The client requests the authenticator to create a key, provide an assertion about a key, report capabilities and manage a PIN.
