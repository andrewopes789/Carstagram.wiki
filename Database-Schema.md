# Database Schema

## `users`
|   column name   | data type |          details          |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| img_url         | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## `photos`
|   column name   | data type |            details             |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| img_url         | string    | not null                       |   
| caption         | string    | not null                       |
| author_id       | integer   | not null, indexed, foreign_key |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

## `likes`
|   column name   | data type |            details             |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| user_id         | integer   | not null, indexed, foreign_key |
| photo_id        | integer   | not null, indexed, foreign_key |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

## `comments`
|   column name   | data type |            details             |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| body            | text      | not null                       |
| user_id         | integer   | not null, indexed, foreign_key |
| photo_id        | integer   | not null, indexed, foreign_key |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

## `follows`
|   column name   | data type |            details             |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| following_id    | integer   | not null, indexed, foreign_key |
| follower_id     | integer   | not null, indexed, foreign_key |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

* `user_id`, `following_id`, `follower_id` references `users`
* `photo_id` references `photos`
* index on `[:photo_id, :user_id, :following_id, :follower_id], unique: true`