## Welcome to Help! 

## Users 
| **column name**   | data type | details                 |
|-------------------|-----------|-------------------------|
| `id`              | integer   | not null, indexed         |
| `first_name`      | string    | not null                |
| `last_name`       | string    | not null                |
| `email`           | string    | not null, indexed, unique |
| `location`        | string    | not null                |
| `password_digest` | string    | not null                |
| `session_token`  | string    | not null, indexed, unique |
| `created_at`        | datetime  | not null                |
| `updated_at`        | datetime  | not null                |
* users have many reviews 

## Business
| **column name** | data type | details            |
|-----------------|-----------|--------------------|
| `id`            | integer   | not null, primary key  |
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

## Category 
| **column name** | data type | details            |
|-----------------|-----------|--------------------|
| `id`            | integer   | not null, primary key  |
| `category`     | string    | not null, unique   |
* has_many business

## Reviews
| **column name** | data type | details                  |
|-----------------|-----------|--------------------------|
| `id`            | integer   | not null, primary key     |
| `rating`        | integer   | not null                 |
| `body`          | text      | not null                 |
| `user_id`       | integer   | not null, indexed, foreign key |
| `business_id`   | integer   | not null, indexed, foreign key |
| `created_at`    | string    | not null                 |
| `updated_at`    | string    | not null                 |
* belongs_to user
* belongs_to business