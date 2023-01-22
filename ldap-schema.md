---
tags:
  - administration
  - reference
  - database
---
|DN|
|-|
|o=jans|
|ou=people,o=jans|
|ou=groups,o=jans|
|ou=attributes,o=jans|
|ou=scopes,o=jans|
|ou=clients,o=jans|
|ou=stat,o=jans|
|ou=par,o=jans|
|ou=sessions,o=jans|
|ou=tokens,o=jans|
|ou=authorizations,o=jans|
|ou=scripts,o=jans|
|ou=resetPasswordRequests,o=jans|
|ou=uma,o=jans|
|ou=resources,ou=uma,o=jans|
|ou=pct,ou=uma,o=jans|
|ou=push,o=jans|
|ou=application,ou=push,o=jans|
|ou=device,ou=push,o=jans|
|ou=u2f,o=jans|
|ou=registration_requests,ou=u2f,o=jans|
|ou=authentication_requests,ou=u2f,o=jans|
|ou=registered_devices,ou=u2f,o=jans|
|ou=metric,o=jans|
|ou=sector_identifiers,o=jans|
|ou=ciba,o=jans|
|ou=trustRelationships,o=jans|
|ou=ssa,o=jans|

## ObjectClasses

| ObjectClasses|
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

### ObjectClass: agmFlow

| Field             |Description |
| -| -|
| doc_id            | |
| objectClass       | |
| dn                | |
| agFlowQname       | |
| agFlowMeta        | |
| jansScr           | |
| jansEnabled       | |
| jansScrError      | |
| agFlowTrans       | |
| jansRevision      | |
| jansCustomMessage | |

### agmFlowRun


| Field             | Description |
| -| -|
| doc_id            | |
| objectClass       | |
| dn                | |
| jansId            | |
| agFlowSt          | |
| agFlowEncCont     | |
| jansCustomMessage | |
| exp               | |

### jansAdminConfDyn

| Field        |Description |
|  -| -|
| doc_id       |       |
| objectClass  | |
| dn           | |
| c            | |
| ou           | |
| description  | |
| inum         | |
| displayName  | |
| jansConfDyn  | |
| o            | |
| jansRevision | |

### jansAppConf

| Field                 | |
| -| -|
| doc_id                | |
| objectClass           | |
| dn                    | |
| c                     | |
| ou                    | |
| description           | |
| displayName           | |
| jansHostname          | |
| jansLastUpd           | |
| jansManager           | |
| jansOrgProfileMgt     | |
| jansScimEnabled       | |
| jansEmail             | |
| jansSmtpConf          | |
| jansSslExpiry         | |
| jansStatus            | |
| jansUrl               | |
| inum                  | |
| o                     | |
| jansAuthMode          | |
| jansDbAuth            | |
| jansLogViewerConfig   | |
| jansLogConfigLocation | |
| jansCacheConf         | |
| jansDocStoreConf      | |
| jansSoftVer           | |
| userPassword          | |
| jansConfDyn           | |
| jansConfErrors        | |
| jansConfStatic        | |
| jansConfWebKeys       | |
| jansWebKeysSettings   | |
| jansConfApp           | |
| jansRevision          | |


###  jansAttr       

| Field                 | |
| -| -| 
| doc_id                | |
| objectClass           | |
| dn                    | |
| description           | |
| displayName           | |
| jansAttrEditTyp       | |
| jansAttrName          | |
| jansAttrOrigin        | |
| jansAttrSystemEditTyp | |
| jansAttrTyp           | |
| jansClaimName         | |
| jansAttrUsgTyp        | |
| jansAttrViewTyp       | |
| jansSAML1URI          | |
| jansSAML2URI          | |
| jansStatus            | |
| inum                  | |
| jansMultivaluedAttr   | |
| jansHideOnDiscovery   | |
| jansNameIdTyp         | |
| jansScimCustomAttr    | |
| jansSourceAttr        | |
| seeAlso               | |
| urn                   | |
| jansRegExp            | |
| jansTooltip           | |
| jansValidation        | |

            
### jansCache                  

| Field                 |  |
| -| -| 
| doc_id      | |
| objectClass | |
| dn          | |
| uuid        | |
| iat         | |
| exp         | |
| del         | |
| dat         | |

### jansCibaReq             
| Field                 | |
| -| -| 
| doc_id       | |
| objectClass  | |
| dn           | |
| authReqId    | |
| clnId        | |
| usrId        | |
| creationDate | |
| exp          | |
| jansStatus   | |
   
### jansClnt                   
| Field                 | |
| -| -|
|doc_id                                  | |
| objectClass                             | |
| dn                                      | |
| o                                       | |
| jansGrp                                 | |
| displayName                             | |
| displayNameLocalized                    | |
| description                             | |
| inum                                    | |
| jansAppTyp                              | |
| jansClntIdIssuedAt                      | |
| jansClntSecret                          | |
| jansClntSecretExpAt                     | |
| exp                                     | |
| del                                     | |
| jansClntURI                             | |
| jansClntURILocalized                    | |
| jansContact                             | |
| jansDefAcrValues                        | |
| jansDefMaxAge                           | |
| jansGrantTyp                            | |
| jansIdTknEncRespAlg                     | |
| jansIdTknEncRespEnc                     | |
| jansIdTknSignedRespAlg                  | |
| jansInitiateLoginURI                    | |
| jansJwksURI                             | |
| jansJwks                                | |
| jansLogoURI                             | |
| jansLogoURILocalized                    | |
| jansPolicyURI                           | |
| jansPolicyURILocalized||
| jansPostLogoutRedirectURI               | |
| jansRedirectURI                         | |
| jansRegistrationAccessTkn               | |
| jansReqObjSigAlg                        | |
| jansReqObjEncAlg                        | |
| jansReqObjEncEnc                        | |
| jansReqURI                              | |
| jansRespTyp                             | |
| jansScope                               | |
| jansClaim                               | |
| jansSectorIdentifierURI                 | |
| jansSignedRespAlg                       | |
| jansSubjectTyp                          | |
| jansTknEndpointAuthMethod               | |
| jansTknEndpointAuthSigAlg               | |
| jansTosURI                              | |
| jansTosURILocalized                     | |
| jansTrustedClnt                         | |
| jansUsrInfEncRespAlg                    | |
| jansUsrInfEncRespEnc                    | |
| jansExtraConf                           | |
| jansClaimRedirectURI                    | |
| jansLastAccessTime                      | |
| jansLastLogonTime                       | |
| jansPersistClntAuthzs                   | |
| jansInclClaimsInIdTkn                   | |
| jansRefreshTknLife                      | |
| jansDisabled                            | |
| jansLogoutURI                           | |
| jansLogoutSessRequired                  | |
| jansdId                                 | |
| jansAuthorizedOrigins                   | |
| tknBndCnf                               | |
| jansAccessTknAsJwt                      | |
| jansAccessTknSigAlg                     | |
| jansAccessTknLife                       | |
| jansSoftId                              | |
| jansSoftVer                             | |
| jansSoftStatement                       | |
| jansRptAsJwt                            | |
| jansAttrs                               | |
| jansBackchannelTknDeliveryMode          | |
| jansBackchannelClntNotificationEndpoint | |
| jansBackchannelAuthnReqSigAlg           | |
| jansBackchannelUsrCodeParameter         | |

### jansClntAuthz              
| Field                 | |
| -| -| 
| doc_id      | |
| objectClass | |
| dn          | |
| jansId      | |
| jansClntId  | |
| jansUsrId   | |
| exp         | |
| del         | |
| jansScope   | |

### jansCustomScr              
| Field                 ||
| -| -| 
| doc_id             | |
| objectClass        | |
| dn                 | |
| inum               | |
| displayName        | |
| description        | |
| jansScr            | |
| jansScrTyp         | |
| jansProgLng        | |
| jansModuleProperty | |
| jansConfProperty   | |
| jansLevel          | |
| jansRevision       | |
| jansEnabled        | |
| jansScrError       | |
| jansAlias          | |

### jansDeviceRegistration     
| Field                 | |
| -| -| 
| doc_id                     | |
| objectClass                | |
| dn                         | |
| jansId                     | |
| displayName                | varchar(128) | YES  |     | NULL    |       |
| description                | varchar(768) | YES  |     | NULL    |       |
| jansDeviceKeyHandle        | varchar(128) | YES  | MUL | NULL    |       |
| jansDeviceHashCode         | int          | YES  | MUL | NULL    |       |
| jansApp                    | varchar(64)  | YES  | MUL | NULL    |       |
| jansDeviceRegistrationConf | text         | YES  |     | NULL    |       |
| jansDeviceNotificationConf | varchar(64)  | YES  |     | NULL    |       |
| jansNickName               | varchar(64)  | YES  |     | NULL    |       |
| jansDeviceData             | tinytext     | YES  |     | NULL    |       |
| jansCounter                | int          | YES  |     | NULL    |       |
| jansStatus                 | varchar(16)  | YES  | MUL | NULL    |       |
| del                        | smallint     | YES  | MUL | NULL    |       |
| exp                        | datetime(3)  | YES  |     | NULL    |       |
| personInum                 | varchar(64)  | YES  | MUL | NULL    |       |
| creationDate               | datetime(3)  | YES  | MUL | NULL    |       |
| jansLastAccessTime         | datetime(3)  | YES  |     | NULL    |       |
| jansMetaLastMod            | varchar(64)  | YES  |     | NULL    |       |
| jansMetaLocation           | tinytext     | YES  |     | NULL    |       |
| jansMetaVer                | varchar(64)  | YES  |     | NULL    |       |

### jansDocument               
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id             | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass        | varchar(48)  | YES  |     | NULL    |       |
| dn                 | varchar(128) | YES  |     | NULL    |       |
| inum               | varchar(64)  | YES  |     | NULL    |       |
| ou                 | varchar(64)  | YES  |     | NULL    |       |
| displayName        | varchar(128) | YES  |     | NULL    |       |
| description        | varchar(768) | YES  |     | NULL    |       |
| document           | varchar(64)  | YES  |     | NULL    |       |
| creationDate       | datetime(3)  | YES  |     | NULL    |       |
| jansModuleProperty | json         | YES  |     | NULL    |       |
| jansLevel          | int          | YES  |     | NULL    |       |
| jansRevision       | int          | YES  |     | NULL    |       |
| jansEnabled        | smallint     | YES  |     | NULL    |       |
| jansAlias          | json         | YES  |     | NULL    |       |

### jansFido2AuthnEntry        
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id            | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass       | varchar(48)  | YES  |     | NULL    |       |
| dn                | varchar(128) | YES  |     | NULL    |       |
| jansId            | varchar(128) | YES  |     | NULL    |       |
| creationDate      | datetime(3)  | YES  | MUL | NULL    |       |
| jansSessStateId   | varchar(64)  | YES  |     | NULL    |       |
| jansCodeChallenge | varchar(64)  | YES  |     | NULL    |       |
| personInum        | varchar(64)  | YES  | MUL | NULL    |       |
| jansAuthData      | text         | YES  |     | NULL    |       |
| jansStatus        | varchar(16)  | YES  | MUL | NULL    |       |

### jansFido2RegistrationEntry 
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id                     | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass                | varchar(48)  | YES  |     | NULL    |       |
| dn                         | varchar(128) | YES  |     | NULL    |       |
| jansId                     | varchar(128) | YES  |     | NULL    |       |
| creationDate               | datetime(3)  | YES  | MUL | NULL    |       |
| displayName                | varchar(128) | YES  |     | NULL    |       |
| jansSessStateId            | varchar(64)  | YES  |     | NULL    |       |
| jansCodeChallenge          | varchar(64)  | YES  |     | NULL    |       |
| jansCodeChallengeHash      | int          | YES  |     | NULL    |       |
| jansPublicKeyId            | varchar(96)  | YES  |     | NULL    |       |
| personInum                 | varchar(64)  | YES  | MUL | NULL    |       |
| jansRegistrationData       | text         | YES  |     | NULL    |       |
| jansDeviceNotificationConf | varchar(64)  | YES  |     | NULL    |       |
| jansCounter                | int          | YES  |     | NULL    |       |
| jansStatus                 | varchar(16)  | YES  | MUL | NULL    |       |

### jansGrant                  
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id      | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass | varchar(48)  | YES  |     | NULL    |       |
| dn          | varchar(128) | YES  |     | NULL    |       |
| grtId       | varchar(64)  | YES  |     | NULL    |       |
| iat         | datetime(3)  | YES  |     | NULL    |       |

### jansGrp                    
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id           | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass      | varchar(48)  | YES  |     | NULL    |       |
| dn               | varchar(128) | YES  |     | NULL    |       |
| c                | varchar(2)   | YES  |     | NULL    |       |
| description      | varchar(768) | YES  | MUL | NULL    |       |
| displayName      | varchar(128) | YES  | MUL | NULL    |       |
| jansStatus       | varchar(16)  | YES  |     | NULL    |       |
| inum             | varchar(64)  | YES  | MUL | NULL    |       |
| member           | json         | YES  |     | NULL    |       |
| o                | varchar(64)  | YES  |     | NULL    |       |
| owner            | varchar(64)  | YES  |     | NULL    |       |
| seeAlso          | varchar(64)  | YES  |     | NULL    |       |
| jansMetaCreated  | varchar(64)  | YES  |     | NULL    |       |
| jansMetaLastMod  | varchar(64)  | YES  |     | NULL    |       |
| jansMetaLocation | tinytext     | YES  |     | NULL    |       |
| jansMetaVer      | varchar(64)  | YES  |     | NULL    |       |

### jansInumMap                
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id                   | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass              | varchar(48)  | YES  |     | NULL    |       |
| dn                       | varchar(128) | YES  |     | NULL    |       |
| jansStatus               | varchar(16)  | YES  | MUL | NULL    |       |
| inum                     | varchar(64)  | YES  | MUL | NULL    |       |
| jansPrimaryKeyAttrName   | varchar(64)  | YES  |     | NULL    |       |
| jansPrimaryKeyValue      | varchar(64)  | YES  |     | NULL    |       |
| jansSecondaryKeyAttrName | varchar(64)  | YES  |     | NULL    |       |
| jansSecondaryKeyValue    | varchar(64)  | YES  |     | NULL    |       |
| jansTertiaryKeyAttrName  | varchar(64)  | YES  |     | NULL    |       |
| jansTertiaryKeyValue     | varchar(64)  | YES  |     | NULL    |       |

### jansMetric                 
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id           | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass      | varchar(48)  | YES  |     | NULL    |       |
| dn               | varchar(128) | YES  |     | NULL    |       |
| uniqueIdentifier | varchar(64)  | YES  |     | NULL    |       |
| jansStartDate    | datetime(3)  | YES  | MUL | NULL    |       |
| jansEndDate      | datetime(3)  | YES  | MUL | NULL    |       |
| jansAppTyp       | varchar(64)  | YES  | MUL | NULL    |       |
| jansMetricTyp    | varchar(64)  | YES  | MUL | NULL    |       |
| creationDate     | datetime(3)  | YES  |     | NULL    |       |
| del              | smallint     | YES  | MUL | NULL    |       |
| exp              | datetime(3)  | YES  |     | NULL    |       |
| jansData         | text         | YES  |     | NULL    |       |
| jansHost         | varchar(64)  | YES  |     | NULL    |       |

### jansOrganization           
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id                | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass           | varchar(48)  | YES  |     | NULL    |       |
| dn                    | varchar(128) | YES  |     | NULL    |       |
| c                     | varchar(2)   | YES  |     | NULL    |       |
| county                | varchar(64)  | YES  |     | NULL    |       |
| description           | varchar(768) | YES  |     | NULL    |       |
| displayName           | varchar(128) | YES  |     | NULL    |       |
| jansCustomMessage     | varchar(128) | YES  |     | NULL    |       |
| jansFaviconImage      | varchar(64)  | YES  |     | NULL    |       |
| jansLogoImage         | varchar(64)  | YES  |     | NULL    |       |
| jansManager           | varchar(64)  | YES  |     | NULL    |       |
| jansManagerGrp        | tinytext     | YES  |     | NULL    |       |
| jansOrgShortName      | varchar(64)  | YES  |     | NULL    |       |
| jansThemeColor        | varchar(64)  | YES  |     | NULL    |       |
| inum                  | varchar(64)  | YES  |     | NULL    |       |
| l                     | varchar(64)  | YES  |     | NULL    |       |
| mail                  | varchar(96)  | YES  |     | NULL    |       |
| memberOf              | json         | YES  |     | NULL    |       |
| o                     | varchar(64)  | YES  |     | NULL    |       |
| jansCreationTimestamp | datetime(3)  | YES  |     | NULL    |       |
| jansRegistrationConf  | varchar(64)  | YES  |     | NULL    |       |
| postalCode            | varchar(16)  | YES  |     | NULL    |       |
| st                    | varchar(64)  | YES  |     | NULL    |       |
| street                | tinytext     | YES  |     | NULL    |       |
| telephoneNumber       | varchar(20)  | YES  |     | NULL    |       |
| title                 | varchar(64)  | YES  |     | NULL    |       |
| uid                   | varchar(64)  | YES  | MUL | NULL    |       |
| jansLogoPath          | varchar(64)  | YES  |     | NULL    |       |
| jansStatus            | varchar(16)  | YES  |     | NULL    |       |
| jansFaviconPath       | varchar(64)  | YES  |     | NULL    |       |

### jansPairwiseIdentifier     
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id               | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass          | varchar(48)  | YES  |     | NULL    |       |
| dn                   | varchar(128) | YES  |     | NULL    |       |
| jansId               | varchar(128) | YES  |     | NULL    |       |
| jansSectorIdentifier | varchar(64)  | YES  |     | NULL    |       |
| jansClntId           | json         | YES  |     | NULL    |       |
| jansUsrId            | varchar(64)  | YES  |     | NULL    |       |

### jansPar                    
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id      | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass | varchar(48)  | YES  |     | NULL    |       |
| dn          | varchar(128) | YES  |     | NULL    |       |
| jansId      | varchar(128) | YES  | MUL | NULL    |       |
| jansAttrs   | text         | YES  |     | NULL    |       |
| exp         | datetime(3)  | YES  |     | NULL    |       |
| del         | smallint     | YES  | MUL | NULL    |       |

### jansPassResetReq           
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id       | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass  | varchar(48)  | YES  |     | NULL    |       |
| dn           | varchar(128) | YES  |     | NULL    |       |
| creationDate | datetime(3)  | YES  | MUL | NULL    |       |
| jansGuid     | varchar(64)  | YES  |     | NULL    |       |
| personInum   | varchar(64)  | YES  |     | NULL    |       |

### jansPerson                 
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id                               | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass                          | varchar(48)  | YES  |     | NULL    |       |
| dn                                   | varchar(128) | YES  |     | NULL    |       |
| jansAssociatedClnt                   | json         | YES  |     | NULL    |       |
| c                                    | varchar(2)   | YES  |     | NULL    |       |
| displayName                          | varchar(128) | YES  | MUL | NULL    |       |
| givenName                            | varchar(128) | YES  | MUL | NULL    |       |
| jansManagedOrganizations             | varchar(64)  | YES  |     | NULL    |       |
| jansOptOuts                          | json         | YES  |     | NULL    |       |
| jansStatus                           | varchar(16)  | YES  |     | NULL    |       |
| inum                                 | varchar(64)  | YES  | MUL | NULL    |       |
| mail                                 | varchar(96)  | YES  | MUL | NULL    |       |
| memberOf                             | json         | YES  |     | NULL    |       |
| o                                    | varchar(64)  | YES  |     | NULL    |       |
| jansPersistentJWT                    | varchar(64)  | YES  |     | NULL    |       |
| jansCreationTimestamp                | datetime(3)  | YES  |     | NULL    |       |
| jansExtUid                           | json         | YES  |     | NULL    |       |
| jansOTPCache                         | json         | YES  |     | NULL    |       |
| jansLastLogonTime                    | datetime(3)  | YES  |     | NULL    |       |
| jansActive                           | smallint     | YES  |     | NULL    |       |
| jansAddres                           | json         | YES  |     | NULL    |       |
| jansEmail                            | json         | YES  |     | NULL    |       |
| jansEntitlements                     | json         | YES  |     | NULL    |       |
| jansExtId                            | varchar(128) | YES  |     | NULL    |       |
| jansImsValue                         | json         | YES  |     | NULL    |       |
| jansMetaCreated                      | varchar(64)  | YES  |     | NULL    |       |
| jansMetaLastMod                      | varchar(64)  | YES  |     | NULL    |       |
| jansMetaLocation                     | tinytext     | YES  |     | NULL    |       |
| jansMetaVer                          | varchar(64)  | YES  |     | NULL    |       |
| jansNameFormatted                    | tinytext     | YES  |     | NULL    |       |
| jansPhoneValue                       | json         | YES  |     | NULL    |       |
| jansPhotos                           | json         | YES  |     | NULL    |       |
| jansProfileURL                       | varchar(256) | YES  |     | NULL    |       |
| jansRole                             | json         | YES  |     | NULL    |       |
| jansTitle                            | varchar(64)  | YES  |     | NULL    |       |
| jansUsrTyp                           | varchar(64)  | YES  |     | NULL    |       |
| jansHonorificPrefix                  | varchar(64)  | YES  |     | NULL    |       |
| jansHonorificSuffix                  | varchar(64)  | YES  |     | NULL    |       |
| jans509Certificate                   | json         | YES  |     | NULL    |       |
| jansPassExpDate                      | datetime(3)  | YES  |     | NULL    |       |
| persistentId                         | varchar(64)  | YES  |     | NULL    |       |
| middleName                           | varchar(64)  | YES  |     | NULL    |       |
| nickname                             | varchar(64)  | YES  |     | NULL    |       |
| jansPrefUsrName                      | varchar(64)  | YES  |     | NULL    |       |
| profile                              | varchar(64)  | YES  |     | NULL    |       |
| picture                              | tinytext     | YES  |     | NULL    |       |
| website                              | varchar(64)  | YES  |     | NULL    |       |
| emailVerified                        | smallint     | YES  |     | NULL    |       |
| gender                               | varchar(32)  | YES  |     | NULL    |       |
| birthdate                            | datetime(3)  | YES  |     | NULL    |       |
| zoneinfo                             | varchar(64)  | YES  |     | NULL    |       |
| locale                               | varchar(64)  | YES  |     | NULL    |       |
| phoneNumberVerified                  | smallint     | YES  |     | NULL    |       |
| address                              | tinytext     | YES  |     | NULL    |       |
| updatedAt                            | datetime(3)  | YES  |     | NULL    |       |
| preferredLanguage                    | varchar(64)  | YES  |     | NULL    |       |
| role                                 | json         | YES  |     | NULL    |       |
| secretAnswer                         | tinytext     | YES  |     | NULL    |       |
| secretQuestion                       | tinytext     | YES  |     | NULL    |       |
| seeAlso                              | varchar(64)  | YES  |     | NULL    |       |
| sn                                   | varchar(128) | YES  | MUL | NULL    |       |
| cn                                   | varchar(128) | YES  |     | NULL    |       |
| transientId                          | varchar(64)  | YES  |     | NULL    |       |
| uid                                  | varchar(64)  | YES  | MUL | NULL    |       |
| userPassword                         | varchar(256) | YES  |     | NULL    |       |
| st                                   | varchar(64)  | YES  |     | NULL    |       |
| street                               | tinytext     | YES  |     | NULL    |       |
| l                                    | varchar(64)  | YES  |     | NULL    |       |
| jansCountInvalidLogin                | varchar(64)  | YES  |     | NULL    |       |
| jansEnrollmentCode                   | varchar(64)  | YES  |     | NULL    |       |
| jansIMAPData                         | varchar(64)  | YES  |     | NULL    |       |
| jansPPID                             | json         | YES  |     | NULL    |       |
| jansGuid                             | varchar(64)  | YES  |     | NULL    |       |
| jansPreferredMethod                  | varchar(64)  | YES  |     | NULL    |       |
| userCertificate                      | blob         | YES  |     | NULL    |       |
| jansOTPDevices                       | varchar(512) | YES  |     | NULL    |       |
| jansMobileDevices                    | varchar(512) | YES  |     | NULL    |       |
| jansTrustedDevices                   | text         | YES  |     | NULL    |       |
| jansStrongAuthPolicy                 | varchar(64)  | YES  |     | NULL    |       |
| jansUnlinkedExternalUids             | varchar(64)  | YES  |     | NULL    |       |
| jansBackchannelDeviceRegistrationTkn | varchar(64)  | YES  |     | NULL    |       |
| jansBackchannelUsrCode               | varchar(64)  | YES  |     | NULL    |       |
| telephoneNumber                      | varchar(20)  | YES  |     | NULL    |       |
| mobile                               | json         | YES  |     | NULL    |       |
| carLicense                           | varchar(64)  | YES  |     | NULL    |       |
| facsimileTelephoneNumber             | varchar(20)  | YES  |     | NULL    |       |
| departmentNumber                     | varchar(64)  | YES  |     | NULL    |       |
| employeeType                         | varchar(64)  | YES  |     | NULL    |       |
| manager                              | tinytext     | YES  |     | NULL    |       |
| postOfficeBox                        | varchar(64)  | YES  |     | NULL    |       |
| employeeNumber                       | varchar(64)  | YES  |     | NULL    |       |
| preferredDeliveryMethod              | varchar(50)  | YES  |     | NULL    |       |
| roomNumber                           | varchar(64)  | YES  |     | NULL    |       |
| secretary                            | tinytext     | YES  |     | NULL    |       |
| homePostalAddress                    | tinytext     | YES  |     | NULL    |       |
| postalCode                           | varchar(16)  | YES  |     | NULL    |       |
| description                          | varchar(768) | YES  |     | NULL    |       |
| title                                | varchar(64)  | YES  |     | NULL    |       |
| jansAdminUIRole                      | json         | YES  |     | NULL    |       |

### jansPushApp                
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id          | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass     | varchar(48)  | YES  |     | NULL    |       |
| dn              | varchar(128) | YES  |     | NULL    |       |
| displayName     | varchar(128) | YES  |     | NULL    |       |
| jansId          | varchar(128) | YES  |     | NULL    |       |
| jansName        | varchar(64)  | YES  |     | NULL    |       |
| jansPushAppConf | varchar(64)  | YES  |     | NULL    |       |

### jansPushDevice             
| Field                 | Type         | Null | Key | Default | Extra |
| -| -| -| -| -| -|
| doc_id             | varchar(64)  | NO   | PRI | NULL    |       |
| objectClass        | varchar(48)  | YES  |     | NULL    |       |
| dn                 | varchar(128) | YES  |     | NULL    |       |
| jansUsrId          | varchar(64)  | YES  |     | NULL    |       |
| jansId             | varchar(128) | YES  |     | NULL    |       |
| jansPushApp        | tinytext     | YES  |     | NULL    |       |
| jansPushDeviceConf | varchar(64)  | YES  |     | NULL    |       |
| jansTyp            | varchar(64)  | YES  |     | NULL    |       |

### jansRp                     
| Field                 | |
| -| -| 
| doc_id      | |
| objectClass | |
| dn          | |
| jansId      | |
| dat         | |

### jansScope                  
| Field                 | |
| -| -|
| doc_id             | |
| objectClass        | |
| dn                 | |
| jansDefScope       | |
| description        | |
| displayName        | |
| inum               | |
| jansScopeTyp       | |
| creatorId          | |
| creatorTyp         | |
| creatorAttrs       | |
| creationDate       | |
| jansClaim          | |
| jansScrDn          | |
| jansGrpClaims      | |
| jansId             | |
| jansIconUrl        | |
| jansUmaPolicyScrDn | |
| jansAttrs          | |
| exp                | |
| del                | |

### jansScr                    
| Field                 |  |
| -| -|
| doc_id      | |
| objectClass | |
| dn          | |
| inum        | |
| jansScr     | |
| jansScrTyp  | |

### jansSectorIdentifier       
| Field                 | |
| -| -| 
| doc_id          | |
| objectClass     | |
| dn              | |
| jansId          | |
| description     | |
| jansRedirectURI | |
| jansClntId      | |

### jansSessId                 
| Field                 | |
| -| -| 
| doc_id                   | |
| objectClass              | |
| dn                       | |
| jansId                   | |
| sid                      | |
| creationDate             | |
| exp                      | |
| del                      | |
| jansLastAccessTime       | |
| jansUsrDN                | |
| authnTime                | |
| jansState                | |
| jansSessState            | |
| jansPermissionGranted    | |
| jansAsJwt                | |
| jansJwt                  | |
| jansPermissionGrantedMap | |
| jansInvolvedClnts        | |
| deviceSecret             | |
| jansSessAttr             | |

### jansSsa                    
| Field                 | |
| -| -| 
| doc_id       | |
| objectClass  | |
| dn           | |
| inum         | |
| o            | |
| jansAttrs    | |
| description  | |
| exp          | |
| del          | |
| jansState    | |
| creatorId    | |
| creatorTyp   | |
| creationDate | |

### jansStatEntry              
| Field                 | |
| -| -| 
| doc_id      | |
| objectClass | |
| dn          | |
| jansId      | |
| dat         | |
| jansData    | |
| attr        | |

### jansToken                  
| Field                 ||
| -| -| 
| doc_id      | |
| objectClass | |
| dn          | |
| authnTime   | |
| authzCode   | |
| iat         | |
| exp         | |
| del         | |
| grtId       | |
| grtTyp      | |
| jwtReq      | |
| nnc         | |
| scp         | |
| tknCde      | |
| tknTyp      | |
| usrId       | |
| jansUsrDN   | |
| clnId       | |
| acr         | |
| uuid        | |
| chlng       | |
| chlngMth    | |
| clms        | |
| ssnId       | |
| attr        | |
| tknBndCnf   | |
| dpop        | |

### jansU2fReq                 
| Field                 | |
| -| -|
| doc_id          | |
| objectClass     | |
| dn              | |
| jansId          | |
| jansReqId       | |
| jansReq         | |
| jansSessStateId | |
| del             | |
| exp             | |
| personInum      | |
| creationDate    | |

### jansUmaPCT                 
| Field                 ||
|  -| -|
| doc_id          | |
| objectClass     | |
| dn              | |
| clnId           | |
| iat             | |
| exp             | |
| del             | |
| tknCde          | |
| ssnId           | |
| jansClaimValues | |
| dpop            | |
| authnTime       | |
| authzCode       | |
| grtId           | |
| grtTyp          | |
| jwtReq          | |
| nnc             | |
| scp             | |
| tknTyp          | |
| usrId           | |
| jansUsrDN       | |
| acr             | |
| uuid            | |
| chlng           | |
| chlngMth        | |
| clms            | |
| attr            | |
| tknBndCnf       | |

### jansUmaRPT                 
| Field                 |  |
|  -| -|
| doc_id            | |
| objectClass       | |
| dn                | |
| authnTime         | |
| clnId             | |
| iat               | |
| exp               | |
| del               | |
| tknCde            | |
| usrId             | |
| ssnId             | |
| jansUmaPermission | |
| uuid              | |
| dpop              | |
| authzCode         | |
| grtId             | |
| grtTyp            | |
| jwtReq            | |
| nnc               | |
| scp               | |
| tknTyp            | |
| jansUsrDN         | |
| acr               | |
| chlng             | |
| chlngMth          | |
| clms              | |
| attr              | |
| tknBndCnf         |     |

### jansUmaResource            
| Field                 | Description|
| -| -|
| doc_id              | |
| objectClass         | |
| dn                  | |
| displayName         | |
| inum                | |
| owner               | |
| jansAssociatedClnt  | |
| jansUmaScope        | |
| jansFaviconImage    | |
| jansGrp             | |
| jansId              | |
| jansResource        | |
| jansRevision        | |
| jansTyp             | |
| jansScopeExpression | |
| iat                 | |
| exp                 | |
| del                 | |
| description         | |

### jansUmaResourcePermission  
| Field                 | |
| -|-|
| doc_id            | |
| objectClass       | |
| dn                | |
| exp               | |
| del               | |
| jansUmaScope      | |
| jansConfCode      | |
| jansResourceSetId | |
| jansAttrs         | |
| jansTicket        | |
| jansStatus        | |


