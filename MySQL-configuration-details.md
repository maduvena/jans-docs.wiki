### MySQL as choice for Persistence
While installing the Jans Server, the administrator will be presented a menu of the possible choices for the persistence layer (LDAP, MySQL, Couchbase, Postgres etc). 
MySQL database can be installed in 2 possible ways and the administrator will be prompted to make this choice during installation:
1. **Locally** : 
<br>The administrator can configure:
*  RDBM username
*  RDBM password
*  RDBM database name
2. **Remotely** :
<br>The administrator will be prompted to configure:
*  RDBM username
*  RDBM password
*  RDBM port
*  RDBM database
*  RDBM host

### Database configurations:
1. The database configurations are stored in `/etc/gluu/conf/sql.properties`
2. 