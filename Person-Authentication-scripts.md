# Contents
1. [Overview](https://github.com/maduvena/jans-docs/wiki/_new#overview)
1. [Writing a PersonAuthenticationType script]()
1. Features offered in Jans-Auth server 
1. Default authentication mechanism
1. Testing an authentication flow
1. Redirecting to a third party application for authentication
1. Examples
1. FAQ and troubleshooting

# Overview
The Jans-Auth Server leverages interception scripts of `PersonAuthenticationType` to facilitate complex multi-step, multi-factor authentication workflows
The authentication flow in the Jans Server is driven by the openID spec. The authorization request to the OP (Jans server) contains an optional query parameter called acr_values which is used by the OP to pick an interception script which will be run when `/authorize` endpoint (Authentication flow) is invoked. The name of each script corresponds with its `acr` value in the Jans-Auth Server.

<br/>Typically, a `PersonAuthenticationType` script can be used to:
* introduce a new 2FA authentication mechanism
* customise multistep authentication
* offer Social logins
* proactively perform fraud detection and block the user.


# Writing a PersonAuthenticationType script 
![Flow chart](https://github.com/maduvena/jans-docs/blob/main/images/PersonAuthenticationFlow.png)

## Class type, methods and psuedo code:
1. `class PersonAuthentication(PersonAuthenticationType)` : The PersonAuthenticationType script is described by a java interface whose methods should be overridden to implement an authentication workflow.

2. `init(self, customScript,  configurationAttributes)` :  This method is only called once during the script initialization (or jans-auth service restarts). It can be used for global script initialization, initiate objects etc.
```
    def init(self, customScript,  configurationAttributes):
        # an example of initializing global variables from script configuration
        if configurationAttributes.containsKey("registration_uri"):
            self.registrationUri = configurationAttributes.get("registration_uri").getValue2()
        return True   
```

3. `destroy(self, configurationAttributes)` : This method is called when a custom script fails to initialize or upon jans-auth service restarts. It can be used to free resource and objects created in the init() method
```
def destroy(self, configurationAttributes):
        print "OTP. Destroy"
        # cleanup code here
        return True

```

4. ` authenticate(self, configurationAttributes, requestParameters, step)` : The most important method which will encapsulate the logic for user credential verification / validation 
```
def authenticate(self, configurationAttributes, requestParameters, step):
        authenticationService = CdiUtil.bean(AuthenticationService)

        if (step == 1):
            # 1. obtain user name and password from UI
            # 2. verify if entry exists in database
            # 3. authenticationService.authenticate(user_name, user_password)
            # 4. return True or False

        elif step == 2:
            # 1. obtain credentials from UI
            # 2. validate the credentials
            # 3. return True or False
```

     
5. `prepareForStep(self, configurationAttributes, requestParameters, step)` : This method can be used to prepare variables needed to render the UI page and store them in a suitable context. 

```
    prepareForStep(self, configurationAttributes, requestParameters, step)
        # if (step == 1):
            # do this
        # if (step == 2)
             # do something else
        # 2. return True or False
 ```       

5.    `getExtraParametersForStep` :  Used to save session variables between steps.  The Jans-auth Server persists these variables to support stateless, two-step authentications even in a clustered environment.
```
      def getExtraParametersForStep(self, configurationAttributes, step):
        return Arrays.asList("paramName1", "paramName2", "paramName3")
```
6. `getCountAuthenticationSteps`: This method normally just returns 1, 2, or 3. In some cases, depending on the context like based on the user's country or department, you can decide to go for multistep or single step authentication.
  ``` 
   def getCountAuthenticationSteps(self, configurationAttributes):
       return 1
```
7. `getPageForStep`:  Used to specify the UI page you want to show for a given step.
```
    def getPageForStep(self, configurationAttributes, step):
        # Used to specify the page you want to return for a given step
        if (step == 1):
          return "/auth/login.xhtml"
        if (step == 2)
          return "/auth/enterOTP.xhtml"
```
8. `getNextStep` : Steps usually go incrementally as 1, 2, 3... unless you specify a case where it can be reset to a previous step, or skip a particular step based on business case.
```
    def getNextStep(self, configurationAttributes, requestParameters, step):
        # steps usually are incremented 1, 2, 3... unless you specify a case where it can be reset to a previous step, or skip a particular step based on 
        business case.
        return -1
```
9.   `getAuthenticationMethodClaims` :   Array of strings that are identifiers for authentication methods used in the authentication. In OpenID Connect, if the identity provider supplies an "amr" claim in the ID Token resulting from a successful authentication, the relying party can inspect the values returned and thereby learn details about how the authentication was performed.
```
def getAuthenticationMethodClaims(self, requestParameters):
        return Arrays.asList("pwd", "otp")
```        
10.    `getApiVersion` : This value is currently meant to be hardcoded to 11
     
```
 def getApiVersion(self):   
    return 11
```
    def isValidAuthenticationMethod(self, usageType, configurationAttributes):
        return True

    def getAlternativeAuthenticationMethod(self, usageType, configurationAttributes):
        return None

    
    def getLogoutExternalUrl(self, configurationAttributes, requestParameters):
        print "Get external logout URL call"
        return None

    def logout(self, configurationAttributes, requestParameters):
        # Provides an opportunity to notify some 3rd party apps or remote services about logout, perhaps to conduct some cleaning tasks there, or end user's session there too 
        # return True 
## Psuedo code: 
```


class PersonAuthentication(PersonAuthenticationType):
    def __init__(self, currentTimeMillis):
        self.currentTimeMillis = currentTimeMillis

    def init(self, customScript,  configurationAttributes):
        # This method is only called once during the script initialization (or jans-auth service restarts). 
        # It can be used for global script initialization, initiate objects etc
        return True   

    def destroy(self, configurationAttributes):
        # This method is called when a custom script fails to initialize or upon jans-auth service restarts. 
        # It can be used to free resource and objects created in the init() method
        return True
        
    def authenticate(self, configurationAttributes, requestParameters, step):
        authenticationService = CdiUtil.bean(AuthenticationService)

        if (step == 1):
            # 1. obtain user name and password from UI
            # 2. verify if entry exists in database
            # 3. authenticationService.authenticate(user_name, user_password)
            # 4. return True or False

        elif step == 2:
            # 1. obtain credentials from UI
            # 2. validate the credentials
            # 3. return True or False

    def prepareForStep(self, configurationAttributes, requestParameters, step):
        # 1. This method can be used to prepare variables needed to render the UI page and store them in a suitable context. 
        # if (step == 1):
            # do this
        # if (step == 2)
             # do something else
        # 2. return True or False
        

    def getExtraParametersForStep(self, configurationAttributes, step):
        # Used to save session variables between steps. 
        # The Jans-auth Server persists these variables to support stateless, two-step authentications even in a clustered environment.
        return Arrays.asList("paramName1", "paramName2", "paramName3")

    def getCountAuthenticationSteps(self, configurationAttributes):
        # This method normally just returns 1, 2, or 3. 
        # In some cases, depending on the context like based on the user's country or department, you can decide to go for multistep or single step 
        authentication.
        return 1

    def getPageForStep(self, configurationAttributes, step):
        # Used to specify the page you want to return for a given step
        if (step == 1):
          return "/auth/login.xhtml"
        if (step == 2)
          return "/auth/enterOTP.xhtml"

    def getNextStep(self, configurationAttributes, requestParameters, step):
        # steps usually are incremented 1, 2, 3... unless you specify a case where it can be reset to a previous step, or skip a particular step based on 
        business case.
        return -1

    def getAuthenticationMethodClaims(self, requestParameters):
        return None
        
    def getApiVersion(self):
        return 11

    def isValidAuthenticationMethod(self, usageType, configurationAttributes):
        return True

    def getAlternativeAuthenticationMethod(self, usageType, configurationAttributes):
        return None

    
    def getLogoutExternalUrl(self, configurationAttributes, requestParameters):
        print "Get external logout URL call"
        return None

    def logout(self, configurationAttributes, requestParameters):
        # Provides an opportunity to notify some 3rd party apps or remote services about logout, perhaps to conduct some cleaning tasks there, or end user's session there too 
        # return True   
```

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





