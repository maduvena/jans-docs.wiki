```mermaid

sequenceDiagram
title Mapping OAuth Scopes to ACR

actor Person
participant Browser
participant Website
participant Auth Server
participant API


Website->>Browser: html form
Person->>Browser: Update PII
Browser->>Website: POST
Website->>API: 1. request some endpoint
API->>API:  2. Enforce<br> presence of <br> 'otp' scope<br> in  access_token
API->>Website: 3. 401 Unauthorized<br>WWW-Authenticate: Bearer error="insufficient_user_authentication" 
Website->>Browser: 4. redirect to AS
Browser->>Auth Server:5. authorize?acr_values=otp<br>&client_id=1234<br>&scope=otp + other scopes<br>&response_type=code<br>&client_id=____<br>&redirect_uri=____<br>&state=_____<br>&nonce=____<br>&prompt=login&login_hint=uid

critical [Authn Script]
Auth Server->>Auth Server: 6.a Get userid,<br>scopes from login_hint<br>return None if user<br>session is false
Auth Server->>Browser: 6.b Display OTP Page
Person->>Browser: 6.c enter OTP
Browser->>Auth Server: 6.d POST OTP form
Auth Server->>Auth Server: 6.e  validate OTP
Auth Server->>Auth Server: 6.f  add session variable scope_enforce= otp
end

Auth Server->>Browser: 7. redirect to callback
Browser->>Website: 8. callback URI
Website->>Auth Server: 9. /token + client creds
Auth Server->>Auth Server: 9a. Update token script is invoked. <br> read session variable scope-enforce <br> update scope of AT to include otp
Auth Server->>Website: 10. access_token, id_token,<br>refresh_token
Website->>API: 11. request some endpoint<br>(with new access_token)
API->>API: 12. verify the acess_token. It should contain the necessary scope i.e otp






```

### Before Step1:
1. Login step should have been carried out.
2. The client should be configured to return id_token (hybrid flow)
3. Update token script should be updated to return uid in id_token.
```

def modifyIdToken(self, jsonWebResponse, context):
        print "Update token script. Modify idToken: %s" % jsonWebResponse
        sessionIdService = CdiUtil.bean(SessionIdService)
        session = sessionIdService.getSessionByDn(context.getGrant().getSessionDn()) # fetch from persistence

        uid = session.getSessionAttributes().get("auth_user")                

        #custom claims
        jsonWebResponse.getClaims().setClaim("uid", uid)

        print "Update token script. After modify idToken: %s" % jsonWebResponse
        return True
```

### Step 5:
1. call /authorize endpoint with login_hint=userid

### Step 6a:
1. OTP script, get userId from login_hint
```
def prepareForStep(self, configurationAttributes, requestParameters, step):
     print "Prepare for steps %s" %step
     if (step ==1):
         try:
             userService = CdiUtil.bean(UserService)
             uid = ServerUtil.getFirstValue(requestParameters, "login_hint")
             identity = CdiUtil.bean(Identity)
             identity.setWorkingParameter("username", uid)

             return True
         except:
             print "OTP. Exception: '%s'" % (sys.exc_info()[1])
             return False

     else:
         return False
```

```
def authenticate(self, configurationAttributes, requestParameters, step):
        print("OTP, authentication for step %s" %step)
        authenticationService = CdiUtil.bean(AuthenticationService)
        identity = CdiUtil.bean(Identity)
        userService = CdiUtil.bean(UserService)
        username =  identity.getWorkingParameter("username")
        print username 

        #Here we set hard coded otp
        otp = '12345'           
        inputOtp = ServerUtil.getFirstValue(requestParameters, "loginForm:otpCode")
        print("Client end otp %s " %inputOtp)
        print("Server end otp %s" %otp)
        if otp == inputOtp:            
            print "OTP Authenticated"
            print CdiUtil.bean(SessionIdService).getSessionId()
            authenticationService.authenticate('username')
            # adding to session
            identity.setWorkingParameter("enforce_scope","otp")
            return True
        else:
            print("Wrong otp")
            return errorMessage("Wrong otp entered")
            return False

```

### After Step 9a: 

```
    def modifyAccessToken(self, accessToken, context):

        #read from session
	sessionIdService = CdiUtil.bean(SessionIdService)
	sessionId = sessionIdService.getSessionByDn(context.getGrant().getSessionDn()) # fetch from persistence

        enforce_scope = sessionId.getSessionAttributes().get("enforce_scope ")
	if enforce_scope not None:
               context.overwriteAccessTokenScopes(accessToken, Sets.newHashSet("existingScope1", "existingScope2", "mynewscope"))
```


### Update token script
### OTP script