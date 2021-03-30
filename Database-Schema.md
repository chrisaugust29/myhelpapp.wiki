## Welcome to Help! 

## users 
| **column name**   | data type | details                 |
|-------------------|-----------|-------------------------|
| `id`              | integer   | not null, index         |
| `first_name`      | string    | not null                |
| `last_name`       | string    | not null                |
| `email`           | string    | not null, index, unique |
| `location`        | string    | not null                |
| `password_digest` | string    | not null                |
| `session_token`  | string    | not null, index, unique |
| `created_at`        | datetime  | not null                |
| `updated_at`        | datetime  | not null                |
* users have many reviews 

## business
| **column name** | data type | details            |
|-----------------|-----------|--------------------|
| `id`            | integer   | not null, Primary  |
| `name`          | string    | not null, unique   |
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
* business have many reviews
* business has_many categories 

## category 
| **column name** | data type | details            |
|-----------------|-----------|--------------------|
| `id`            | integer   | not null, Primary  |
| `category`     | string    | not null, unique   |
* has_many business

## reviews
| **column name** | data type | details                  |
|-----------------|-----------|--------------------------|
| `id`            | integer   | not null, Primary        |
| `rating`        | integer   | not null                 |
| `body`          | text      | not null                 |
| `user_id`       | integer   | not null, index, Foreign |
| `business_id`   | integer   | not null, index, Foreign |
| `created_at`    | string    | not null                 |
| `updated_at`    | string    | not null                 |
* belongs_to user
* belongs_to business