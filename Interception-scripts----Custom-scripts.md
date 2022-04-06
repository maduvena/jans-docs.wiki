# Contents
1. [Overview]()
1. [Implementation language - Jython](https://github.com/maduvena/jans-docs/wiki/Interception-scripts---Custom-scripts#implementation-language---jython)
1. [Types of Interception scripts in Jans server]()
1. [Common methods in any Custom script]()
1. Properties of a custom script
1. CRUD operations for custom scripts
1. Client specific implementations
1. FAQs and troubleshooting

# Overview

Interception scripts (or custom scripts)  allow you to define custom business logic for various features offered by the Jans server - implenting a 2FA authentication method, consent gathering, client registration, adding business specific claims to ID token or Access_token to name a few.
Scripts can easily be upgraded and doesn't require forking the Jans Server code. 

# Implementation language - Jython
Interception scripts are written in [Jython](http://www.jython.org/), enabling Java or Python libraries to be imported. While the syntax of the script requires Python, most of the functionality can be written in Java.

## Using Python libraries

You can only use libraries that are written in **Pure Python**. As an example, importing a Python class which is a wrapper around a library written in C is not supported by the Jans server.

Pure Python libraries can also be added to /opt/jans/python/libs


## Using Java libraries
Steps:
1. Add library jars to `/opt/jans/jetty/jans-auth/custom/libs/`
2. Edit /opt/jans/jetty/jans-auth/webapps/oxauth.xml and add the following line replacing the word `library-name` with the actual name of the library:
```
<Set name="extraClasspath">/opt/gluu/jetty/oxauth/custom/libs/library-name.jar</Set>
```
3. Restart jans-auth service
`systemctl restart jans-auth` 

# Types of Interception scripts in Jans server
Custom scripts are classified into various types, each of which represents a feature of the Jans server and is described by a java interface whose methods should be overridden to implement your business case.

# Common methods in any Custom script
* `init(self, customScript, configurationAttributes)` :	This method is only called once during the script initialization (or jans-auth service restarts). It can be used for global script initialization, initiate objects etc

* `destroy(self, configurationAttributes)`:	This method is called when a custom script fails to initialize or upon jans-auth service restarts. It can be used to free resource and objects created in the init() method

* `getApiVersion(self, configurationAttributes, customScript)` : The getApiVersion method allows API changes in order to do transparent migration from an old script to a new API. Only include the customScript variable if the value for getApiVersion is greater than 10


 