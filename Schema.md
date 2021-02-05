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
| `user_id`     | integer   | not null, foreign key, indexed

+ `user_id` references `users`
+ index on `user_id`
+ img_url will be saved in ActiveStorage

## `comments`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `body`        | string    | not null              |
| `user_id`     | integer   | not null, foreign key, indexed
| `album_id`    | integer   | not null, foreign key, indexed

+ `user_id` references `users`
+ index on `user_id`
+ `album_id` references `albums`
+ index on `album_id`

## `albums`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null,             |
| `description` | string    | not null              |
| `user_id`     | integer   | not null, foreign key, indexed

+ `user_id` references `users`
+ index on `user_id`

## `photos_albums`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `photo_id`  | integer   | not null, foreign key, indexed
| `album_id`  | integer   | not null, foreign key, indexed

+ this is a joins table for photos and albums
+ `photo_id` references photos
+ index on `photo_id`
+ `album_id` references albums
+ index on `album_id`

## `tagged_photos`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `tag_id`    | integer   | not null, foreign key, indexed
| `photo_id`  | integer   | not null, foreign key, indexed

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

