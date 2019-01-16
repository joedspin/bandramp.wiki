# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
  
## `albums`
| column name          | data type | details                         |
|:---------------------|:---------:|:--------------------------------|
| `id`                 | integer   | not null, primary key           |
| `name`               | string    | not null                        |
| `artist_id`          | integer   | not null, indexed, foreign key  |
| `releaseDate`        | datetime  |                                 |
| `price`              | decimal   | not null, precision: 8, scale: 2|
| `description`        | text      |                                 |
| `about`              | text      |                                 |
| `credits`            | text      |                                 |
| `tags`               | string    |                                 |
| `upcean`             | string    |                                 |
| `catalog_number`     | string    |                                 |
| `published`          | boolean   | not null, default: false        |
| `created_at`         | datetime  | not null                        |
| `updated_at`         | datetime  | not null                        |

+ `artist_id` references `artists`
+ index on `artist_id`
  
## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `chirp_id`        | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `chirp_id` references `chirps`
+ index on `[:chirp_id, :user_id], unique: true`
+ index on `:user_id, unique: true`

// We don't need a separate index for `chirp_id` because the first index adds it for us.