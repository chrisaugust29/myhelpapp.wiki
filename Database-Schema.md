## Postgres Database Schema

## `users` 
| **column name**   | data type | details                 |
|-------------------|-----------|-------------------------|
| `id`              | integer   | not null primary key,         |
| `username`      | string    | not null, indexed unique                |
| `first_name`       | string    | not null                |
| `last_name`       | string    | not null                |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                |
| `session_token`  | string    | not null, indexed, unique |
| `created_at`        | datetime  | not null                |
| `updated_at`        | datetime  | not null                |
* `users_id` references `reviews`
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `business`
| **column name** | data type | details            |
|-----------------|-----------|--------------------|
| `id`            | integer   | not null, primary key  |
| `name`          | string    | not null, unique   |
| `creator_id`      | integer   | not null, foreign key  |
| `category`      | string    | not null           |
| `street`        | string    | not null           |
| `city`         | string    | not null           |
| `zip_code`      | integer   | not null           |
| `webpage`       | string    | not null           |
| `phone_number`  | integer   | not null           |
| `price`         | string    | not null           |
| `rating`        | integer   | not null           |
| `created_at`      | datetime  | not null           |
| `updated_at`      | datetime  | not null           |
* `creator_id` references `users`


## `category` 
| **column name** | data type | details            |
|-----------------|-----------|--------------------|
| `id`            | integer   | not null, primary key  |
| `category`     | string    | not null, indexed   |
* index on `category, unique: true`

## `business category` 
| **column name** | data type | details            |
|-----------------|-----------|--------------------|
| `id`            | integer   | not null, primary key  |
| `category_id`     | string    | not null, indexed, foreign key   |
| `business_id`     | string    | not null, indexed, foreign key   |
| `created_at`      | datetime  | not null           |
| `updated_at`      | datetime  | not null           |
* `category_id` references `category`
* `business_id` references `business`

## `reviews`
| **column name** | data type | details                  |
|-----------------|-----------|--------------------------|
| `id`            | integer   | not null, primary key     |
| `rating`        | integer   | not null                 |
| `body`          | text      | not null                 |
| `user_id`       | integer   | not null, indexed, foreign key |
| `business_id`   | integer   | not null, indexed, foreign key |
| `created_at`    | string    | not null                 |
| `updated_at`    | string    | not null                 |
* `reviews_id` references `users`
* `user_id` references `users`
* `business_id` references `businesses`