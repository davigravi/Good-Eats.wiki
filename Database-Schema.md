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
| createdAt     | datetime  | not null              |
| updatedAt     | datetime  | not null              |

## Lists

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| name        | string    | not null              |
| userId      | integer   | foreign key, not null |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `userId` references `User` table

## restaurantLists

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | primary key, not null |
| listId       | integer   | foreign key, not null |
| restaurantId | integer   | foreign key, not null |
| createdAt    | datetime  | not null              |
| updatedAt    | datetime  | not null              |
