By overriding the interface methods in [PersistenceType]
(https://github.com/JanssenProject/jans/blob/vreplace-janssen-version/jans-core/script/src/main/java/io/jans/model/custom/script/type/persistence/PersistenceType.java) inside a custom script you can

1. Load initialization data from DB or initialize services after the creation of Entry Manager. 
2. Release resources, terminate services etc. after the destruction of Entry Manager.
3. Create hashed passwords using any method from this [enum](https://github.com/JanssenProject/jans/blob/main/jans-orm/core/src/main/java/io/jans/orm/operation/auth/PasswordEncryptionMethod.java), instead of the native/default SSHA256
4. Compare hashed passwords

!!! Information: 
What is Entry Manager?
The Janssen server's Peristence Layer can be any one of LDAP, MySQL database, Postgres database, Couchbase etc. 
Information about an entity (person, session, client, scripts etc) constitutes an Entry.
The Entry Manager (CRUD operations) implementation for each type of Persistence is available in the Janssen server and the relevant Entry Manager ( LDAPEntryManager, SQLEntryManager, etc.) is created when the server starts up. 

### Usage:
The Jans-Auth server contains a [`PeristenceType`](https://github.com/JanssenProject/jans/blob/vreplace-janssen-version/docs/script-catalog/persistence_extension/PersistenceExtension.py) script.
