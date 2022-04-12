[Database Schema](https://dbdiagram.io/d/6254969d2514c97903103a84)

![Database Schema](https://github.com/willkee/CampBnB/blob/main/frontend/public/schema/db_schema.png)

## users

| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | integer       | primary key, not null |
| firstName      | string(50)    | not null              |
| lastName       | string(50)    | not null              |
| email          | string(255)   | not null, unique      |
| hashedPassword | binary string | not null              |
| created_at     | timestamp     | not null              |
| updated_at     | timestamp     | not null              |

## spots

| column name | data type      | details               |
|-------------|----------------|-----------------------|
| id          | integer        | primary key, not null |
| ownerId     | integer        | foreign key, not null |
| name        | varchar(255)   | not null              |
| address     | varchar(255)   |                       |
| city        | varchar(255)   | not null              |
| lat         | decimal(10, 6) |                       |
| long        | decimal(10, 6) |                       |
| imageUrl    | varchar(2048)  | not null              |
| type        | varchar(50)    | not null              |
| price       | decimal(6, 2)  | not null              |
| description | text           |                       |
| capacity    | int            | not null              |
| open        | boolean        | default: True         |
| created_at  | timestamp      | not null              |
| updated_at  | timestamp      | not null              |

- ownerId references users table

## bookings

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| spotId      | integer   | foreign key, not null |
| userId      | integer   | foreign key, not null |
| startDate   | date      | not null              |
| endDate     | date      | not null              |
| people      | integer   | not null              |
| created_at  | timestamp | not null              |
| updated_at  | timestamp | not null              |

- spotId references spots table
- userId references users table

## reviews

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| spotId      | integer   | foreign key, not null |
| userId      | integer   | foreign key, not null |
| rating      | integer   | not null              |
| content     | text      | not null              |
| created_at  | timestamp | not null              |
| updated_at  | timestamp | not null              |

- spotId references spots table
- userId references users table