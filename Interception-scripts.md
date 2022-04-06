# Contents
1. [Overview]()
1. [Types of Interception scripts in Jans server]()
1. Client specific implementations

# Overview
Interception scripts can be used to implement custom business logic for authentication, authorization and more in a way that is upgrade-proof and doesn't require forking the Gluu Server code. Each type of script is described by a Java interface -- i.e. which methods are required.

The web interface for Custom Scripts can be accessed by navigating to Configuration > Manage Custom Scripts.

# Types of Interception scripts in Jans server