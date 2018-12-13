## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`email`        | string    | not null, indexed, unique
`username`        | string    | not null, indexed
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at` | datetime    | not null
`updated_at` | datetime    | not null


---


## `movies`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`title`        | string    | not null
`description`        | text    | not null
`rating` | string    | not null
`genre` | string    | not null
`year` | integer    | not null
`created_at` | datetime    | not null
`updated_at` | datetime    | not null

---

## `list_items` (joins table)
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`list_id`        | integer    | not null, foreign key
`movie_id`        | integer    | not null, foreign key


* `list_id` will reference `lists` table
* `movie_id` will reference `movies` table
---
## `lists`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`title`        | string    | not null
`user_id`        | integer    | not null, foreign key


* `user_id` will reference `users` table

---
## `movie_genres` (joins table)
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`genre_id`        | integer    | not null, foreign key
`movie_id`        | integer    | not null, foreign key


* `genre_id` will reference `genres` table
* `movie_id` will reference `movies` table

---
## `genres`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`name`        | string    | not null
