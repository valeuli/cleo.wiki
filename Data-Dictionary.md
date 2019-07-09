This contains the description of the tables of Cleo's database.

**Person**

| Field name | Description | Data type | Acceptable values | Unique | Required |
| -----------|-------------|-----------|-------------------|--------|----------|
| id | Primary Key | Integer | > 0 | Yes | Yes |
| document_type | Type of identity document of the person | Choice | { C.I., R.I.F. } | No | Yes |
| document_code | Identifier code of the identity document of the person | String (15) | N/A | Yes | Yes |
| name | Full name of the person | String (100) | N/A | No | Yes |
| mobile_phone | Number of the mobile phone of the person | String (15) | N/A | Yes | True |
| home_phone | Number of the home phone of the person | String (15) | N/A | No | No |

**Interview**

| Field name | Description | Data type | Acceptable values | Unique | Required |
| -----------|-------------|-----------|-------------------|--------|----------|
| id | Primary Key | Integer | > 0 | Yes | Yes |
| date | Date when the interview was done | Datetime | N/A | No | Yes |
| observations | Any additional information | Text | N/A | No | No |
| person_id | Foreign key of the person whom the interview was done | Integer | > 0 | Yes | Yes |

**Provider**

| Field name | Description | Data type | Acceptable values | Unique | Required |
| -----------|-------------|-----------|-------------------|--------|----------|
| id | Primary Key | Integer | > 0 | Yes | Yes |
| email | Email address of the provider | String (30) | N/A | Yes | Yes |
| person_id | Foreign key of the person who is the provider | Integer | > 0 | Yes | Yes |

**Bank Account**

| Field name | Description | Data type | Acceptable values | Unique | Required |
| -----------|-------------|-----------|-------------------|--------|----------|
| id | Primary Key | Integer | > 0 | Yes | Yes |
| bank | Name of the bank | | String (59) | N/A | No | Yes |
| account_type | Type of the bank account | Choice | { ahorro, corriente } | No | Yes |
| account_number | Code of the bank account | String (25) | Only digits | Yes | Yes |
| name | Name of the bank account owner | String (100) | N/A | No | Yes |
| document_code | Identifier code of the identity document of the bank account owner | String (15) | N/A | No | Yes |
| provider_id | Foreign key of the provider associated to the bank account | Integer | > 0 | Yes | Yes |

**Supply Type**

| Field name | Description | Data type | Acceptable values | Unique | Required |
| -----------|-------------|-----------|-------------------|--------|----------|
| id | Primary Key | Integer | > 0 | Yes | Yes |
| name | Name of the supply | String (50) | N/A | Yes | Yes |

**Supply Type Prices**

| Field name | Description | Data type | Acceptable values | Unique | Required |
| -----------|-------------|-----------|-------------------|--------|----------|
| id | Primary Key | Integer | > 0 | Yes | Yes |
| amount | Amount of money to pay for the supply type | Decimal | > 0.0 | No | Yes |
| quantity | Maximum quantity to pay the given amount | Decimal | > 0.0 | No | Yes |
| supply_type_id | Foreign key of the supply type | Integer | > 0 | No | Yes |

**Receipt**

| Field name | Description | Data type | Acceptable values | Unique | Required |
| -----------|-------------|-----------|-------------------|--------|----------|
| id | Primary Key | Integer | > 0 | Yes | Yes |
| date | Date of the delivery | Datetime | N/A | No | Yes |
| observations | Any additional information | Text | N/A | No | No |
| provider_id | Foreign key of the provider who did the delivery | Integer | > 0 | No | Yes |

**Receipt Item**

| Field name | Description | Data type | Acceptable values | Unique | Required |
| -----------|-------------|-----------|-------------------|--------|----------|
| id | Primary Key | Integer | > 0 | Yes | Yes |
| quantity | Quantity of delivered supply | Decimal | > 0.0 | No | Yes |
| supply_type_id | Foreign key of the supply type | Integer | > 0 | No | Yes |
| receipt_id | Foreign key of the receipt which this item is associated | Integer | > 0 | No | Yes |

**Address**

| Field name | Description | Data type | Acceptable values | Unique | Required |
| -----------|-------------|-----------|-------------------|--------|----------|
| id | Primary Key | Integer | > 0 | Yes | Yes |
| street | Name or number of the street | String (20) | N/A | No | Yes |
| number | Number of the living place | String (10) | N/A | No | Yes |
| sector | The sector where the living place is | String (30) | N/A | No | Yes |
| reference | Close point to the living place | Text | N/A | No | No |
| details | Any additional detail about the living place | Text | N/A | No | No |
| city_id | Foreign key of the city where the living place is | Integer | > 0 | No | Yes |
| person_id | Foreign key of the person associated with the living place | Integer | > 0 | Yes | Yes |

**City**

| Field name | Description | Data type | Acceptable values | Unique | Required |
| -----------|-------------|-----------|-------------------|--------|----------|
| id | Primary Key | Integer | > 0 | Yes | Yes |
| name | Name of the city | String (50) | N/A | No | Yes |
| state_id | Foreign key of the state where the city is | Integer | > 0 | No | Yes |

**State**

| Field name | Description | Data type | Acceptable values | Unique | Required |
| -----------|-------------|-----------|-------------------|--------|----------|
| id | Primary Key | Integer | > 0 | Yes | Yes |
| name | Name of the state | String (50) | N/A | No | Yes |
| country | Name of the country where the state is | String (50) | N/A | No | Yes |