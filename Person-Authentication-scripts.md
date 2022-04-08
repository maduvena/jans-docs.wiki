# Contents
1. [Overview](https://github.com/maduvena/jans-docs/wiki/_new#overview)
1. [Components of a person authentication script]()
1. Testing an authentication flow
1. Redirecting to a third party application for authentication
1. Examples
1. FAQ and troubleshooting

# Overview
The Jans-Auth Server leverages interception scripts of `PersonAuthenticationType` to facilitate the user authentication process. 
The authentication flow in the Jans Server is driven by the openID spec. The authorization request to the OP (Jans server) contains an optional query parameter called acr_values which is used by the OP to pick an interception script which will be run when `/authorize` endpoint (Authentication flow) is invoked. The name of each script corresponds with its `acr` value in the Jans-Auth Server.

<br/>Typically, a `PersonAuthenticationType` script can be used to:
* introduce a new 2FA authentication mechanism
* customise multistep authentication
* offer Social logins
* proactively perform fraud detection


# Components of a custom script



# Examples of Person Authentication script
## Offer a 2FA authentication mechanism
1. FIDO2
2. SMS OTP - Twilio
3. Email OTP 
4. 

## Customise multistep authentication
1. Redirect to previous step

## Social logins
You can use a `PersonAuthenticationType` script to allows users to sign using credentials from popular Social Identity providers like Facebook, Google and Apple. After users authenticate, we provision their Social Identity Provider credentials into the Jans-auth server. No additional username, password, credentials are needed for this user.
1. Facebook
2. Google
3. Apple

Following is a high-level diagram depicting a typical flow - user authentication on a Social Identity Platform and subsequent user provisioning on Jans-Auth server. 

## Proactively perform fraud detection
1. Impossible travel

# Testing an authentication flow

# FAQs
## Redirecting to a third party application for authentication





