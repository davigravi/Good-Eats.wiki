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

* `userId` references `Users` table

## Restaurant Lists

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | primary key, not null |
| listId       | integer   | foreign key, not null |
| restaurantId | integer   | foreign key, not null |
| createdAt    | datetime  | not null              |
| updatedAt    | datetime  | not null              |

* `listId` references `Lists` table
* `restaurantId` references `Restaurants` table


## Restaurants

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | primary key, not null |
| name             | string    | not null              |
| description      | text      | not null              |
| restaurantTypeId | integer   | foreign key, not null |
| locationId       | integer   | foreign key, not null |
| likes            | integer   | not null              |
| dislikes         | integer   | not null              |
| createdAt        | datetime  | not null              |
| updatedAt        | datetime  | not null              |

* `restaurantTypeId` references `Restaurant Types` table
* `locationId` references `Locations` table
* `likes` default value is 0
* `dislikes` default value is 0

## Locations

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| name        | string    | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

## Restaurant Types

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| name        | string    | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

## Reviews

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | primary key, not null |
| content      | text      | not null              |
| rating       | integer   | not null              |
| restaurantId | integer   | foreign key, not null |
| userId       | integer   | foreign key, not null |
| createdAt    | datetime  | not null              |
| updatedAt    | datetime  | not null              |

* `restaurantId` references `Restaurants` table
* `userId` references `Users` table

