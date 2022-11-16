### jansPerson

|Table | Non_unique | Key_name| Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |


| -| -| -|-|-|-|-|-|-|-|-|-|-|-|-|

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