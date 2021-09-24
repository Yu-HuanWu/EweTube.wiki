# Database Schema

## `users`

| **column name**   | **data type** | **details**                  |
|-------------------|---------------|------------------------------|
| `id`              | integer       | null: false, primary key     |
| `username`        | string        | null: false, indexed, unique |
| `password_digest` | string        | null: false                  |
| `session_token`   | string        | null: false, indexed, unique |
| `created_at`      | datetime      | null: false                  |
| `updated_at`      | datetime      | null: false                  |

* `users` have many `videos` and `comments`
* Index on `username` and `session_token`

***

## `videos`

| **column name** | **data type** | **details**                               |
|-----------------|---------------|-------------------------------------------|
| `id`            | integer       | null: false, primary key                  |
| `title`         | string        | null: false                               |
| `description`   | string        | null: false                               |
| `length`        | integer       | null: false                               |
| `user_id`       | integer       | null: false, indexed, unique, foreign key |
| `created_at`    | datetime      | null: false                               |
| `updated_at`    | datetime      | null: false                               |

* `user_id` belongs to `users`
* Index on `user_id`

***

## `comments`

| **column name** | **data type** | **details**                               |
|-----------------|---------------|-------------------------------------------|
| `id`            | integer       | null: false, primary key                  |
| `user_id`       | integer       | null: false, indexed, unique, foreign key |
| `video_id`      | integer       | null: false, indexed, unique, foreign key |
| `body`          | string        | null: false                               |
| `created_at`    | datetime      | null: false                               |
| `updated_at`    | datetime      | null: false                               |

* `user_id` references `users`
* `video_id` references `videos`
* Index on `user_id` and `video_id`

***

## `likes`/ `dislikes`

| **column name** | **data type** | **details**                               |
|-----------------|---------------|-------------------------------------------|
| `id`            | integer       | null: false, primary key                  |
| `user_id`       | integer       | null: false, indexed, unique, foreign key |
| `video_id`      | integer       | null: false, indexed, unique, foreign key |
| `created_at`    | datetime      | null: false                               |
| `updated_at`    | datetime      | null: false                               |

* `user_id` references `users`
* `video_id` references `videos`
* Index on `user_id` and `video_id`
