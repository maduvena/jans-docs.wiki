# Contents

1. Overview
1. Default authentication method:
1. Writing a PersonAuthenticationType script
   * Essential building blocks of an authentication workflow
   * Class type, methods and psuedo code:
   * Writing UI pages:
   * Default pages bundled in the jans-auth.war are:
   * To override default pages listed above:
   * Directory structure for customization
   * Adding java libraries used in the custom script
   * Custom CSS files:
   * Custom image files:
   * Weld 3.0 managed beans containing commonly used functionality
1. Uses of Person Authentication script
* Implementing 2FA authentication mechanisms
* Implementing Multistep authentication
* Implementing Social logins
* Proactively perform fraud detection
1. Testing an authentication flow
1. FAQs

# Overview
The Jans-Auth Server leverages interception scripts of `PersonAuthenticationType` to facilitate complex multi-step, multi-factor authentication workflows
The authentication flow in the Jans Server is driven by the openID spec. The authorization request to the OP (Jans server) contains an optional query parameter called acr_values which is used by the OP to pick an interception script which will be run when `/authorize` endpoint (Authentication flow) is invoked. The name of each script corresponds with its `acr` value in the Jans-Auth Server.

<br/>Typically, a `PersonAuthenticationType` script can be used to:
* introduce a new 2FA authentication mechanism
* customise multistep authentication
* offer Social logins
* proactively perform fraud detection and block the user.

# Default authentication method: 
# Writing a PersonAuthenticationType script 
## Essential building blocks of an authentication workflow
1. Custom script
2. UI pages
3. Third party libraries.

![Flow chart](https://github.com/maduvena/jans-docs/blob/main/images/PersonAuthenticationFlow.png)

Jans-auth comprises of a number of beans, configuration files and Facelets (JSF) views, packaged as a WAR module. That means custom scripts and custom pages (JSF facelets) can make use of business logic already encapsulated in the Weld managed beans. The following sections explain how authentication flow can be built using a custom script. 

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
11. `isValidAuthenticationMethod` : This method is used to check if the authentication method is in a valid state. For example we can check there if a 3rd party mechanism is available to authenticate users. As a result it should either return True or False.

```
    def isValidAuthenticationMethod(self, usageType, configurationAttributes):
        return True
```

12. `getAlternativeAuthenticationMethod` : This method is called only if the current authentication method is in an invalid state. Hence authenticator calls it only if isValidAuthenticationMethod returns False. As a result it should return the reserved authentication method name. 
```
    def getAlternativeAuthenticationMethod(self, usageType, configurationAttributes):
        return None
```

13.  `getLogoutExternalUrl` : Returns the 3rd-party URL that is used to end session routines. The control from this Third party URL should re-direct user back to /oxauth/logout.htm again with empty URL query string. Jans-Auth server will then continue of the extended logout flow, restore the original URL query string, and send user to `/jans-auth/end_session` to complete it.
```   
    def getLogoutExternalUrl(self, configurationAttributes, requestParameters):
        return None
```
14. `logout` : This method is not mandatory. It can be used in cases when you need to execute specific logout logic in the authentication script when jans-auth receives an end session request to the /oxauth/logout.htm endpoint (which receives the same set of parameters than the usual end_session endpoint). This method should return True or False; when False jans-auth stops processing the end session request workflow.
```
def logout(self, configurationAttributes, requestParameters):
        
        return True 
```

## Writing UI pages:
All pages are **xhtml** files. 

### Default pages bundled in the `jans-auth.war` are: 
* Login page: [login.xhtml](https://github.com/JanssenProject/jans/blob/main/jans-auth-server/server/src/main/webapp/login.xhtml)
* Authorization page: [authorize.xhtml](https://github.com/JanssenProject/jans/blob/main/jans-auth-server/server/src/main/webapp/authorize.xhtml)
* Logout page: [logout.xhtml](https://github.com/JanssenProject/jans/blob/main/jans-auth-server/server/src/main/webapp/logout.xhtml)
* Error page: [error.xhtml](https://github.com/JanssenProject/jans/blob/main/jans-auth-server/server/src/main/webapp/error.xhtml)

### To override default pages listed above:
1. Put a modified `login.xhtml` or `authorize.xhtml` or `error.xhtml` or `logout.xhtml` under `/opt/gluu/jetty/jans-auth/custom/pages/`

### Directory structure for customization
```
/opt/jans/jetty/jans-auth/
|-- custom
|   |-- i18n (resource bundles)
|   |-- libs (library files used by custom script)
|   |-- pages (web pages)
|   `-- static (images and css files) 
```
### Custom web pages 
1. If `enterOTP.xhtml` is your webpage for step 2 of authentication, place under `/opt/jans/jetty/jans-auth/custom/pages/enterOTP.xhtml`
2. Reference it in the custom script as follows:
```
    def getPageForStep(self, configurationAttributes, step):
        # Used to specify the page you want to return for a given step
        if (step == 1):
          return "/auth/login.xhtml"
        if (step == 2)
          return "/auth/enterOTP.xhtml"
```


### Customized resource bundles:
The `.properties` files should be placed in the following file under this path : `/opt/jans/jetty/jans-auth/custom/i18n/jans-auth.properties`
Following are the resource bundle names to support other languages which should be placed under the same folder `/opt/jans/jetty/jans-auth/custom/i18n/jans-auth.properties`
```
jans-auth_en.properties
jans-auth_bg.properties
jans-auth_de.properties
jans-auth_es.properties
jans-auth_fr.properties
jans-auth_it.properties
jans-auth_ru.properties
jans-auth_tr.properties
````
The contents of the above files placed inside `/opt/jans/jetty/jans-auth/custom/i18n/` override [the default .properties file bundled with the jans-auth.war](https://github.com/JanssenProject/jans/blob/main/jans-auth-server/server/src/main/resources/) 

To add translation for a language that is not yet supported, create new properties file in resource folder and name it jans-auth_[language_code].properties, then add language code as supported-locale to the [faces-config.xml](https://github.com/JanssenProject/jans/blob/main/jans-auth-server/server/src/main/resources/faces-config.xml).

### Custom CSS files:

1. Place the file in `/opt/gluu/jetty/jans-auth/custom/static/stylesheet/theme.css`
2. Reference it in .xhtml file using the URL `https://your.jans.server/jans-auth/ext/resources/stylesheet/theme.css` or `/jans-auth/ext/resources/stylesheet/theme.css`

### Custom image files:
1. All images should be placed under `/opt/gluu/jetty/jans-auth/custom/static/img`
2. Reference it in .xhtml file using the URL `https://your.jans.server/oxauth/ext/resources/img/fileName.png` or `/oxauth/ext/resources/img/fileName.jpg`

## Ready-to-use code in Custom script:  
Jans-auth server uses Weld 3.0 (JSR-365 aka CDI 2.0) for managed beans. The most important aspects of business logic are implemented through a set of beans some of which are listed below:

1. [io.jans.as.server.service.AuthenticationService](https://github.com/JanssenProject/jans/blob/main/jans-auth-server/server/src/main/java/io/jans/as/server/service/AuthenticationService.java) : Allows to authenticate a user or obtain the current authenticated user
Relevant methods:

|Signature|Description|
|-|-|
|`boolean authenticate(String userName)`|Performs authentication for the user whose identifier (`userName`) is passed as parameter|
|`boolean authenticate(String userName, String password)`|Performs authentication for the user whose identifier (`userName`) is passed as parameter. The `password` supplied must be the correct password of the user in question|
|`User getAuthenticatedUser()`|Returns a representation of the currently authenticated user. `null` if no user is currently authenticated. See [User](#class-user) data object|

2. [io.jans.as.server.auth.Authenticator](https://github.com/JanssenProject/jans/blob/main/jans-auth-server/server/src/main/java/io/jans/as/server/auth/Authenticator.java) : This class is mainly used in facelets templates for authentication flows to proceed in the sequence of steps.
Relevant methods:

|Signature|Description|
|-|-|
|boolean authenticate()|Makes the authentication flow proceed by calling the `authenticate` method of the custom script|
|String prepareAuthenticationForStep()|Makes the authentication flow proceed by calling the `prepareForStep` method of the custom script|

3. [UserService](https://github.com/JanssenProject/jans/blob/main/jans-auth-server/server/src/main/java/io/jans/as/server/service/UserService.java): Allows CRUD of users in the local persistence.

Relevant methods:

|Signature|Description|
|-|-|
|`User addUser(User user, boolean active)`|Creates a new user based on the representation passed as parameter. `active` parameter denotes whether user status (`gluuStatus` attribute) will be `active` or `register`|
|`User addUserAttribute(String userId, String attributeName, String attributeValue)`|Adds an attribute to the user identified by `userId` in the database with the name and value passed. Returns a representation of the modified user or `null` in case of failure or if such name/attribute is already part of such user|
|`boolean addUserAttribute(User user, String attributeName, String attributeValue)`|Adds an attribute to the `user` object with the name and value passed. This method only alters the `user` argument and does not persist changes. Returns `false` if such name/attribute is already part of `user`
|`User addUserAttributeByUserInum(String userInum, String attributeName, String attributeValue)`|Adds an attribute to the user whose `inum`  attribute (in the database) equals to `userInum` using the name and value passed. Returns a representation of the modified user or `null` in case of failure or if such name/attribute is already part of such user|
|`CustomAttribute getCustomAttribute(User user, String attributeName)`|Gets a representation of the attribute whose name is passed for the user in question (`user`). Returns `null` if no such attribute is populated|
|`String getDnForUser(String inum)`|Obtains the DN (distinguished name) of the user whose `inum` attribute equals to `userInum` (no check that such user may exist is actually made)|
|`User getUser(String userId, String... returnAttributes)`|Retrieves a user representation for the user identified with `userId` containing only the attributes requested (`returnAttributes`). `null` is returned if no such user exists|
|`User getUserByAttribute(String attributeName, String attributeValue)`|Retrieves a user (first available) such that the attribute referenced (`attributeName`) has the value passed (`attributeValue`). `null` is returned if no such user exists|
|`String getUserInum(String userId)`|Retrieves the `inum` database attribute for the user identified with `userId`.`null` is returned if no such user exists|
|`User removeUserAttribute(String userId, String attributeName, String attributeValue)`|Removes `attributeValue` from the values of the attribute whose name is passed (`attributeName`) for the user identified with `userId`|
|`User replaceUserAttribute(String userId, String attributeName, String oldAttributeValue, String newAttributeValue)`|Updates the user identified with `userId` by replacing the value of the attribute `attributeName` with the value passed. `null` is returned if no such user exists|
|`void setCustomAttribute(User user, String attributeName, String attributeValue)`|Sets the value of the attribute `attributeName` with the single value `attributeValue` for the user representation passes as parameter. This method does not persist changes|
|`User updateUser(User user)`|Updates the user represented by `user` object in the database|

4. [User](https://github.com/JanssenProject/jans/blob/main/jans-auth-server/common/src/main/java/io/jans/as/common/model/common/User.java): A class employed to represent a user entry in the persistence. Provides getters and setters to retrieve and assign value(s) for attributes

5. [CustomAttribute](https://github.com/JanssenProject/jans/blob/main/jans-orm/model/src/main/java/io/jans/orm/model/base/CustomAttribute.java) : A class that models an attribute. An attribute has a name and a collection of associated values

6. [Identity](https://github.com/JanssenProject/jans/blob/main/jans-core/service/src/main/java/io/jans/model/security/Identity.java) : Mainly used to carry data between steps of authentication flows.

|Signature|Description|
|-|-|
|`Object getWorkingParameter(String name)`|Retrieves a working parameter by name previously set via `setWorkingParameter`|
|`void setWorkingParameter(String name, Object value)`|Binds data to a name for further use in an authentication flow. Recommended values to store are `String`s|
|`SessionId getSessionId()`|Retrieves a reference to the associated server session object, see [SessionId](https://github.com/JanssenProject/jans/blob/main/jans-auth-server/server/src/main/java/io/jans/as/server/model/common/SessionId.java)|

#### Class: `HttpService`
|Description|Managed bean|Project|Full name|References|
|-|-|-|-|-|
|Provides utility methods to execute HTTP requests, manipulate responses, etc.|Yes (ApplicationScoped)|oxauth-server|`org.gluu.oxauth.service.net.HttpService`|[code](https://github.com/GluuFederation/oxAuth/blob/version_4.1.0/Server/src/main/java/org/gluu/oxauth/service/net/HttpService.java)|

Relevant methods:

|Signature|Description|
|-|-|
|`HttpClient getHttpsClient()`|Returns an instance of `org.apache.http.client.HttpClient` (see oxcore-util class [SslDefaultHttpClient](https://github.com/GluuFederation/oxCore/blob/version_4.1.0/oxUtil/src/main/java/org/gluu/net/SslDefaultHttpClient.java))|
|`HttpServiceResponse executeGet(HttpClient httpClient, String requestUri)`|Perform a GET on the URI requested. Returns an instance of `org.gluu.oxauth.model.net.HttpServiceResponse` (a wrapper on `org.apache.http.HttpResponse`)|
|`byte[] getResponseContent(HttpResponse httpResponse)`|Consumes the bytes of the associated response. Returns `null` if the response status code is not 200 (OK)|

### Category: Cache

#### Class: `CacheService`

|Description|Managed bean|Project|Full name|References|
|-|-|-|-|-|
|Provides a unified means to interact with the underlying cache provider configured in the Gluu Server|Yes (ApplicationScoped)|oxcore-service|`org.gluu.service.CacheService`|[code](https://github.com/GluuFederation/oxCore/blob/version_4.1.0/oxService/src/main/java/org/gluu/service/CacheService.java)|

Relevant methods:

|Signature|Description|
|-|-|
|`void clear()`|Flushes the whole cache|
|`Object get(String key)`|Retrieves the value of `key` in the cache. `null` if there is no such key present|
|`void put(int expirationInSeconds, String key, Object object)`|Puts an object in the cache associated to the key passed. An expiration in seconds can be provided|
|`put(String key, Object object)`|Puts an object in the cache associated to the key passed. The expiration used is the default expiration configured in Gluu|
|`void remove(String key)`|Removes an entry from the cache|

See also: [Cache Provider](https://gluu.org/docs/ce/reference/cache-provider-prop/)

### Category: JSF

#### Class: `FacesService`

|Description|Managed bean|Project|Full name|References|
|-|-|-|-|-|
|Provides utilities to properly build encoded URLs and make redirections. This class is often used in custom scripts|Yes (RequestScoped)|oxcore-jsf-util|`org.gluu.jsf2.service.FacesService`|[code](https://github.com/GluuFederation/oxCore/blob/version_4.1.0/oxJsfUtil/src/main/java/org/gluu/jsf2/service/FacesService.java)|

Relevant methods:

|Signature|Description|
|-|-|
|`void redirectToExternalURL(String url)`|Redirects the user's browser to the URL passed as parameter|
|`String encodeParameters(String url, Map<String, Object> parameters)`|Builds a URL by appending query parameters as supplied in `parameters` map. Every value in the map is properly URL-encoded|

#### Class: `FacesMessages`

|Description|Managed bean|Project|Full name|References|
|-|-|-|-|-|
|Allows manipulation of JSF context messages|No|oxcore-jsf-util|`org.gluu.jsf2.message.FacesMessages`|[code](https://github.com/GluuFederation/oxCore/blob/version_4.1.0/oxJsfUtil/src/main/java/org/gluu/jsf2/message/FacesMessages.java)|

Relevant methods:

|Signature|Description|
|-|-|
|`void add(Severity severity, String message)`|Adds a message to the JSF context with the severity (`javax.faces.application.FacesMessage.Severity`) specified|
|`void clear()`|Clears the messages of the JSF context|
|`String evalAsString(String expression)`|Evaluates an EL expression using the JSF context and returns the result as a String|
|`void setKeepMessages()`|Sets the "keep messages" property of the JSF flash|

See also: ["Displaying error conditions to end-users"](#example-displaying-error-conditions-to-end-users)

### Category: Miscellaneous Utilities

#### Class: `CdiUtil`

|Description|Managed bean|Project|Full name|References|
|-|-|-|-|-|
|Allows to obtain references of managed beans. This is particularly useful in custom scripts|No|oxcore-service|`org.gluu.service.cdi.util.CdiUtil`|[code](https://github.com/GluuFederation/oxCore/blob/version_4.1.0/oxService/src/main/java/org/gluu/service/cdi/util/CdiUtil.java)|

Relevant methods:

|Signature|Description|
|-|-|
|<T> T bean(Class<T> clazz)|Gets the managed bean belonging to the class passed as parameter|

Example (jython code):

```
from org.gluu.oxauth.service import UserService
from org.gluu.oxauth.service import AuthenticationService
...
userService = CdiUtil.bean(UserService)
authenticationService = CdiUtil.bean(AuthenticationService)
```

#### Class: `StringHelper`

|Description|Managed bean|Project|Full name|References|
|-|-|-|-|-|
|Provides many utility methods that often arise in the manipulation of Strings|No|oxcore-util|`org.gluu.util.StringHelper`|[code](https://github.com/GluuFederation/oxCore/blob/version_4.1.0/oxUtil/src/main/java/org/gluu/util/StringHelper.java)|

Relevant methods:see "References" column.

#### Class: `EncryptionService`

|Description|Managed bean|Project|Full name|References|
|-|-|-|-|-|
|Allows to encrypt/decrypt strings using a 3DES cipher whose salt is found in chroot at `/etc/gluu/conf/salt`|Yes (ApplicationScoped)|oxauth-server|`org.gluu.oxauth.service.EncryptionService`|[code](https://github.com/GluuFederation/oxAuth/blob/version_4.1.0/Server/src/main/java/org/gluu/oxauth/service/EncryptionService.java)|

Relevant methods:

|Signature|Description|
|-|-|
|String decrypt(String encryptedString)|Decrypts the encrypted string supplied|
|Properties decryptAllProperties(Properties connectionProperties)|Returns a `java.util.Properties` object with all decrypted values found in `connectionProperties`|
|`String encrypt(String unencryptedString)`|Encrypts the string supplied|

## Adding java libraries used in the custom script
Details of this mentioned in the [link](https://github.com/maduvena/jans-docs/wiki/Interception-scripts--(or--Custom-scripts)#using-java-libraries-in-a-script)

# Uses of Person Authentication script

## Implementing 2FA authentication mechanisms
1. FIDO2
2. SMS OTP - Twilio
3. Email OTP 
4. 

## Implementing Multistep authentication
1. Redirect to previous step

## Implementing Social logins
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





