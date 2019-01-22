# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |   
| `email`           | string    | not null, indexed         | 
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `pro_account`     | boolean   | not null, default: false  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email`
+ index on `session_token, unique: true`

## `albums`
| column name          | data type | details                         |
|:---------------------|:---------:|:--------------------------------|
| `id`                 | integer   | not null, primary key           |
| `name`               | string    | not null                        |
| `artist_name`        | string    | not null, indexed               |
| `release_date`       | datetime  | not null                        |
| `description`        | text      |                                 |
| `upc_ean`            | string    |                                 |
| `catalog_number`     | string    |                                 |
| `img_url`            | string    |                                 |
| `published`          | boolean   | not null, default false         |
| `created_at`         | datetime  | not null                        |
| `updated_at`         | datetime  | not null                        |

+ `artist_id` references `artists`

## `tracks`
| column name          | data type | details                         |
|:---------------------|:---------:|:--------------------------------|
| `id`                 | integer   | not null, primary key           |
| `name`               | string    | not null                        |
| `album_id`           | integer   | not null, indexed, foreign key  |
| `track_order`        | integer   | not null                        |
| `duration`           | string    |                                 |
| `lyrics`             | text      |                                 |
| `release_date`       | datetime  |                                 |
| `bonus_track`        | boolean   | not null, default: false        |
| `created_at`         | datetime  | not null                        |
| `updated_at`         | datetime  | not null                        |

+ `album_id` references `albums`
+ index on `album_id`, `artist_id`, `license_id`
+ `track_order` is unqiue per `album_id`
+ when returning with an album, sort by `track_order`

***

### BONUS 

## `genres`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | integer   | not null, indexed              |          
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `:name, unique: true`

## `genre_assignment`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `genre_id`        | integer   | not null, indexed              |  
| `assignment_id`   | integer   | not null, indexed              |
| `assignment_type` | string    | not null                       |         
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `genre_id` references `genres`
+ `assignment_id` references `albums` or `artists` or `tracks` as specified by `assignment_type`
+ index on `:genre_id, assignment_id`

## `follows`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed              |  
| `artist_id`       | integer   | not null, indexed              |        
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ `artist_id` references `artists`
+ index on `:user_id, artist_id`