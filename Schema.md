# Postgres Database Schema
## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`      | string    | not null
`updated_at`      | string    | not null

+ index on `username, unique: true`
+ index on `session_token, unique: true`

## `photos`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null, indexed     |
| `description` | string    | not null              |
| `user_id`     | integer   | not null, foreign key |

+ `user_id` references `users`
+ index on `user_id`
+ `album_id` references `albums`
+ index on `album_id`
+ img_url will be saved in ActiveStorage

## `comments`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `body`        | string    | not null              |
| `user_id`     | integer   | not null, foreign key |
| `album_id`    | integer   | not null, foreign key |

+ `user_id` references `users`
+ `album_id` references `albums`

## `albums`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null,             |
| `description` | string    | not null              |
| `user_id`     | integer   | not null, foreign key |

+ `user_id` references `users`
+ index on `user_id`
+ index on `user_id`

## `tagged_photos`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `tag_id`     | integer   | not null, foreign key |
| `photo_id`  | integer   | not null, foreign key |

+ `photo_id` references `photos`
+ `tag_id` references `tags`
+ index on `photo_id`
+ index on `tag_id`
+ this is a joins table

## `tags`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `name`      | string    | not null,             |

