# Database schema

## Users

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| username       | string    | not null, unique      |
| email          | string    | not null, unique      |
| hashedPassword | string    | not null, unique      |
| firstName      | string    | not null              |
| lastName       | string    | not null              |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |
