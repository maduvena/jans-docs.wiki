### Notes for me

1. Debugging a Python script - Try it out
2. Logout steps to be documented better

```
we can trigger it call from /logout.htm
Also there is another script io.jans.model.custom.script.type.session.ApplicationSessionType
It has 2 mehods startSession/endSession. Server calls endSession when we send request to endSessionEndpoint
Also there are 2 new methods onEvent/modifyActiveSessionsResponse in it
```
3. Interception script - note on "Level" - should be linked to Person Authentication section on Level

4. Note on `jansExternalUid`

5. How user provisioning works - link to the scripts


### Questions for Mike
1. Should all custom scripts implement Logout?
Incase of Social login, it may be not appropriate to sign out of the social login site because there may be other apps which are using the same session

2. 