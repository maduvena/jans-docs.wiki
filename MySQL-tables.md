
| Table names           |
|-|
| agmFlow                    |
| agmFlowRun                 |
| jansAdminConfDyn           |
| jansAppConf                |
| jansAttr                   |
| jansCache                  |
| jansCibaReq                |
| jansClnt                   |
| jansClntAuthz              |
| jansCustomScr              |
| jansDeviceRegistration     |
| jansDocument               |
| jansFido2AuthnEntry        |
| jansFido2RegistrationEntry |
| jansGrant                  |
| jansGrp                    |
| jansInumMap                |
| jansMetric                 |
| jansOrganization           |
| jansPairwiseIdentifier     |
| jansPar                    |
| jansPassResetReq           |
| jansPerson                 |
| jansPushApp                |
| jansPushDevice             |
| jansRp                     |
| jansScope                  |
| jansScr                    |
| jansSectorIdentifier       |
| jansSessId                 |
| jansSsa                    |
| jansStatEntry              |
| jansToken                  |
| jansU2fReq                 |
| jansUmaPCT                 |
| jansUmaRPT                 |
| jansUmaResource            |
| jansUmaResourcePermission  |

### agmFlow

| Field             | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id            | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass       | varchar(48)  | YES  |     | NULL    |       |
| dn                | varchar(128) | YES  |     | NULL    |       |
| agFlowQname       | varchar(64)  | YES  |     | NULL    |       |
| agFlowMeta        | text         | YES  |     | NULL    |       |
| jansScr           | text         | YES  |     | NULL    |       |
| jansEnabled       | smallint     | YES  |     | NULL    |       |
| jansScrError      | text         | YES  |     | NULL    |       |
| agFlowTrans       | text         | YES  |     | NULL    |       |
| jansRevision      | int          | YES  |     | NULL    |       |
| jansCustomMessage | varchar(128) | YES  |     | NULL    |       |

### agmFlowRun


| Field             | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id            | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass       | varchar(48)  | YES  |     | NULL    |       |
| dn                | varchar(128) | YES  |     | NULL    |       |
| jansId            | varchar(128) | YES  |     | NULL    |       |
| agFlowSt          | text         | YES  |     | NULL    |       |
| agFlowEncCont     | mediumtext   | YES  |     | NULL    |       |
| jansCustomMessage | varchar(128) | YES  |     | NULL    |       |
| exp               | datetime(3)  | YES  |     | NULL    |       |
