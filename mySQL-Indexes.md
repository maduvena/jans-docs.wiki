

### agmFlow                    

|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| agmFlow |          0 | PRIMARY  |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| agmFlow |          0 | doc_id   |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |


### agmFlowRun                 
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| agmFlowRun |          0 | PRIMARY  |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| agmFlowRun |          0 | doc_id   |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |

### jansAdminConfDyn 
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansAdminConfDyn |          0 | PRIMARY  |            1 | doc_id      | A         |           1 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansAdminConfDyn |          0 | doc_id   |            1 | doc_id      | A         |           1 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
          


### jansAppConf                
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansAppConf |          0 | PRIMARY  |            1 | doc_id      | A         |           5 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansAppConf |          0 | doc_id   |            1 | doc_id      | A         |           5 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |

### jansAttr      
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansAttr |          0 | PRIMARY                 |            1 | doc_id         | A         |          71 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansAttr |          0 | doc_id                  |            1 | doc_id         | A         |          71 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansAttr |          1 | jansAttr_description    |            1 | description    | A         |          70 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansAttr |          1 | jansAttr_displayName    |            1 | displayName    | A         |          71 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansAttr |          1 | jansAttr_jansAttrName   |            1 | jansAttrName   | A         |          71 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansAttr |          1 | jansAttr_jansAttrOrigin |            1 | jansAttrOrigin | A         |           3 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansAttr |          1 | jansAttr_inum           |            1 | inum           | A         |          71 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
             
### jansCache                  
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansCache |          0 | PRIMARY              |            1 | doc_id      | A         |           1 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansCache |          0 | doc_id               |            1 | doc_id      | A         |           1 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansCache |          1 | jansCache_CustomIdx1 |            1 | del         | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansCache |          1 | jansCache_CustomIdx1 |            2 | exp         | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |

### jansCibaReq                
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansCibaReq |          0 | PRIMARY                |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL                                                                        |
| jansCibaReq |          0 | doc_id                 |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL                                                                        |
| jansCibaReq |          1 | jansCibaReq_CustomIdx1 |            1 | jansStatus  | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL                                                                        |
| jansCibaReq |          1 | jansCibaReq_CustomIdx1 |            2 | exp         | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL                                                                        |
| jansCibaReq |          1 | clnId_json_1           |            1 | NULL        | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | cast(json_extract(`clnId`,_utf8mb4\'$.v\') as char(128) array)              |
| jansCibaReq |          1 | clnId_json_2           |            1 | NULL        | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | cast(json_extract(`clnId`,_utf8mb4\'$.v[0]\') as char(128) charset utf8mb4) |
| jansCibaReq |          1 | clnId_json_3           |            1 | NULL        | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | cast(json_extract(`clnId`,_utf8mb4\'$.v[1]\') as char(128) charset utf8mb4) |
| jansCibaReq |          1 | clnId_json_4           |            1 | NULL        | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | cast(json_extract(`clnId`,_utf8mb4\'$.v[2]\') as char(128) charset utf8mb4) |

### jansClnt 
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansClnt |          0 | PRIMARY                            |            1 | doc_id                    | A         |           3 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansClnt |          0 | doc_id                             |            1 | doc_id                    | A         |           3 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansClnt |          1 | jansClnt_displayName               |            1 | displayName               | A         |           3 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansClnt |          1 | jansClnt_description               |            1 | description               | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansClnt |          1 | jansClnt_inum                      |            1 | inum                      | A         |           3 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansClnt |          1 | jansClnt_jansClntSecretExpAt       |            1 | jansClntSecretExpAt       | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansClnt |          1 | jansClnt_jansRegistrationAccessTkn |            1 | jansRegistrationAccessTkn | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansClnt |          1 | jansClnt_CustomIdx1                |            1 | del                       | A         |           2 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansClnt |          1 | jansClnt_CustomIdx1                |            2 | exp                       | A         |           2 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
                  
### jansClntAuthz
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansClntAuthz |          0 | PRIMARY                  |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL                                                                             |
| jansClntAuthz |          0 | doc_id                   |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL                                                                             |
| jansClntAuthz |          1 | jansClntAuthz_jansUsrId  |            1 | jansUsrId   | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL                                                                             |
| jansClntAuthz |          1 | jansClntAuthz_CustomIdx1 |            1 | del         | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL                                                                             |
| jansClntAuthz |          1 | jansClntAuthz_CustomIdx1 |            2 | exp         | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL                                                                             |
| jansClntAuthz |          1 | jansClntId_json_1        |            1 | NULL        | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | cast(json_extract(`jansClntId`,_utf8mb4\'$.v\') as char(128) array)              |
| jansClntAuthz |          1 | jansClntId_json_2        |            1 | NULL        | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | cast(json_extract(`jansClntId`,_utf8mb4\'$.v[0]\') as char(128) charset utf8mb4) |
| jansClntAuthz |          1 | jansClntId_json_3        |            1 | NULL        | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | cast(json_extract(`jansClntId`,_utf8mb4\'$.v[1]\') as char(128) charset utf8mb4) |
| jansClntAuthz |          1 | jansClntId_json_4        |            1 | NULL        | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | cast(json_extract(`jansClntId`,_utf8mb4\'$.v[2]\') as char(128) charset utf8mb4) |
              
### jansCustomScr              
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansCustomScr |          0 | PRIMARY                  |            1 | doc_id      | A         |          26 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansCustomScr |          0 | doc_id                   |            1 | doc_id      | A         |          27 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansCustomScr |          1 | jansCustomScr_inum       |            1 | inum        | A         |          27 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansCustomScr |          1 | jansCustomScr_jansScrTyp |            1 | jansScrTyp  | A         |          19 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |

### jansDeviceRegistration     
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansDeviceRegistration |          0 | PRIMARY                                    |            1 | doc_id              | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansDeviceRegistration |          0 | doc_id                                     |            1 | doc_id              | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansDeviceRegistration |          1 | jansDeviceRegistration_jansDeviceKeyHandle |            1 | jansDeviceKeyHandle | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansDeviceRegistration |          1 | jansDeviceRegistration_jansDeviceHashCode  |            1 | jansDeviceHashCode  | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansDeviceRegistration |          1 | jansDeviceRegistration_jansApp             |            1 | jansApp             | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansDeviceRegistration |          1 | jansDeviceRegistration_jansStatus          |            1 | jansStatus          | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansDeviceRegistration |          1 | jansDeviceRegistration_personInum          |            1 | personInum          | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansDeviceRegistration |          1 | jansDeviceRegistration_creationDate        |            1 | creationDate        | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansDeviceRegistration |          1 | jansDeviceRegistration_CustomIdx1          |            1 | del                 | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansDeviceRegistration |          1 | jansDeviceRegistration_CustomIdx1          |            2 | exp                 | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |

### jansDocument               
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansDocument |          0 | PRIMARY  |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansDocument |          0 | doc_id   |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |

### jansFido2AuthnEntry        
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansFido2AuthnEntry |          0 | PRIMARY                          |            1 | doc_id       | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansFido2AuthnEntry |          0 | doc_id                           |            1 | doc_id       | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansFido2AuthnEntry |          1 | jansFido2AuthnEntry_creationDate |            1 | creationDate | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansFido2AuthnEntry |          1 | jansFido2AuthnEntry_personInum   |            1 | personInum   | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansFido2AuthnEntry |          1 | jansFido2AuthnEntry_jansStatus   |            1 | jansStatus   | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |

### jansFido2RegistrationEntry 
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansFido2RegistrationEntry |          0 | PRIMARY                                 |            1 | doc_id       | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansFido2RegistrationEntry |          0 | doc_id                                  |            1 | doc_id       | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansFido2RegistrationEntry |          1 | jansFido2RegistrationEntry_creationDate |            1 | creationDate | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansFido2RegistrationEntry |          1 | jansFido2RegistrationEntry_personInum   |            1 | personInum   | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansFido2RegistrationEntry |          1 | jansFido2RegistrationEntry_jansStatus   |            1 | jansStatus   | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |


### jansGrant                  
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansGrant |          0 | PRIMARY  |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansGrant |          0 | doc_id   |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |

### jansGrp   
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansGrp |          0 | PRIMARY             |            1 | doc_id      | A         |           1 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansGrp |          0 | doc_id              |            1 | doc_id      | A         |           1 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansGrp |          1 | jansGrp_description |            1 | description | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansGrp |          1 | jansGrp_displayName |            1 | displayName | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansGrp |          1 | jansGrp_inum        |            1 | inum        | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |

                 
### jansInumMap       
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansInumMap |          0 | PRIMARY                |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansInumMap |          0 | doc_id                 |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansInumMap |          1 | jansInumMap_jansStatus |            1 | jansStatus  | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansInumMap |          1 | jansInumMap_inum       |            1 | inum        | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
         
### jansMetric        
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansMetric |          0 | PRIMARY                  |            1 | doc_id        | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansMetric |          0 | doc_id                   |            1 | doc_id        | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansMetric |          1 | jansMetric_jansStartDate |            1 | jansStartDate | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansMetric |          1 | jansMetric_jansEndDate   |            1 | jansEndDate   | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansMetric |          1 | jansMetric_jansAppTyp    |            1 | jansAppTyp    | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansMetric |          1 | jansMetric_jansMetricTyp |            1 | jansMetricTyp | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansMetric |          1 | jansMetric_CustomIdx1    |            1 | del           | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansMetric |          1 | jansMetric_CustomIdx1    |            2 | exp           | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
         
### jansOrganization   
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansOrganization |          0 | PRIMARY              |            1 | doc_id      | A         |           1 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansOrganization |          0 | doc_id               |            1 | doc_id      | A         |           1 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansOrganization |          1 | jansOrganization_uid |            1 | uid         | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
        
### jansPairwiseIdentifier    
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansPairwiseIdentifier |          0 | PRIMARY  |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansPairwiseIdentifier |          0 | doc_id   |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
 
### jansPar            
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansPar |          0 | PRIMARY            |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansPar |          0 | doc_id             |            1 | doc_id      | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansPar |          1 | jansPar_jansId     |            1 | jansId      | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansPar |          1 | jansPar_CustomIdx1 |            1 | del         | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
| jansPar |          1 | jansPar_CustomIdx1 |            2 | exp         | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
        
### jansPassResetReq     
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|      
| jansPassResetReq |          0 | PRIMARY                       |            1 | doc_id       | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansPassResetReq |          0 | doc_id                        |            1 | doc_id       | A         |           0 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL       |
| jansPassResetReq |          1 | jansPassResetReq_creationDate |            1 | creationDate | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |

### jansPerson

`show index from jansPerson;`

|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| jansPerson |          0 | PRIMARY                |            1 | doc_id      | A         |           1 |     NULL |   NULL |      | BTREE      |   |               | YES     | NULL|
| jansPerson |          0 | doc_id                 |            1 | doc_id      | A         |           1 |     NULL |   NULL |      | BTREE      |         |               | YES     | NULL                                                                             |
| jansPerson |          1 | jansPerson_displayName |            1 | displayName | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL                                                                             |
| jansPerson |          1 | jansPerson_givenName   |            1 | givenName   | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL                                                                             |
| jansPerson |          1 | jansPerson_inum        |            1 | inum        | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL                                                                             |
| jansPerson |          1 | jansPerson_mail        |            1 | mail        | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL                                                                             |
| jansPerson |          1 | jansPerson_sn          |            1 | sn          | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL                                                                             |
| jansPerson |          1 | jansPerson_uid         |            1 | uid         | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL                                                                             |
| jansPerson |          1 | jansExtUid_json_1      |            1 | NULL        | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | cast(json_extract(`jansExtUid`,_utf8mb4\'$.v\') as char(128) array)              |
| jansPerson |          1 | jansExtUid_json_2      |            1 | NULL        | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | cast(json_extract(`jansExtUid`,_utf8mb4\'$.v[0]\') as char(128) charset utf8mb4) |
| jansPerson |          1 | jansExtUid_json_3      |            1 | NULL        | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | cast(json_extract(`jansExtUid`,_utf8mb4\'$.v[1]\') as char(128) charset utf8mb4) |
| jansPerson |          1 | jansExtUid_json_4      |            1 | NULL        | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | cast(json_extract(`jansExtUid`,_utf8mb4\'$.v[2]\') as char(128) charset utf8mb4) |
| jansPerson |          1 | jansPerson_CustomIdx1  |            1 | NULL        | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | lower(`uid`)                                                                     |
| jansPerson |          1 | jansPerson_CustomIdx2  |            1 | NULL        | A         |           1 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | lower(`mail`)                                                                    |


### jansPushApp
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
                
### jansPushDevice 
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
            
### jansRp        
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
                         
### jansScope     
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
                          
### jansScr     
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
                            
### jansSectorIdentifier    
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
               
### jansSessId         
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
                     
### jansSsa         
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
                        
### jansStatEntry         
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
                  
### jansToken         
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
                      
### jansU2fReq        
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
                      
### jansUmaPCT         
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
                     
### jansUmaRPT           
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
                   
### jansUmaResource             
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
            
### jansUmaResourcePermission  
|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
            