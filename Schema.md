# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `pro_account`     | boolean   | not null, default: false  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`

## `artists`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | integer   | not null, indexed              |
| `img_url`         | string    |                                |
| `fb_url`          | string    |                                | 
| `twitter_url`     | string    |                                |
| `vimeo_url`       | string    |                                |            
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `:name, unique: true`
  
## `albums`
| column name          | data type | details                         |
|:---------------------|:---------:|:--------------------------------|
| `id`                 | integer   | not null, primary key           |
| `name`               | string    | not null                        |
| `artist_id`          | integer   | not null, indexed, foreign key  |
| `releaseDate`        | datetime  |                                 |
| `description`        | text      |                                 |
| `about`              | text      |                                 |
| `upc_ean`            | string    |                                 |
| `catalog_number`     | string    |                                 |
| `img_url`            | string    |                                 |
| `published_state_id` | integer   | not null, indexed, foreign key  |
| `created_at`         | datetime  | not null                        |
| `updated_at`         | datetime  | not null                        |

+ `artist_id` references `artists`
+ `published_state_id` references `published_states`
+ index on `artist_id`

## `tracks`
| column name          | data type | details                         |
|:---------------------|:---------:|:--------------------------------|
| `id`                 | integer   | not null, primary key           |
| `name`               | string    | not null                        |
| `album_id`           | integer   | not null, indexed, foreign key  |
| `artist_id`          | integer   | not null, indexed, foreign key  |
| `about      `        | text      |                                 |
| `lyrics`             | text      |                                 |
| `releaseDate`        | datetime  |                                 |
| `bonus_track`        | boolean   | not null, default: false        |
| `featured`           | boolean   | not null, default: false        |
| `created_at`         | datetime  | not null                        |
| `updated_at`         | datetime  | not null                        |

+ `album_id` references `albums`
+ `artist_id` references `artists`
+ `license_id` references `licenses`
+ index on `album_id`, `artist_id`, `license_id`
+ enforce only one featured track per album

## `published_states`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | integer   | not null, indexed              |         
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `:name, unique: true`

## `genres`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | integer   | not null, indexed              |          
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `:name, unique: true`

## `genre_joins`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `genre_id`         | integer   | not null, indexed              |  
| `album_id`       | integer   | not null, indexed              |        
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `genre_id` references `genres`
+ `album_id` references `albums`
+ index on `:genre_id, album_id`

***

### BONUS 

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