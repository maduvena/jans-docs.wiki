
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

### jansAdminConfDyn

| Field        | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id       | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass  | varchar(48)  | YES  |     | NULL    |       |
| dn           | varchar(128) | YES  |     | NULL    |       |
| c            | varchar(2)   | YES  |     | NULL    |       |
| ou           | varchar(64)  | YES  |     | NULL    |       |
| description  | varchar(768) | YES  |     | NULL    |       |
| inum         | varchar(64)  | YES  |     | NULL    |       |
| displayName  | varchar(128) | YES  |     | NULL    |       |
| jansConfDyn  | text         | YES  |     | NULL    |       |
| o            | varchar(64)  | YES  |     | NULL    |       |
| jansRevision | int          | YES  |     | NULL    |       |

### jansAppConf

| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id                | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass           | varchar(48)  | YES  |     | NULL    |       |
| dn                    | varchar(128) | YES  |     | NULL    |       |
| c                     | varchar(2)   | YES  |     | NULL    |       |
| ou                    | varchar(64)  | YES  |     | NULL    |       |
| description           | varchar(768) | YES  |     | NULL    |       |
| displayName           | varchar(128) | YES  |     | NULL    |       |
| jansHostname          | varchar(64)  | YES  |     | NULL    |       |
| jansLastUpd           | datetime(3)  | YES  |     | NULL    |       |
| jansManager           | varchar(64)  | YES  |     | NULL    |       |
| jansOrgProfileMgt     | smallint     | YES  |     | NULL    |       |
| jansScimEnabled       | smallint     | YES  |     | NULL    |       |
| jansEmail             | json         | YES  |     | NULL    |       |
| jansSmtpConf          | json         | YES  |     | NULL    |       |
| jansSslExpiry         | varchar(64)  | YES  |     | NULL    |       |
| jansStatus            | varchar(16)  | YES  |     | NULL    |       |
| jansUrl               | varchar(64)  | YES  |     | NULL    |       |
| inum                  | varchar(64)  | YES  |     | NULL    |       |
| o                     | varchar(64)  | YES  |     | NULL    |       |
| jansAuthMode          | varchar(64)  | YES  |     | NULL    |       |
| jansDbAuth            | json         | YES  |     | NULL    |       |
| jansLogViewerConfig   | varchar(64)  | YES  |     | NULL    |       |
| jansLogConfigLocation | varchar(64)  | YES  |     | NULL    |       |
| jansCacheConf         | text         | YES  |     | NULL    |       |
| jansDocStoreConf      | text         | YES  |     | NULL    |       |
| jansSoftVer           | varchar(64)  | YES  |     | NULL    |       |
| userPassword          | varchar(256) | YES  |     | NULL    |       |
| jansConfDyn           | text         | YES  |     | NULL    |       |
| jansConfErrors        | text         | YES  |     | NULL    |       |
| jansConfStatic        | text         | YES  |     | NULL    |       |
| jansConfWebKeys       | text         | YES  |     | NULL    |       |
| jansWebKeysSettings   | varchar(64)  | YES  |     | NULL    |       |
| jansConfApp           | text         | YES  |     | NULL    |       |
| jansRevision          | int          | YES  |     | NULL    |       |


###  jansAttr       

| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id                | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass           | varchar(48)  | YES  |     | NULL    |       |
| dn                    | varchar(128) | YES  |     | NULL    |       |
| description           | varchar(768) | YES  | MUL | NULL    |       |
| displayName           | varchar(128) | YES  | MUL | NULL    |       |
| jansAttrEditTyp       | json         | YES  |     | NULL    |       |
| jansAttrName          | varchar(64)  | YES  | MUL | NULL    |       |
| jansAttrOrigin        | varchar(64)  | YES  | MUL | NULL    |       |
| jansAttrSystemEditTyp | varchar(64)  | YES  |     | NULL    |       |
| jansAttrTyp           | varchar(64)  | YES  |     | NULL    |       |
| jansClaimName         | varchar(64)  | YES  |     | NULL    |       |
| jansAttrUsgTyp        | varchar(64)  | YES  |     | NULL    |       |
| jansAttrViewTyp       | json         | YES  |     | NULL    |       |
| jansSAML1URI          | varchar(64)  | YES  |     | NULL    |       |
| jansSAML2URI          | varchar(64)  | YES  |     | NULL    |       |
| jansStatus            | varchar(16)  | YES  |     | NULL    |       |
| inum                  | varchar(64)  | YES  | MUL | NULL    |       |
| jansMultivaluedAttr   | smallint     | YES  |     | NULL    |       |
| jansHideOnDiscovery   | smallint     | YES  |     | NULL    |       |
| jansNameIdTyp         | varchar(64)  | YES  |     | NULL    |       |
| jansScimCustomAttr    | smallint     | YES  |     | NULL    |       |
| jansSourceAttr        | varchar(64)  | YES  |     | NULL    |       |
| seeAlso               | varchar(64)  | YES  |     | NULL    |       |
| urn                   | varchar(128) | YES  |     | NULL    |       |
| jansRegExp            | varchar(64)  | YES  |     | NULL    |       |
| jansTooltip           | varchar(64)  | YES  |     | NULL    |       |
| jansValidation        | tinytext     | YES  |     | NULL    |       |

            
### jansCache                  

| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id      | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass | varchar(48)  | YES  |     | NULL    |       |
| dn          | varchar(128) | YES  |     | NULL    |       |
| uuid        | varchar(64)  | YES  |     | NULL    |       |
| iat         | datetime(3)  | YES  |     | NULL    |       |
| exp         | datetime(3)  | YES  |     | NULL    |       |
| del         | smallint     | YES  | MUL | NULL    |       |
| dat         | text         | YES  |     | NULL    |       |

### jansCibaReq             
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
   
### jansClnt                   
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansClntAuthz              
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansCustomScr              
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansDeviceRegistration     
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansDocument               
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansFido2AuthnEntry        
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansFido2RegistrationEntry 
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansGrant                  
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansGrp                    
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansInumMap                
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansMetric                 
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansOrganization           
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansPairwiseIdentifier     
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansPar                    
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansPassResetReq           
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansPerson                 
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|


### jansPushApp                
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|


### jansPushDevice             
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansRp                     
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansScope                  
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansScr                    
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansSectorIdentifier       
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansSessId                 
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansSsa                    
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansStatEntry              
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansToken                  
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansU2fReq                 
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansUmaPCT                 
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansUmaRPT                 
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansUmaResource            
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

### jansUmaResourcePermission  
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|

