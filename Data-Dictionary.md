**Person Table**


| Field name | Description | Data type | Acceptable values | Unique | Required |
| -----------|-------------|-----------|-------------------|--------|----------|
| id | Primary Key | Integer | > 0 | Yes | Yes |
| document_type | Type of identity document of the person | Choice | { C.I., R.I.F. } | No | Yes |
| document_code | Identifier code of the identity document of the person | String (15) | N/A | Yes | Yes |
| name | Full name of the person | String (100) | N/A | No | Yes |
| mobile_phone | Number of the mobile phone of the person | String (15) | N/A | Yes | True |
| home_phone | Number of the home phone of the person | String (15) | N/A | No | No |