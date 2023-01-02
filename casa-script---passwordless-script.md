### Multiple authentication mechanisms

Janssen's authentication server can integrate with any number of authentication mechanisms from different vendors. Factoring the pros and cons of each method, organizations and users can select the most suitable one.

The `PersonAuthenticationType` script can be tweaked to simultaneously offer multiple authentication mechanisms like Biometric authentication, SMS OTP authentication, FIDO2 authentication, email OTP etc. Subsequently, the user can select his preferred authentication method and sign in using his credentials. 

![image](https://user-images.githubusercontent.com/12072533/210232644-5fa4526a-2804-4b5f-85fe-1a01895a7238.png)

### Authentication flow

```
sequenceDiagram
autonumber

    title User selects authentication mechanism
    User agent->>Jans AS: Invoke /authorize endpoint
    Jans AS->>User agent: Present "username" only screen <br/> OR <br/>username - password screen
    User agent->>Jans AS: Present username <br/> OR username and  password
    Jans AS ->> Jans AS: verify user
    Jans AS->>User agent: Show UI for preferred authentication method, <br>and also a link "Alternate way to sign in"
    loop n times - (enter creds or select alternate way to sign in)
        User agent->>Jans AS: Enter credentials (Or click on "Alternate way to sign in")
        Jans AS-->User agent: Present page for authentication or 
    end
Jans AS->Social login Identity Provider: 4. Redirects login request to IDP

loop n times - (multistep authentication)
Social login Identity Provider->User agent: 5. present login screen
User agent->Social login Identity Provider: 6. present credentials
end

Social login Identity Provider->Jans AS: 7. return id_token, user claims
Jans AS->Jans AS: 8. validate id_token,\ncreate internal Jans session
opt if new user
  Jans AS->Jans AS: 9. Dynamic enrollment or registration
end

Jans AS->User agent: 10. write Jans session cookie
```
