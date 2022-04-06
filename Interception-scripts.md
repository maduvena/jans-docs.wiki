# Contents
1. [Overview]()
1. Written in Jython
1. [Types of Interception scripts in Jans server]()
1. Client specific implementations

# Overview

Interception scripts allow you to define custom business logic for various features offered by the Jans server - Authentication, consent gathering, client registration, adding business specific claims to ID token or Access_token to name a few.
Scripts can easily be upgraded and doesn't require forking the Jans Server code. 

# Implementation language - Jython
Interception scripts are written in [Jython](http://www.jython.org/), enabling Java or Python libraries to be imported. While the syntax of the script requires Python, most of the functionality can be written in Java.

## Using Python libraries

You can only use libraries that are written in **Pure Python**. In other words, importing a Python class which is a wrapper around a library written in C is not supported by the Jans server.



## Using Java libraries

While the syntax of the script requires Python, most of the functionality can be written in Java.

# Types of Interception scripts in Jans server
Custom scripts are classified into various types, each of which represents a feature of the Jans server and is described by a java interface whose methods should be overridden to implement your business case.

 