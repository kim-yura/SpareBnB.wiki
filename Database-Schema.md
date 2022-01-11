![](https://user-images.githubusercontent.com/89601983/148981523-86776edc-26f5-421b-81c1-a543e861c198.png)

### `users`

| column name   | data type     | details                   |
| ---           | ---           | ---                       |
| id            | int           | pk, not null, increment   |
| userName      | varchar(50)   | not null, unique          |
| email         | varchar(50)   | not null, unique          |
| hashedPassword| varchar       | not null                  |
| createdAt     | timestamp     | not null                  |
| updatedAt     | timestamp     | not null                  |

### `spots`

| column name   | data type     | details                   |
| ---           | ---           | ---                       |
| id            | int           | pk, not null, increment   |
| userId        | int           | not null                  |
| address       | varchar       | not null, unique          |
| city          | varchar       | not null                  |
| state         | varchar       | not null                  |
| country       | varchar       | not null                  |
| zipcode       | varchar(50)   | not null                  |
| name          | varchar(50)   | not null                  |
| price         | decimal       | not null                  |
| description   | varchar(5000) | not null                  |
| createdAt     | timestamp     | not null                  |
| updatedAt     | timestamp     | not null                  |

* `userId` references `users` table

### `images`

| column name   | data type     | details                   |
| ---           | ---           | ---                       |
| id            | int           | pk, not null, increment   |
| spotId        | int           | not null                  |
| url           | varchar       | not null                  |
| createdAt     | timestamp     | not null                  |
| updatedAt     | timestamp     | not null                  |

* `spotId` references `spots` table

### `bookings`

| column name   | data type     | details                   |
| ---           | ---           | ---                       |
| id            | int           | pk, not null, increment   |
| spotId        | int           | not null                  |
| userId        | int           | not null                  |
| startDate     | datetime      | not null                  |
| endDate       | datetime      | not null                  |
| createdAt     | timestamp     | not null                  |
| updatedAt     | timestamp     | not null                  |

* `spotId` references `spots` table
* `userId` references `users` table

### `reviews`

| column name   | data type     | details                   |
| ---           | ---           | ---                       |
| id            | int           | pk, not null, increment   |
| userId        | int           | not null                  |
| spotId        | int           | not null                  |
| review        | varchar       |                           |
| score         | int           | not null                  |
| createdAt     | timestamp     | not null                  |
| updatedAt     | timestamp     | not null                  |

* `userId` references `users` table
* `spotId` references `spots` table