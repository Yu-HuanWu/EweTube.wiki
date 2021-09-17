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

* `user_id` belongs to `users`
* `video_id` belongs to `videos

***

## `likes`/ `dislikes`

| **column name** | **data type** | **details**                               |
|-----------------|---------------|-------------------------------------------|
| `id`            | integer       | null: false, primary key                  |
| `user_id`       | integer       | null: false, indexed, unique, foreign key |
| `video_id`      | integer       | null: false, indexed, unique, foreign key |
| `created_at`    | datetime      | null: false                               |
| `updated_at`    | datetime      | null: false                               |

* `user_id` belongs to `users`
* `video_id` belongs to `videos`
