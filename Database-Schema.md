# Database Schema
## `users`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|    imageUrl   |    string      | not null |
|   username    | String      | not null, unique  |
|   firstName    | String      | not null  |
| lastName | String      | not null    |
| email | String      | not null, unique    |
| hashedPassword | String      | not null    |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |

 
## `events`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|    title   | String      | not null, unique  |
|    organizer   | String      | not null  |
|    description   | String      | not null  |
|    gameType   | String      | not null |
|    startDate   | String      | not null  |
|    endDate   | String      | not null  |
|    ticketsCapacity   | integer      | not null  |
|    price   | integer      | not null  |
|    startTime   | String      | not null  |
|    endTime   | String      | not null  |
|    categoryId   | integer      | not null, foreign key  |
|    hostId   | integer      | not null, foreign key  |
|    venueId   | integer      | not null, foreign key  |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
 * `categoryId` references `categories` table
 * `hostId` references `users` table
 * `venueId` references `venues` table
 
## `venues`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   name    |String|  not null |
|  address |    String   |  not null   |
|  city |    String   |  not null   |
|  state |    String   |  not null   |
|  zipcode |    String   |  not null   |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |

 
## `tickets`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
| eventId |   Integer    |  not null, foreign key   |
| userId |   Integer    |  not null, foreign key   |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `eventId` references `events` table
* `userId` references `users` table
 
 
## `bookmarks`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
| eventId |   Integer    |  not null, foreign key   |
| userId |   Integer    |  not null, foreign key   |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `eventId` references `events` table
* `userId` references `users` table
 
## `categories`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   type | string | not null  |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
 