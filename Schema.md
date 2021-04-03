# Postgres Database Schema
## ```users```
| column name | data type | details
|--|--|--|
| ```id``` | integer | not null, primary key
| ```username``` | string | not null, indexed, unique
| ```email``` | string | not null, indexed, unique
| ```password_digest``` |string | not null
| ```session_token``` | string | not null, indexed, unique
| ```created_at``` | datetime | not null
| ```updated_at``` | datetime | not null

## ```patterns```
| column name | data type | details
|--|--|--|
| ```id``` | integer | not null, primary key
| ```title``` | string | not null
| ```img``` | binary | not null
| ```yarn_grid``` | json | not null
| ``` author_id``` | integer | not null, indexed, foreign key
| ```created_at``` | datetime | not null
| ```updated_at``` | datetime | not null

