# Contents
1. [Overview](https://github.com/maduvena/jans-docs/wiki/_new#overview)
1. [Components of a PersonAuthenticationType script]()
1. Features offered in Jans-Auth server 
1. Default authentication mechanism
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
* proactively perform fraud detection and block the user.


# Components of a PersonAuthenticationType script 

# Features offered in Jans-Auth server 
## 2FA authentication mechanisms
1. FIDO2
2. SMS OTP - Twilio
3. Email OTP 
4. 

## Multistep authentication
1. Redirect to previous step

## Social logins
You can use a `PersonAuthenticationType` script to allow users to sign using credentials from popular Social Identity providers like Facebook, Google and Apple. After users authenticate, we provision their Social Identity Provider credentials into the Jans-auth server. No additional username, password, credentials are needed for this user.
1. Facebook
2. [Google](https://github.com/maduvena/jans-docs/wiki/Google-Authentication-Script)
3. Apple

Following is a high-level diagram depicting a typical flow - user authentication on a Social Identity Platform and subsequent user provisioning on Jans-Auth server. 

You can copy paste this sequence in [https://sequencediagram.org/](https://sequencediagram.org/)
```
title Social login sign-in 
Jans AS<-User agent: Invoke /authorize endpoint
Jans AS->User agent: Present login screen with button to enable to sing-in to Social login site(e.g Sign in to Google)
User agent->Jans AS: click on Sign-in button
Jans AS->Social login Identity Provider:Redirects login request to IDP

loop n times - (multistep authentication)
Social login Identity Provider->User agent:present login screen
User agent->Social login Identity Provider:present credentials
end

Social login Identity Provider->Jans AS: return ID token
Jans AS->Jans AS: validate the ID token, persist unique user identifier (primary key) in JANS
Jans AS->User agent:create user session
```
![Social Sign-In](https://github.com/maduvena/jans-docs/blob/main/images/SocialSignIn.png)


## Proactively perform fraud detection
1. Impossible travel

# Testing an authentication flow

# FAQs
## Redirecting to a third party application for authentication





