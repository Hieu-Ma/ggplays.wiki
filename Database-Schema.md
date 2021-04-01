# Database Schema
## `users`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| user_name       | string    | not null, unique      | 
| email           | string    | not null, unique      |
| hashed_password | string    | not null              |
| created_at      | datetime  | not null              | 
| updated_at      | datetime  | not null              |

## `genres`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| type        | varchar   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `pros`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | varchar   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `cons`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | varchar   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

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

## `gameShelves`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| play_status | string    | not null              |
| userId      | integer   | not null, foreign key |
| gameId      | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `reviews`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | varchar   | not null              |
| score       | integer   | not null              |
| description | varchar   | not null              |
| userId      | integer   | not null              |
| gameId      | integer   | not null, foreign key |
| prosId      | integer   | not null, foreign key |
| consId      | integer   | not null, foreign key |
| created_at  | timestamp | not null              |
| updated_at  | timestamp | not null              |




