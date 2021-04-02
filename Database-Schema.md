# Database Schema
<img src="https://i.ibb.co/dkjv15Z/gg-Plays-Schema.png" alt="gg-Plays-Schema">


## `users`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username       | string    | not null, unique      | 
| email           | string    | not null, unique      |
| hashedPassword | string    | not null              |
| createdAt      | datetime  | not null              | 
| updatedAt      | datetime  | not null              |

## `genres`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| type        | varchar   | not null              |
| createdAt  | datetime  | not null              |
| updatedAt  | datetime  | not null              |

## `pros`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | varchar   | not null              |
| createdAt  | datetime  | not null              |
| updatedAt  | datetime  | not null              |

## `cons`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | varchar   | not null              |
| createdAt  | datetime  | not null              |
| updatedAt  | datetime  | not null              |

## `games`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| name         | string    | not null              |
| description  | string    | not null              |
| yearReleased | integer   | not null              |
| developer    | string    | not null              |
| platforms    | string    | not null              |
| genreId      | integer   | not null, foreign key |
| createdAt    | timestamp | not null              |
| updatedAt    | timestamp | not null              |
* `genreId` references `genres` table

## `gameshelves`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| playStatus | string    | not null              |
| userId      | integer   | not null, foreign key |
| gameId      | integer   | not null, foreign key |
| createdAt  | datetime  | not null              |
| updatedAt  | datetime  | not null              |
* `userId` references `users` table
* `gameId` references `games` table

## `reviews`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | varchar   | not null              |
| score       | integer   | not null              |
| description | varchar   | not null              |
| userId      | integer   | not null              |
| gameId      | integer   | not null, foreign key |
| proId      | integer   | not null, foreign key |
| conId      | integer   | not null, foreign key |
| createdAt  | timestamp | not null              |
| updatedAt  | timestamp | not null              |
* `gameId` references `games` table
* `proId` references `pros` table
* `conId` references `cons` table

***
